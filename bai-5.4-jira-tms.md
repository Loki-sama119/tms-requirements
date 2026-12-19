# Bài thực hành 5.4: Quản lý yêu cầu TMS trên Jira

**Sinh viên: Nguyễn Văn Thắng**

Đây là bản minh chứng công khai của bài thực hành, không phải dashboard Jira trực tiếp. Dữ liệu trong bài là mô phỏng. [Dashboard Jira gốc](https://ictu-team-rrmpimc3.atlassian.net/jira/dashboards/10001) yêu cầu quyền truy cập.

## Dự án và dữ liệu

- **TMS — Quản lý Đào tạo**, mã **TMS**, dự án Scrum (company-managed), tách khỏi KAN.
- Đã nhập **13 mục**: 3 Epic (NEED), 8 Story (3 FEAT và 5 UC), 2 Task (SUPL). Đã cấu hình loại mục **Change Request**; không tạo bản ghi giả để tăng số lượng.
- **5 trường tùy chỉnh**: NEED ID, FEAT ID, Kano Category, MoSCoW Priority, Acceptance Criteria. Ví dụ TMS-7 có NEED-01, FEAT-01, Kano Basic và MoSCoW Must-have.

| Mã Jira | Loại | Yêu cầu | Epic cha | FEAT ID |
| --- | --- | --- | --- | --- |
| TMS-1 | Epic | NEED-01: Tự động hóa đăng ký môn học | — | — |
| TMS-2 | Epic | NEED-02: Minh bạch thông tin đào tạo | — | — |
| TMS-3 | Epic | NEED-03: Cảnh báo học vụ sớm | — | — |
| TMS-4 | Story | FEAT-01: Đăng ký môn học trực tuyến | TMS-1 | FEAT-01 |
| TMS-5 | Story | FEAT-02: Xếp thời khóa biểu tự động | TMS-1 | FEAT-02 |
| TMS-6 | Story | FEAT-03: Tra cứu thông tin đào tạo | TMS-2 | FEAT-03 |
| TMS-7 | Story | UC-DK-01: Sinh viên đăng ký môn học | TMS-1 | FEAT-01 |
| TMS-8 | Story | UC-DK-02: Sinh viên hủy đăng ký môn học | TMS-1 | FEAT-01 |
| TMS-9 | Story | UC-DK-03: Sinh viên xem lịch sử đăng ký | TMS-1 | FEAT-01 |
| TMS-10 | Story | UC-TKB-01: Phòng Đào tạo xếp và duyệt thời khóa biểu | TMS-1 | FEAT-02 |
| TMS-11 | Story | UC-CTDT-01: Sinh viên tra cứu chương trình đào tạo | TMS-2 | FEAT-03 |
| TMS-12 | Task | SUPL-P-01: Hiệu năng ở tải 5.000 CCU | TMS-1 | FEAT-01 |
| TMS-13 | Task | SUPL-U-01: Khả dụng khi tra cứu CTĐT | TMS-2 | FEAT-03 |

## Truy vết và kiểm tra khoảng trống

**11 liên kết Relates** đã được kiểm tra. Parent liên kết mục con với Epic; Relates liên kết UC/SUPL với FEAT hoặc UC có liên quan.

| Mục | Các mục liên quan |
| --- | --- |
| TMS-7 (UC-DK-01) | TMS-4 |
| TMS-8 (UC-DK-02) | TMS-4 |
| TMS-9 (UC-DK-03) | TMS-4 |
| TMS-10 (UC-TKB-01) | TMS-5 |
| TMS-11 (UC-CTDT-01) | TMS-6 |
| TMS-12 (SUPL-P-01) | TMS-4, TMS-5, TMS-7, TMS-10 |
| TMS-13 (SUPL-U-01) | TMS-6, TMS-11 |

Ba truy vấn sau trả về **0 mục** trong dữ liệu bài tập tại thời điểm kiểm tra:

```sql
project = TMS AND labels = use-case AND parent IS EMPTY
project = TMS AND labels = use-case AND "FEAT ID" IS EMPTY
project = TMS AND labels = supl AND issueLinkType IS EMPTY
```

Hai truy vấn đầu chỉ kiểm các mục có nhãn `use-case`; kết quả rỗng không đảm bảo phát hiện các mục bị thiếu luôn nhãn.

## Quy trình và dashboard

- **RE Lifecycle:** Proposed → In Analysis → Specified → In Development → In Review → Verified → Done.
- Đã xuất bản hai quy tắc kiểm tra lịch sử trạng thái: trước **In Development** phải qua **Specified**; trước **Done** phải qua **Verified**. Không chuyển trạng thái các mục thật để chạy thử các trường hợp bị chặn.
- **TMS RE Dashboard:** Filter Results, Pie Chart theo Status, Two Dimensional Filter Statistics theo Issue Type × Status và Created vs. Resolved Chart. Cả bốn dùng bộ lọc **TMS — Toàn bộ yêu cầu**; dashboard tại thời điểm chụp hiển thị 13 mục ở Proposed.
- Đã cấu hình đăng ký báo cáo **cá nhân** cho bộ lọc trên vào **08:00 sáng thứ Hai (giờ Việt Nam)**.

![Ảnh dashboard TMS trên Jira, lược bỏ thanh điều hướng và thông tin tài khoản](jira-tms-dashboard.jpg)


![Biểu đồ trạng thái và danh sách mục trong dashboard](jira-tms-ket-qua.jpg)
