# Bài nộp Chương 5 — Nguyễn Văn Thắng

1. [Bài 5.3: Bảng Kanban GitHub](https://github.com/users/Loki-sama119/projects/3)
2. [Bài 5.4: Bản minh chứng Jira](bai-5.4-jira-tms.md)

---

# TMS — Quản lý yêu cầu (ICTU)

Bài thực hành 5.3, Chương 5. Dữ liệu TMS trong repo là tình huống bài tập; trạng thái mô phỏng không phải bằng chứng đã lập trình hệ thống TMS.

- [Issues theo yêu cầu](https://github.com/Loki-sama119/tms-requirements/issues)
- [3 milestones](https://github.com/Loki-sama119/tms-requirements/milestones)
- [Mở mẫu issue](https://github.com/Loki-sama119/tms-requirements/issues/new/choose)
- [Ma trận truy vết NEED → FEAT → UC](TRACEABILITY.md)
- [Tự kiểm tra và cách xác minh](SELF-CHECK.md)

## Phạm vi và quy ước

2 NEED, 3 FEAT, 3 UC. Tên issue bắt đầu bằng mã yêu cầu chính thức. Trên mỗi issue FEAT, checklist chứa issue UC con; mỗi UC ghi FEAT ID và số issue FEAT cha. Các issue mẫu dùng dữ liệu giả định. Không dùng ngày thực cho milestone vì đề chỉ quy định tháng tương đối.

<a id="kanban-va-tu-dong-hoa"></a>
## Kanban và tự động hóa

Mở [Projects của tài khoản](https://github.com/users/Loki-sama119/projects) và chọn **TMS — Requirement Tracker** nếu đã được tạo. Trong Project, tạo hoặc chỉnh view dạng **Board**, **Group by → Status**. Sáu cột theo thứ tự: **Backlog → In Analysis → Specified → In Development → In Review → Done**. Ma trận ghi rõ trạng thái dự kiến cho từng issue.

Trong **Workflows**, xác minh hai thiết lập nộp bài:

1. **Auto-add to project**: chọn repo `Loki-sama119/tms-requirements`, bộ lọc `is:issue label:use-case`. Thêm thủ công tám issue hiện có trước khi thử quy tắc. Trạng thái mặc định cho item mới là **Backlog**.
2. **Item closed**: bật chuyển Status sang **Done**. Nếu có **Sync with issue status**, giữ tắt để không ghi đè sáu trạng thái tùy chỉnh.
3. Chụp riêng board và hai màn hình Workflows. Nếu kịp thử, tạo UC thử nghiệm có nhãn `use-case`, kiểm tra nó được tự thêm, rồi đóng để xác minh **Done**. Không đóng issue TMS đang mở chỉ để tạo số liệu.

Hai GitHub Actions nằm trong `.github/workflows/`: kiểm tra truy vết hằng tuần (thứ Hai 09:00 giờ Việt Nam, và chạy tay được) và gán `needs-analysis` cho issue mới trừ bug. Đây là bổ sung, không thay cho hai workflow built-in của Project.

