# GPLX Pro – Máy chủ API

Máy chủ cho hệ thống ôn thi lý thuyết giấy phép lái xe hạng A1, A, B (NestJS + MongoDB).
Cung cấp dữ liệu câu hỏi, biển báo, mức phạt, gói cập nhật dữ liệu cho ứng dụng,
đăng nhập và các chức năng quản trị.

## Chạy thử

Cần Node.js 20+ và MongoDB (chạy trên máy ở `localhost:27017` hoặc MongoDB Atlas).

```bash
npm install
cp .env.example .env     # sửa MONGODB_URI, JWT_ACCESS_SECRET (>= 32 ký tự), ADMIN_EMAIL, ADMIN_PASSWORD
npm run seed             # nạp bộ câu hỏi mẫu và tạo tài khoản quản trị
npm run start:dev        # http://localhost:3000/api/v1/health
```

Tài liệu và thử API (Swagger): http://localhost:3000/api/docs

## Lệnh

| Lệnh | Việc |
|---|---|
| `npm run start:dev` | Chạy dev, tự chạy lại khi sửa code |
| `npm test` | Chạy kiểm thử (117 ca, 11 nhóm) |
| `npm run seed` | Nạp gói câu hỏi vào database và tạo admin (`-- --force` để nạp đè, `-- --admin-only` chỉ tạo admin) |
| `npm run data:validate` | Kiểm tra dữ liệu câu hỏi trong `data/src` |
| `npm run data:build` | Tạo gói dữ liệu `data/out/catalog_v1.json` |
| `npm run build` | Build ra thư mục `dist/` |

## Cấu trúc

```
src/
├── main.ts, setup-app.ts   khởi động, cấu hình chung (/api/v1, helmet, CORS, kiểm tra dữ liệu vào, Swagger)
├── config/                 đọc và kiểm tra biến môi trường
├── common/                 lỗi chuẩn, bộ lọc lỗi, bộ kiểm tra đăng nhập và phân quyền
├── domain/                 giải thuật thuần: sinh đề, chấm điểm, SM-2, tính lại tiến độ, ngày giờ VN, bỏ dấu
├── modules/
│   ├── health/             kiểm tra máy chủ còn chạy
│   ├── auth/, users/       đăng ký, đăng nhập, làm mới token, đổi mật khẩu, xóa tài khoản
│   ├── catalog/            hạng bằng, chủ đề, câu hỏi, biển báo, mức phạt (tìm không dấu)
│   ├── sync/               phiên bản dữ liệu và gói cập nhật cho ứng dụng
│   └── admin/              quản trị sửa câu hỏi, biển báo, mức phạt (lưu là tăng phiên bản)
└── seed/                   script nạp dữ liệu
data/                       dữ liệu câu hỏi mẫu và script đóng gói
test/vectors/               ca kiểm thử dùng chung với ứng dụng Flutter
```

## Quy ước

- Mọi đường dẫn bắt đầu bằng `/api/v1`.
- Thành công: `{ "data": ... }`, danh sách có phân trang thì thêm `meta`.
- Lỗi: `{ "statusCode": 404, "error": "NOT_FOUND", "message": "..." }`.