# BoardingHome Frontend

Giao diện React và TypeScript cho ứng dụng tìm nhà trọ. Người thuê có thể tìm phòng, lọc theo khu vực, xem bản đồ và đặt lịch. Chủ trọ có thể quản lý nhà, phòng, ảnh và lịch xem phòng. [Mã nguồn và hướng dẫn chạy backend](https://github.com/quockhanh4551190031/Boarding-Home-Project-Intern-Java)

## Chạy trên máy

Cần Node.js 20.19 trở lên trong nhánh 20, hoặc Node.js 22.12 trở lên. Khởi động backend trước, rồi chạy các lệnh sau từ thư mục frontend.

```sh
npm ci
npm run dev
```

Mở [http://localhost:5173](http://localhost:5173) để dùng giao diện.

## Kết nối với backend

Khi cần đổi địa chỉ backend, đặt các giá trị sau trong tệp `.env.local` của frontend rồi khởi động lại Vite.

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api/v1
VITE_WS_URL=http://localhost:8080/ws
```

Frontend đọc dữ liệu qua API. Profile đang chạy ở backend quyết định cơ sở dữ liệu mà trang web sử dụng. Các biến `VITE_*` được đưa vào mã chạy trên trình duyệt, vì vậy chỉ dùng chúng cho giá trị công khai như địa chỉ API và điểm kết nối nhắn tin.

## Đăng ký tài khoản

Form hiển thị trạng thái từng tiêu chí khi nhập mật khẩu. Mật khẩu đăng ký dài từ 6 đến 72 ký tự và có ít nhất một chữ hoa, một chữ thường, một ký tự đặc biệt và một chữ số. Mật khẩu nhập lại phải khớp.

## Build

Dùng `npm run build` để kiểm tra kiểu TypeScript và tạo bản build trong thư mục `dist/`.
