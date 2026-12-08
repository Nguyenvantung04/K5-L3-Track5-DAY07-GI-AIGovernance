# Phân công công việc · Nhóm GI · L3 Track 5 · Ngày 7

> Tài liệu phân công nội bộ theo [TEAM.md](TEAM.md), [RULES.md](RULES.md), [CHECKPOINTS.md](CHECKPOINTS.md), [RUBRIC.md](RUBRIC.md) và [SUBMISSION.md](SUBMISSION.md). Tuyệt đối không đưa họ tên thật hoặc MSSV lên repo công khai.

## 1. Thành viên nhóm (chỉ dùng tên GitHub)

- **`@Nguyenvantung04`** — Nhóm trưởng
- **`@phamtuan2xx3-alt`** — Thành viên
- **`@BSFactor`** — Thành viên

---

## 2. Luật bắt buộc của bài lab (tuyệt đối không vi phạm)

1. **Ẩn thông tin cá nhân trên repo công khai ([TEAM.md](TEAM.md), [RULES.md](RULES.md)):**
   - Trong [TEAM.md](TEAM.md), **chỉ dùng tên GitHub**, **để trống** cột Họ và tên, MSSV.
   - Không đưa dữ liệu cá nhân thật, mật khẩu, API key vào repo, prompt hoặc trợ lý AI.
2. **Không sửa `du-lieu/` ([RULES.md](RULES.md), [RUBRIC.md](RUBRIC.md)):**
   - Chỉ chỉnh sửa file trong `ngay-07/`, `capstone/` và `TEAM.md`.
3. **Yêu cầu phải có con số & Owner là chức danh nghiệp vụ ([RUBRIC.md](RUBRIC.md)):**
   - Mọi yêu cầu kiểm được và rủi ro phải có chỉ số, ngưỡng số, nhịp kiểm và **Owner là chức danh nghiệp vụ** (không ghi `Data Engineering`, `IT`, `Team Data`).
4. **Phân loại theo Luật 134/2025/QH15, QĐ 33/2026/QĐ-TTg & NĐ 142/2026/NĐ-CP:**
   - Chỉ xếp `CAO` khi thuộc 1 trong 6 lĩnh vực của Danh mục QĐ 33/2026; nêu rõ mục đã đối chiếu trong `ly_do_phan_loai`.
5. **Quy định Git & nộp bài ([SUBMISSION.md](SUBMISSION.md)):**
   - Làm chung trên nhánh `main` của fork nhóm; đẩy kèm `ket-qua/so-lieu-datasheet.md`. **Không mở Pull Request vào repo đề bài.**

---

## 3. Xoay vòng vai qua 3 Chu trình & Lab 7

| Chặng | Đầu ra & Lệnh kiểm tra | Người gõ | Người đọc | Người chạy |
|---|---|---|---|---|
| **Chu trình 1** · Vòng đời AI | `ngay-07/vong-doi.csv` · `python3 scripts/kiem_vong_doi.py` | `@Nguyenvantung04` | `@phamtuan2xx3-alt` | `@BSFactor` |
| **Chu trình 2** · Rủi ro AI | `ngay-07/su-co.csv` · `python3 scripts/kiem_su_co.py` | `@phamtuan2xx3-alt` | `@BSFactor` | `@Nguyenvantung04` |
| **Chu trình 3** · Yêu cầu kiểm được | `ngay-07/yeu-cau-kiem-duoc.csv` (Y1–Y4) · `python3 scripts/kiem_yeu_cau_ai.py` | `@BSFactor` | `@Nguyenvantung04` | `@phamtuan2xx3-alt` |
| **Lab 7** · Lab A + Lab B | Các file Lab A, Lab B, `ngay-07/lab-7.md` | `@Nguyenvantung04` | `@phamtuan2xx3-alt` | `@BSFactor` |

---

## 4. Phân mảng phụ trách sâu (Lab A · Lab B · Capstone)

