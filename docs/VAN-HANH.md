# Vận hành Programming EDU trên GitHub

Mọi thứ về việc ai làm gì, đang kẹt ở đâu, chờ ai quyết đều nằm trên GitHub. Không còn bảng việc ở máy riêng.

Trạng thái các điều dưới đây: **[ĐỀ XUẤT]** cho tới khi chủ dự án xác nhận.

## 1. Mỗi thứ nằm ở đâu

| Cần | Nơi |
|:--|:--|
| Một việc cần làm, một lỗi, một câu hỏi cần quyết | Issue, dùng mẫu có sẵn |
| Toàn cảnh, ai đang giữ việc gì | [Bảng công việc](https://github.com/orgs/ProgrammingEdu-USTH/projects/1) |
| Mốc thời gian | Milestone (hiện là *Production 31/12/2026*) |
| Ai có trách nhiệm với phần nào của mã | `CODEOWNERS` trong từng repo, theo team |
| "Ai đang chờ ai" | Issue nhãn `nhip-tuan`, tự đăng sáng thứ Hai |

## 2. Một việc đi qua các cột

`Todo` → `In Progress` → `In Review` → `Done`, thêm cột `Cho quyet` khi việc đang chờ chủ dự án.

1. Mở issue bằng mẫu **Việc**; bắt buộc có *Mục tiêu* và *Xong khi*. Ghi bị chặn bởi gì nếu có.
2. Việc được giao thì người nhận tự chuyển sang `In Progress`. Mỗi người tối đa **2 việc đang làm** cùng lúc.
3. Mở **PR nháp sớm**, nhánh đặt tên `<loại>/<số-issue>-<tên-ngắn>`, PR nhỏ (khoảng 400 dòng, 20 file) để người duyệt đọc hết trong một lượt.
4. Xin duyệt thì chuyển `In Review`. Người duyệt trả lời trong **24 giờ làm việc**.
5. **Người gộp không phải người viết PR.** Gộp xong, issue tự đóng nhờ `Closes #N`.
6. Cần chủ dự án quyết thì chuyển `Cho quyet` và ghi *Câu hỏi*, *Lựa chọn*, *Khuyến nghị* (mẫu **Cần quyết**).

## 3. Team, mảng và nhãn

| Team | Mảng (nhãn) | Phạm vi |
|:--|:--|:--|
| `frontend` | `area:frontend` | Thư mục `frontend/` của pe-usth |
| `backend-db` | `area:backend`, `area:ha-tang`, `area:ml-ai` | API, Prisma, runner Đấu trường; dữ liệu và mô hình (ML/AI) |
| `giao-trinh` | `area:giao-trinh` | Repo Giao_Trinh_PE |
| `production` | `area:ha-tang` | CI, deploy, quy trình trên `main` |

Nhãn `area:*` tự gắn từ trường *Mảng* của issue.

## 4. Vai trò

- **Chủ dự án** (`PCBoiz`): chỉ định việc, quyết các việc ở cột `Cho quyet`, quyết cái gì được lên production.
- **Reviewer giáo trình** (`NguyenNammmm`, thay `SiPhung953` theo quyết định của chủ dự án 04/12/2026; `doancongminh23bi14287` phụ trợ thủ công): chỉ review PR của Giao_Trinh_PE. Mọi PR vào Giao_Trinh_PE tự mời reviewer qua `CODEOWNERS` (sau khi PR đổi `CODEOWNERS` được gộp).
- **Nhân sự theo dõi của chủ dự án** (`hoanglongabudhabi-dotcom`): được @ trên mọi việc đang mở để theo dõi tiến độ và báo lại chủ dự án khi có thay đổi, kẹt hoặc trễ hạn. Có quyền đọc bảng công việc. Không quyết thay chủ dự án.
- **Thành viên team**: nhận việc thuộc mảng của team mình theo bảng công việc.

## 5. Nhịp tuần

- **Thứ Hai 08:00**: workflow `Nhịp tuần` đăng issue liệt kê PR sẵn sàng gộp, PR kẹt chờ sửa hoặc chờ duyệt, PR nháp quá 7 ngày, và tải theo người.
- Dùng issue đó làm nền cho buổi chia việc đầu tuần; việc nào không có người nhận hoặc không có nhãn thì xử lý ngay.

## 6. Quy tắc an toàn (repo công khai)

- Khoá, token, URL endpoint cơ sở dữ liệu, đáp án bài tập, dữ liệu học viên: **không** dán vào issue, PR hay commit.
- Việc nhạy cảm (đổi khoá, quyền truy cập) báo trực tiếp cho chủ dự án, không mở issue công khai.
- Nội dung giáo trình chỉ sửa ở Giao_Trinh_PE, không sửa bản chép trong pe-usth.

## 7. Cấu hình cần bấm tay một lần (GitHub không cho đặt qua API)

Trong bảng công việc: **⋯ → Workflows**, bật:

- *Item added to project* → đặt Status = `Todo`
- *Item closed* → đặt Status = `Done`
- *Pull request merged* → đặt Status = `Done`
- *Auto-add to project* cho `pe-usth` và `Giao_Trinh_PE` (lọc `is:issue,pr is:open`)

Nhờ đó cột trạng thái tự chạy, không ai phải kéo thẻ bằng tay.

## 7. Tài liệu ở đâu

Mọi tài liệu của tổ chức có mục lục ở repo riêng tư `ProgrammingEdu-USTH/tai-lieu` (chỉ thành viên thấy). Tài liệu mà mã hoặc CI còn đọc thì giữ ở repo nguồn và được sao về đó mỗi ngày; muốn sửa thì sửa ở repo nguồn.
