# Omnichannel AI Chatbot — Production Deployment Kit v2

## Bài học rút ra từ quá trình triển khai (Lessons Learned)

### Quy tắc vàng khi tạo n8n workflow

**1. KHÔNG dùng `$env.*`**
n8n self-hosted thường bật `N8N_BLOCK_ENV_ACCESS_IN_NODE`. Luôn hardcode URL trực tiếp hoặc dùng n8n Variables (Settings → Variables).

**2. KHÔNG dùng `$('NodeName')` trong Code node**
Gây treo vô hạn (infinite hang). Chỉ dùng `$('NodeName')` trong expression fields của Set, Switch, Postgres, HTTP Request nodes. Trong Code node chỉ dùng `$json` (dữ liệu từ node ngay trước đó) hoặc `$input.all()`.

**3. Postgres Chat Memory schema bắt buộc**
n8n Langchain memory node yêu cầu chính xác: `id BIGINT`, `session_id TEXT`, `message JSONB`, `created_at TIMESTAMPTZ`. Không dùng cột `role` hay `content` kiểu TEXT.

**4. Luôn bật "Convert types where required"**
Trên mọi If node khi check output từ Postgres. Boolean `false` từ Postgres có thể trả về dạng string `"false"` — không bật convert sẽ fail condition.

**5. Expression mode (`fx`) không cần dấu `=` đầu**
`={{ value }}` → giá trị thành `=value` (lỗi). Đúng: `{{ value }}` khi đã bật fx mode.

**6. Switch routing rules phải đồng nhất syntax**
Nếu Rule 1 dùng `{{ $('X').item.json.y }}` thì tất cả rules khác cũng phải đúng y vậy. Một rule có `=` thừa sẽ fail silently.

**7. `RETURNING id` trả object, không phải array**
Check bằng `$json.id` (exists), không phải `$json.length`.

**8. Telegram Send: xóa Parse Mode field**
Không có option "None". Xóa hẳn field Parse Mode để gửi plain text, tránh lỗi markdown parsing.

**9. Data flow qua Postgres node bị mất**
Postgres INSERT trả `{ success: true }`, nuốt mất data gốc. Các node phía sau phải reference ngược lên node trước Postgres bằng `$('NodeName').item.json.*`.

**10. Regex trong Code node có thể gây vòng lặp vô hạn**
Tránh `while` loop với regex trên user-generated content. Dùng `String.split()` hoặc xử lý đơn giản thay thế.

---

## Kiến trúc tổng thể v2

```
┌──────────────────────────────────────────────────────┐
│  LAYER 1: Channel Adapters                           │
│  WF01 Zalo │ WF02 Messenger │ WF03 Telegram │ WF04 Web │
└──────────────┬───────────────────────────────────────┘
               │ POST /webhook/omni_ingest
┌──────────────▼───────────────────────────────────────┐
│  LAYER 2: Unified Ingestion (WF05)                   │
│  Extract → Save → Dedup → User Registry              │
│  → Excluded Check → Debounce → Merge → Forward       │
│  → Update Session (cho WF10)                         │
└──────────────┬───────────────────────────────────────┘
               │ POST /webhook/omni_brain
┌──────────────▼───────────────────────────────────────┐
│  LAYER 3: AI Brain + Response Router (WF06)          │
│  Load Profile → AI Agent (Gemini + Memory + Tools)   │
│  → Process Output → Save → Route → Send              │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│  SUPPORTING WORKFLOWS                                │
│  WF07: RAG Sync (Sheets → pgvector mỗi giờ)         │
│  WF08: Learning Loop (Feedback → Review → Retrain)   │
│  WF09: Customer Profiling (mỗi 15 phút)       [NEW] │
│  WF10: Follow-Up & Survey (mỗi phút)          [NEW] │
│  WF00: Database Setup (chạy 1 lần)                   │
└──────────────────────────────────────────────────────┘
```

## Danh sách Workflows

