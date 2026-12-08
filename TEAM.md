# TEAM · Track 5 · Day 07

- **Tên nhóm:** GI
- **Lớp:** L3 Track 5
- **Nhóm đọc chéo datasheet của chúng tôi:**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | Nguyenvantung04 | Nguyễn Văn Tùng | 2A202603471 | Nhóm trưởng · Chu trình 1 (gõ), Lab A (bước 1 nguồn gốc & bước 3 thuộc tính), Lab B (bước 9 risk register), chốt kiểm `labkit` & nộp bài |
| 2 | phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Chu trình 2 (gõ), Lab A (bước 2, 4, 5 `datasheet.md` & Y5–Y6), Capstone (mục "Quản trị AI" trong `charter-v0.md`) |
| 3 | BSFactor | Nguyễn Nam Khánh | 2A202603871 | Chu trình 3 (gõ Y1–Y4), Lab B (bước 7 khảo sát & bước 8 danh mục AI theo luật), chạy script kiểm tra & ghi `ngay-07/lab-7.md` |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | @Nguyenvantung04 | @phamtuan2xx3-alt | @BSFactor |
| Chu trình 2 · rủi ro AI | @phamtuan2xx3-alt | @BSFactor | @Nguyenvantung04 |
| Chu trình 3 · yêu cầu kiểm được | @BSFactor | @Nguyenvantung04 | @phamtuan2xx3-alt |
| Lab 7 | @Nguyenvantung04 | @phamtuan2xx3-alt | @BSFactor |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Nguyenvantung04

- Việc đã làm: Thực hiện Chu trình 1 (`ngay-07/vong-doi.csv`), Lab A Bước 1 & 3 (`ngay-07/quyet-dinh-nguon.csv`, `ngay-07/quyet-dinh-thuoc-tinh.csv`, chạy sinh `ket-qua/so-lieu-datasheet.md`), và Lab B Bước 9 (`ngay-07/risk-register.csv` với 8 rủi ro có bằng chứng số).
- Điều học được: Bỏ cột nhạy cảm (`gioi_tinh`, `tuoi`, `hon_nhan`) khỏi đặc trưng không tự động làm mô hình hết thiên lệch vì biến đại diện (`ten_dem` V=1.00, `thiet_bi` V=0.33, `nam_kinh_nghiem` thiếu 25% ở Nữ vs 3% ở Nam) vẫn mang thông tin nhạy cảm; cần giữ riêng thuộc tính nhạy cảm để kiểm định công bằng trước khi phát hành.

### @phamtuan2xx3-alt

- Việc đã làm: Gõ và hoàn thiện Chu trình 2 (`ngay-07/su-co.csv`), viết `ngay-07/datasheet.md` (7 mục kèm số liệu thực đo tập `S1B_APP` 977 hồ sơ và kết luận `DUNG_CO_DIEU_KIEN`), bổ sung điều kiện `Y5–Y6` vào `ngay-07/yeu-cau-kiem-duoc.csv`, và hoàn thiện mục "Quản trị AI" trong `capstone/van-hanh/charter-v0.md`.
- Điều học được: Bỏ trực tiếp cột nhạy cảm như `gioi_tinh` không loại bỏ được thiên lệch vì biến đại diện (`ten_dem` V = 1,00; `thiet_bi` V = 0,33; thiếu `nam_kinh_nghiem` V = 0,30) và chính nhãn quyết định lịch sử vẫn truyền thiên lệch vào mô hình; cần giữ thuộc tính nhạy cảm ở nhánh `KIEM_DINH` riêng để đo công bằng trước phát hành.

### @BSFactor

- Việc đã làm: Hoàn thiện Y1–Y4 trong `ngay-07/yeu-cau-kiem-duoc.csv` với chỉ số, ngưỡng, dữ liệu, owner và tần suất kiểm tra; phân loại 14 phản hồi khảo sát, nhận diện 4 công cụ shadow AI và bổ sung danh mục AI cùng mức rủi ro sơ bộ. Chạy các script kiểm tra và hoàn thiện câu trả lời trong `ngay-07/lab-7.md` theo số liệu 977 hồ sơ sau lọc.
- Điều học được: Nguyên tắc AI chỉ kiểm tra được khi chuyển thành yêu cầu có chỉ số và ngưỡng cụ thể. Mức rủi ro theo luật và tác động nội bộ cần đánh giá riêng: DriverFast được xếp sơ bộ `THAP` theo phạm vi trong bài nhưng vẫn có tác động `CAO` đến cơ hội việc làm, nên cần kiểm định công bằng, người có quyền xem lại và cơ chế khiếu nại.