### `@Nguyenvantung04` (Nhóm trưởng) — Điều phối, Chu trình 1, Lab A (Bước 1 & 3), Lab B (Bước 9) & Chốt nộp
- **Điều phối & Kiểm tra:** Chạy `python3 check_setup.py`, cập nhật `TEAM.md`, rà soát xung đột nhánh `main`, chạy `python3 -m labkit` (mốc Lab 7) và `python3 -m labkit --capstone` chốt nộp.
- **Chu trình 1:** Gõ `ngay-07/vong-doi.csv` (đặt 8 kiểm soát Ngày 3–6 lên 7 giai đoạn vòng đời AI).
- **Lab A · Bước 1 (`ngay-07/quyet-dinh-nguon.csv`):** Đánh giá 4 nguồn dữ liệu (`DUNG`, `DUNG_CO_DIEU_KIEN`, `LOAI`) kèm căn cứ nguồn gốc/pháp lý.
- **Lab A · Bước 3 (`ngay-07/quyet-dinh-thuoc-tinh.csv`):** Xử lý từng cột làm đặc trưng, giữ để kiểm định hay bỏ (lưu ý biến đại diện như `ten_dem`, `vung`).
- **Lab B · Bước 9 (`ngay-07/risk-register.csv`):** Lập ≥ 8 rủi ro (có DriverFast `A10`, 1 hệ thống tác động `CAO`, 1 công cụ shadow; đủ nhóm NIST, khả năng/tác động 1–5, bằng chứng có số, Owner chức danh nghiệp vụ).

### `@phamtuan2xx3-alt` — Chu trình 2, Lab A (Bước 2, 4, 5) & Capstone Charter
- **Chu trình 2:** Gõ `ngay-07/su-co.csv` (6 sự cố AI thật, loại rủi ro, nhóm NIST, mức theo Luật 134).
- **Lab A · Bước 2, 4, 5 (`ngay-07/datasheet.md` & `yeu-cau-kiem-duoc.csv`):** Điền mục 1–7 và dòng Kết luận trong `ngay-07/datasheet.md` dựa trên số liệu từ `ket-qua/so-lieu-datasheet.md`; bổ sung `Y5`, `Y6` vào `ngay-07/yeu-cau-kiem-duoc.csv`.
- **Capstone (hạn 23:59):** Viết mục **"Quản trị AI"** trong `capstone/van-hanh/charter-v0.md` dựa trên danh mục AI và risk register của Lab B.

### `@BSFactor` — Chu trình 3, Lab B (Bước 7 & 8) & Ghi chép kết quả
- **Chu trình 3:** Gõ `ngay-07/yeu-cau-kiem-duoc.csv` (`Y1–Y4`).
- **Lab B · Bước 7 (`ngay-07/khao-sat-phan-loai.csv`):** Phân loại 14 phản hồi khảo sát (đã có, shadow AI, trùng, tranh luận) và thêm dòng shadow AI vào `capstone/khung-ai/danh-muc-ai.csv` (`shadow_ai = CO`).
- **Lab B · Bước 8 (`capstone/khung-ai/danh-muc-ai.csv`):** Điền `muc_rui_ro_luat` và `ly_do_phan_loai` đối chiếu Danh mục QĐ 33/2026 & NĐ 142/2026 Điều 6 khoản 3.
- **Kiểm tra & Ghi chép (`ngay-07/lab-7.md`):** Chạy `kiem_datasheet.py`, `kiem_khao_sat.py`, `kiem_danh_muc_ai.py`, `kiem_risk_register.py`, ghi đầy đủ kết quả vào `ngay-07/lab-7.md` và đẩy kèm `ket-qua/so-lieu-datasheet.md`.

---

## 5. Việc cá nhân (tự làm, không làm thay)
1. Tự điền mục `## INDIVIDUAL` dưới tên GitHub của mình trong [TEAM.md](TEAM.md) (để trống Họ tên & MSSV).
2. Làm phiếu ra lớp trên giấy (2:45–3:00).
3. Mỗi thành viên tự nộp **link fork chung** lên LMS và làm bài viết sau buổi theo [docs/handouts/19-phieu-ra-lop-va-bai-ve-nha.md](docs/handouts/19-phieu-ra-lop-va-bai-ve-nha.md).
