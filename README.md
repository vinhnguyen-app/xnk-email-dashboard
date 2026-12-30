# Dashboard Quản lý Email XNK — Seojin Vina

Ứng dụng web tĩnh (HTML/CSS/JS) quản lý luồng email Xuất Nhập Khẩu từ tài khoản `thicckhq@gmail.com` và Google Sheet [`1go8P1giWqr2b3cMDOg9Wo3Yji5X7YTmggWH_3Tbfvfs`](https://docs.google.com/spreadsheets/d/1go8P1giWqr2b3cMDOg9Wo3Yji5X7YTmggWH_3Tbfvfs/edit).

## Tính năng chính

- **4 Nghiệp vụ XNK**: `1_Export`, `2_Import`, `3_Domestic Export`, `4_Domestic Import`
- **5 Thẻ quản lý**: `Quản lý giao việc`, `Cần kiểm tra dữ liệu`, `Quan trọng - Cần xử lý`, `Khác`, `Chưa phân loại`
- **Quy tắc ghi nhớ (`Quy tắc ghi nhớ`)**: Lưu từ khóa / email người gửi để tự động phân loại các email mới ở tab `Chưa phân loại`
- **Liên kết trực tiếp Gmail & Google Sheet**: Mở nhanh từng email thread qua `Email Thread ID`, đồng bộ trực tiếp qua Google Sheet GViz hoặc Google Apps Script 2 chiều.
- **Lưu trữ cục bộ (`localStorage`) + Xuất JSON**.

## Triển khai

Mở trực tiếp `index.html` trên trình duyệt hoặc bật **GitHub Pages** từ nhánh `main` của repository.