| # | File | Mục đích | Trigger |
|---|------|----------|---------|
| 00 | `00-migration-v2.sql` | Tạo bảng profiles, sessions, followups | Chạy 1 lần |
| 01 | `01-Adapter-Zalo` | Nhận tin Zalo → unified schema | Zalo webhook |
| 02 | `02-Adapter-Messenger` | Nhận tin FB → unified schema | FB webhook |
| 03 | `03-Adapter-Telegram` | Nhận tin TG → unified schema | TG webhook |
| 04 | `04-Adapter-WebWidget` | Nhận tin Web → unified schema | HTTP POST |
| 05 | `05-Unified-Ingestion` | Debounce, dedup, merge, forward | Webhook |
| 06 | `06-AI-Brain` | AI xử lý + route response đúng kênh | Webhook |
| 07 | `07-RAG-Sync` | Google Sheets → pgvector embeddings | Schedule 1h |
| 08 | `08-Learning-Loop` | Feedback queue → review → retrain | Schedule 6h |
| 09 | `09-Customer-Profiling` | Phân tích hội thoại → chân dung KH | Schedule 15m |
| 10 | `10-Follow-Up` | Hỏi lại KH idle + survey đánh giá | Schedule 1m |

## Tính năng mới v2

### Customer Profiling (WF09)

Mỗi 15 phút, quét users active trong 24h mà chưa được profile (hoặc profile cũ >6h):

1. Lấy 30 tin nhắn gần nhất (mỗi tin cắt 100 chars → tổng ~1500 chars, tiết kiệm token)
2. Gọi Gemini Flash phân tích → JSON output
3. Upsert vào `omni_customer_profiles`

**AI phân tích:**
- **Giới tính**: từ tên Việt Nam (Hùng/Anh = nam, Hoa/Lan = nữ) + cách xưng hô trong chat
- **Xưng hô**: anh/chị/bạn → inject vào system prompt của AI Agent
- **Sở thích, thói quen**: tags từ nội dung hội thoại
- **Lịch sử mua**: sản phẩm đã hỏi/mua
- **Tóm tắt**: 1 dòng <150 ký tự

**Token optimization:**
- Dùng Gemini Flash (rẻ nhất: ~$0.075/1M tokens)
- Input cắt tối đa 1500 chars
- Output giới hạn 500 tokens
- Re-profile mỗi 6h, không liên tục

### WF06 Brain — Inject Profile

Trước khi gọi AI Agent, query profile và inject vào system prompt:

```
Thông tin khách hàng:
- Tên: Nguyễn Văn Hùng
- Giới tính: Nam → xưng hô: anh
- Sở thích: công nghệ, AI
- Đã mua: Khoá Prompt Engineering
- Ghi chú: Hay hỏi về giá combo
```

Chỉ inject ~100-200 chars profile summary, không gửi toàn bộ history.

### Follow-Up Automation (WF10)

**Session lifecycle:**
```
[User nhắn tin] → active
  ↓ (2 phút idle)
[Bot hỏi] "Anh có cần hỗ trợ thêm gì không ạ?" → idle_asked
  ↓ (user reply) → active (reset)
  ↓ (2 phút không reply)
[Bot gửi survey] "Cho em xin điểm 1-5 ạ!" → survey_sent
  ↓ (user trả lời số) → closed + lưu rating
  ↓ (rating ≤ 3) → hỏi thêm góp ý → lưu feedback
  ↓ (rating 4-5) → cảm ơn + kết thúc
```

**WF05 Ingestion cần bổ sung:**
```sql
-- Thêm vào sau Upsert omni_users
INSERT INTO omni_sessions (channel, thread_id, from_id, status, last_user_message_at, message_count)
VALUES (channel, thread_id, from_id, 'active', NOW(), 1)
ON CONFLICT (channel, thread_id) DO UPDATE SET
  status = 'active',
  last_user_message_at = NOW(),
  message_count = omni_sessions.message_count + 1;
```

