# Repo Search qua n8n (Terminal)

## 1) Bật n8n

### Cách nhanh (nếu đã có container `n8n`)
```powershell
docker start n8n
```

### Nếu chưa có container
```powershell
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

### Kiểm tra n8n đang chạy
```powershell
docker ps
```
Phải thấy container `n8n` với port `5678`.

---

## 2) Mở n8n và bật workflow test

1. Mở trình duyệt: `http://localhost:5678`
2. Mở workflow `My workflow`
3. Bấm **Execute workflow** (Listen for test event)

> Dùng test URL thì mỗi lần gọi đều nên bấm Execute trước.

---

## 3) Gọi tìm repo bằng PowerShell

```powershell
Invoke-RestMethod -Method POST -Uri "http://localhost:5678/webhook-test/repo-search" -ContentType "application/json" -Body '{"query":"ai","limit":5,"language":"python"}' | ConvertTo-Json -Depth 10
```

Bạn có thể đổi:
- `query`: từ khóa bắt buộc
- `limit`: 1 đến 30
- `language`: tùy chọn (python/javascript/java/go...)

---

## 4) Lỗi thường gặp

### `404 webhook not registered`
- Chưa bấm **Execute workflow** (với `webhook-test`)
- Hoặc URL sai path (`repo-search`)

### `Invalid URI`
- Gõ sai URL, thiếu `http://`

### Không ra kết quả như mong muốn
- Kiểm tra `query`, `language`, `limit`
- Bấm Execute lại rồi gọi lại lệnh

---

## 5) Lệnh mẫu nhanh

### AI + Python + 5 kết quả
```powershell
Invoke-RestMethod -Method POST -Uri "http://localhost:5678/webhook-test/repo-search" -ContentType "application/json" -Body '{"query":"ai","limit":5,"language":"python"}' | ConvertTo-Json -Depth 10
```

### n8n + JavaScript + 3 kết quả
```powershell
Invoke-RestMethod -Method POST -Uri "http://localhost:5678/webhook-test/repo-search" -ContentType "application/json" -Body '{"query":"n8n","limit":3,"language":"javascript"}' | ConvertTo-Json -Depth 10
```
