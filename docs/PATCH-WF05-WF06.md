# Patch Instructions — Cập nhật WF05 & WF06 cho v2

## WF05 - Unified Ingestion: Thêm Session Tracking

### Thêm node mới: "Upsert Session" (Postgres)

**Vị trí:** Ngay SAU node "Upsert omni_users", TRƯỚC "Check Excluded?"

**Nối dây:**
```
Upsert omni_users → [Upsert Session] → Check Excluded?
```

**Config node Postgres:**
- Operation: Execute Query
- Query:
```sql
INSERT INTO omni_sessions (channel, thread_id, from_id, status, last_user_message_at, message_count)
VALUES (
  '{{ $('Extract Body Data').item.json.channel }}',
  '{{ $('Extract Body Data').item.json.thread_id }}',
  '{{ $('Extract Body Data').item.json.from_id }}',
  'active',
  NOW(),
  1
)
ON CONFLICT (channel, thread_id) DO UPDATE SET
  status = 'active',
  last_user_message_at = NOW(),
  message_count = omni_sessions.message_count + 1,
  updated_at = NOW();
```

---

## WF06 - AI Brain: Inject Customer Profile

### Thêm node: "Load Profile" (Postgres)

**Vị trí:** Ngay SAU "Extract Request", TRƯỚC "AI Agent"

**Config Postgres - Execute Query:**
```sql
SELECT
  COALESCE(preferred_pronoun, 'bạn') as pronoun,
  COALESCE(display_name, 'khách') as name,
  COALESCE(predicted_gender, 'unknown') as gender,
  COALESCE(profile_summary, '') as summary,
  COALESCE(array_to_string(interests, ', '), '') as interests_str,
  COALESCE(purchase_history, '') as purchases
FROM omni_customer_profiles
WHERE channel = '{{ $('Extract Request').item.json.channel }}'
  AND platform_user_id = '{{ $('Extract Request').item.json.from_id }}'
LIMIT 1;
```

### Sửa AI Agent System Prompt — Thêm vào đầu:

```
# THÔNG TIN KHÁCH HÀNG
Tên: {{ $('Load Profile').item.json.name || 'chưa rõ' }}
Xưng hô: {{ $('Load Profile').item.json.pronoun || 'bạn' }}
Tóm tắt: {{ $('Load Profile').item.json.summary || 'khách mới' }}
Sở thích: {{ $('Load Profile').item.json.interests_str || 'chưa rõ' }}
Đã mua: {{ $('Load Profile').item.json.purchases || 'chưa mua gì' }}

QUY TẮC XƯNG HÔ: Luôn gọi khách bằng "{{ $('Load Profile').item.json.pronoun || 'bạn' }}" và tự xưng "em".

# XỬ LÝ ĐÁNH GIÁ
Nếu khách gửi MỘT SỐ từ 1-5 (ngữ cảnh đánh giá):
- Số 4-5: Cảm ơn [pronoun]! Em rất vui vì [pronoun] hài lòng!
- Số 1-3: Em rất tiếc! [Pronoun] có thể chia sẻ thêm để em cải thiện không ạ?
- Kết thúc bằng tag: [RATING:X]
```

---

## WF06 - Rating Detection & Dual Storage (DB + Google Sheets)

### Luồng sau Process AI Output:

```
Process AI Output
  ↓
Check Has Rating? (If node)
  ├─ TRUE → Extract Rating Data (Set)
  │           ├─→ Save Rating to DB (Postgres)     ─┐
  │           └─→ Save Rating to Sheets (GSheets)   ─┤
  │                                                   ↓
  └─ FALSE ─────────────────────────────────→ Save Bot Response
                                                    ↓
                                              Channel Router
                                                    ↓
                                            Zalo / FB / TG / Web
```

### Node: "Check Has Rating?" (If node)

**Condition:**
```
{{ $('Process AI Output').item.json.raw_output }}    contains    [RATING:
```
Bật: [x] Convert types where required

### Node: "Extract Rating Data" (Set node) — TRUE branch

| Field | Type | Expression |
|-------|------|-----------|
| channel | String | `{{ $('Extract Request').item.json.channel }}` |
| from_id | String | `{{ $('Extract Request').item.json.from_id }}` |
| from_name | String | `{{ $('Extract Request').item.json.from_name }}` |
| thread_id | String | `{{ $('Extract Request').item.json.thread_id }}` |
| rating | String | `{{ $('Process AI Output').item.json.raw_output.match(/\[RATING:(\d)\]/)?.[1] || '0' }}` |
| user_message | String | `{{ $('Extract Request').item.json.text }}` |
| bot_response | String | `{{ $('Process AI Output').item.json.raw_output.replace(/\[RATING:\d\]/, '').trim() }}` |
| created_date | String | `{{ new Date().toISOString().split('T')[0] + ' ' + new Date().toTimeString().split(' ')[0] }}` |

### Node: "Save Rating to DB" (Postgres)

```sql
UPDATE omni_followups
SET status = 'responded',
    rating = {{ $json.rating }}::integer,
    response = '{{ $json.bot_response }}'
WHERE channel = '{{ $json.channel }}'
  AND thread_id = '{{ $json.thread_id }}'
  AND followup_type = 'satisfaction_survey'
  AND status = 'sent';

UPDATE omni_sessions
SET status = 'closed', updated_at = NOW()
WHERE channel = '{{ $json.channel }}'
  AND thread_id = '{{ $json.thread_id }}';
```

### Node: "Save Rating to Sheets" (Google Sheets)

**Song song** với Save Rating to DB (cùng nối từ Extract Rating Data).

- Operation: **Append Row**
- Document: Cùng file Google Sheets đã có Products + FAQs
- Sheet: **Ratings**
- Mapping Mode: **Define Below**

| Sheet Column | Expression |
|---|---|
| Channel | `{{ $json.channel }}` |
| UserID | `{{ $json.from_id }}` |
| Fullname | `{{ $json.from_name }}` |
| ThreadID | `{{ $json.thread_id }}` |
| Rating | `{{ $json.rating }}` |
| UserMessage | `{{ $json.user_message }}` |
| BotResponse | `{{ $json.bot_response }}` |
| CreatedDate | `{{ $json.created_date }}` |

### Google Sheet "Ratings" — Header Row (dòng 1):

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| Channel | UserID | Fullname | ThreadID | Rating | UserMessage | BotResponse | CreatedDate |

---

## Tổng kết

| Workflow | Node mới | Mục đích |
|----------|----------|----------|
| WF05 | Upsert Session | Track session cho WF10 follow-up |
| WF06 | Load Profile | Inject chân dung KH vào AI |
| WF06 | Check Has Rating? | Detect [RATING:X] trong output |
| WF06 | Extract Rating Data | Parse rating thành fields |
| WF06 | Save Rating to DB | Cập nhật omni_followups |
| WF06 | Save Rating to Sheets | Append vào Google Sheets Ratings |
| WF06 | System prompt | Xưng hô cá nhân + xử lý đánh giá |
