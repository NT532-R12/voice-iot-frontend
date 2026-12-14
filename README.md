# Voice IoT Frontend (`voice-iot-frontend`)

Web Dashboard tĩnh (*Royal Indigo*) phục vụ trên Nginx cho đồ án NT532.

## Chức năng chính
- Đăng ký / đăng nhập tài khoản qua Backend (`/api/auth/*`).
- Tải tệp WAV hoặc ghi âm trình duyệt, chọn mô hình Faster-Whisper (`tiny` / `base` / `small`), dịch nhanh bằng Gemini API.
- Cập nhật trạng thái và lịch sử nhận diện thời gian thực qua WebSocket (`/ws/updates`).

## Chạy nhanh bằng Docker
```powershell
docker build -t voice-iot-frontend:local .
docker run -d -p 3000:80 voice-iot-frontend:local
```

## CI (GitHub Actions)
- Kiểm tra cú pháp `public/app.js` và build/push image `linux/amd64` lên Docker Hub (`voice-iot-frontend:latest`) tại [.github/workflows/ci.yml](.github/workflows/ci.yml).