**WF06 Brain xử lý rating:**
Trong system prompt thêm:
```
Nếu user gửi số từ 1-5 và trước đó bot đã hỏi đánh giá:
- Rating 4-5: Cảm ơn [pronoun], rất vui vì [pronoun] hài lòng!
- Rating 1-3: Em rất tiếc! [Pronoun] có thể chia sẻ thêm để em cải thiện được không ạ?
Trả về format: [RATING:X] ở cuối message
```

## Database Schema v2

| Bảng | Mục đích | Key columns |
|------|----------|-------------|
| `omni_messages` | Toàn bộ tin nhắn | channel, thread_id, message_id, is_processed |
| `omni_chat_histories` | AI memory | session_id, message (JSONB) |
| `omni_users` | User registry | channel, platform_user_id, is_excluded |
| `omni_customer_profiles` | Chân dung KH | gender, pronoun, interests, profile_summary |
| `omni_sessions` | Trạng thái hội thoại | status, last_user_message_at, message_count |
| `omni_followups` | Log follow-up & survey | followup_type, rating, feedback_text |
| `omni_feedback` | AI feedback queue | user_message, bot_response, confidence |
| `omni_knowledge` | RAG vectors | content, embedding (vector 768) |
| `omni_debounce` | Debounce tracking | key, incr |

## Hướng dẫn triển khai Production

### Bước 1: Infrastructure
- Postgres/Supabase với pgvector extension
- n8n self-hosted v2.0+ (khuyên dùng Docker)
- Community nodes: `n8n-nodes-zalos-user`, `n8n-nodes-phoai-public-tools`

### Bước 2: Database
```bash
psql -f 00-Setup-Database.sql    # v1 tables
psql -f 00-migration-v2.sql      # v2 tables (profiles, sessions, followups)
```

### Bước 3: Import workflows theo thứ tự
1. WF05 (Ingestion) + WF06 (Brain) — core pipeline
2. WF01-04 (Adapters) — từng kênh
3. WF07-08 (RAG + Learning) — support
4. WF09-10 (Profiling + Follow-up) — enhancement

### Bước 4: Thay credentials
Tìm & thay tất cả placeholder:
- `YOUR_PG_ID` → Postgres credential ID
- `YOUR_ZALO_ID` → Zalo credential ID  
- `YOUR_FB_ID` → Facebook credential ID
- `YOUR_TG_ID` → Telegram credential ID
- `YOUR_GEMINI_KEY` → Google Gemini API key
- `YOUR_PAGE_ID` → Facebook Page ID

### Bước 5: Hardcode URLs
Thay `localhost:5678` bằng domain thực:
```
http://localhost:5678/webhook/omni_ingest → https://your-n8n.domain/webhook/omni_ingest
http://localhost:5678/webhook/omni_brain → https://your-n8n.domain/webhook/omni_brain
```

### Bước 6: Activate theo thứ tự
WF05 → WF06 → WF01 (test Zalo) → WF02 → WF03 → WF04 → WF07 → WF08 → WF09 → WF10

## Thêm kênh mới (template)

Chỉ cần 3 node:

```
[Platform Trigger] → [Code: Transform → Unified Schema] → [HTTP POST → /webhook/omni_ingest]
```

Transform output phải đúng schema:
```json
{
  "channel": "platform_name",
  "thread_id": "platform_uniqueConversationId",
  "message_id": "platform_uniqueMessageId",
  "from_id": "userId",
  "from_name": "Display Name",
  "to_id": "botId",
  "content_type": "text|image|file",
  "text": "message content",
  "media_url": null,
  "timestamp": "ISO8601",
  "raw_payload": {}
}
```

Rồi thêm 1 output trong Channel Router (WF06) + 1 Send node.

## Chi phí ước tính

| Thành phần | Chi phí/tháng | Ghi chú |
|------------|---------------|---------|
| Gemini Flash (AI Agent) | ~$5-15 | ~100K messages/tháng |
| Gemini Flash (Profiling) | ~$1-3 | ~3K profiles/tháng |
| Supabase (Free tier) | $0 | 500MB DB, 50K rows |
| n8n self-hosted | $0 | Docker on VPS |
| **Tổng** | **$6-18/tháng** | Rẻ hơn 10x so với SaaS |
