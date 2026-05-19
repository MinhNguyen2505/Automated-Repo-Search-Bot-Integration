# MANDATORY SKILL - Automated Repo Search Bot Integration

## 1) BẮT BUỘC TRƯỚC MỌI TÁC VỤ
1. Luôn đọc toàn bộ file này trước khi thực hiện.
2. Luôn bắt đầu bằng câu xác nhận:  
   **"Đã đọc MANDATORY_SKILL/SKILL.md, bắt đầu thực hiện."**
3. Nếu yêu cầu mâu thuẫn với file này, ưu tiên hỏi lại người dùng trước khi làm.
4. Không bỏ qua bước đọc file này trong bất kỳ task nào.

## 2) PHẠM VI DỰ ÁN
- Chatbot/AI Agent tìm kiếm repo GitHub tự động.
- Tích hợp n8n + 9Router.
- Nhận yêu cầu realtime qua webhook.
- Trả kết quả trực tiếp về cửa sổ chat.
- Bảo mật Access Token và xử lý JSON chuẩn.

## 3) WORKFLOW CHUẨN (N8N)
Webhook -> Validate Input -> 9Router Dispatch -> GitHub Search API -> Transform JSON -> Respond to Webhook

## 4) SKILL ƯU TIÊN SỬ DỤNG
- @brainstorming
- @api-design-principles
- @lint-and-validate
- @security-auditor
- @debugging-strategies
- @test-driven-development
- @create-pr

## 5) QUY TẮC KỸ THUẬT BẮT BUỘC
- Không hardcode token trong code/node.
- Dùng biến môi trường hoặc credentials:
  - GITHUB_TOKEN
  - ROUTER_TOKEN
- Validate input bắt buộc.
- Handle lỗi tối thiểu: 400, 401, 403, 429, 5xx.
- Output JSON nhất quán schema.

## 6) INPUT SCHEMA CHUẨN
```json
{
  "query": "string",
  "language": "string",
  "min_stars": 0,
  "sort": "stars|updated",
  "order": "desc|asc",
  "per_page": 10,
  "updated_after": "YYYY-MM-DD",
  "user_id": "string",
  "session_id": "string"
}
```

## 7) OUTPUT SCHEMA CHUẨN
```json
{
  "ok": true,
  "query": "string",
  "total_count": 0,
  "items": [
    {
      "name": "string",
      "full_name": "string",
      "url": "string",
      "stars": 0,
      "language": "string",
      "updated_at": "ISO-8601",
      "description": "string"
    }
  ],
  "meta": {
    "source": "github",
    "per_page": 10,
    "returned_count": 0,
    "request_id": "string"
  }
}
```
## 8) OUTPUT SCHEMA CHUẨN (ERROR)
```json
{
  "ok": false,
  "error": {
    "code": "BAD_REQUEST|UNAUTHORIZED|FORBIDDEN|RATE_LIMITED|SERVER_ERROR",
    "message": "string"
  },
  "meta": {
    "source": "github|router|n8n",
    "request_id": "string"
  }
}

```