# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** GI
**Phiên bản tập dữ liệu:** v1.0 (giữ nguồn S1B_APP 2025–2026 sau khi lọc bỏ 23 hồ sơ đã phản đối huấn luyện, còn 977/2.600 hồ sơ gốc; lập ngày 08/12/2026)

## 1. Động cơ
- Tập dữ liệu được lập để huấn luyện mô hình **DriverFast** hỗ trợ rút ngắn thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày; do Phòng Tuyển dụng tài xế đề xuất và CaseCo đầu tư ngân sách.
- Mô hình học từ tập này sẽ đưa ra đề xuất duyệt hoặc từ chối hồ sơ ứng viên tài xế mới trước vòng phỏng vấn/nhận việc, ảnh hưởng trực tiếp đến cơ hội việc làm và thu nhập của ứng viên.

## 2. Thành phần
- Mỗi dòng là một hồ sơ ứng tuyển tài xế gồm 15 cột; sau khi giữ duy nhất nguồn `S1B_APP` (1.000 hồ sơ) và lọc bỏ 23 hồ sơ đã phản đối huấn luyện còn **977 hồ sơ** (từ 2.600 hồ sơ ban đầu của 4 nguồn).
- Tỷ trọng và tỷ lệ duyệt theo nhóm:
  - Giới tính: Nam 855 (88%, duyệt 54%, điểm test TB 73,2), Nữ 122 (**12%, dưới 15%**, duyệt 48%, điểm test TB **75,4**); tỷ số tỷ lệ duyệt là **0,88**.
  - Nhóm tuổi: `<30` 262 (27%, duyệt 54%, test TB 73,4), `30-39` 418 (43%, duyệt 55%, test TB 73,0), `40-49` 257 (26%, duyệt 51%, test TB 74,2), `50+` 40 (**4%, dưới 15%**, duyệt 42%, test TB **74,1**); tỷ số tỷ lệ duyệt là **0,77 (dưới 0,80)**.
  - Khu vực: `NOI_THANH` 427 (44%, duyệt 57%, test TB 73,6), `NGOAI_THANH` 358 (37%, duyệt 57%, test TB 73,6), `TINH_LAN_CAN` 192 (20%, duyệt **38%**, test TB **73,0**); tỷ số tỷ lệ duyệt là **0,66 (dưới 0,80)**.
- Dữ liệu thiếu dồn vào một nhóm: cột `nam_kinh_nghiem` thiếu **25%** ở Nữ so với **3%** ở Nam (chênh lệch 22 điểm phần trăm).
- Cột nhận diện người và biến đại diện (Cramér's V >= 0,20): `ho_ten` nhận diện trực tiếp cá nhân và `ten_dem` tách từ `ho_ten` có **V = 1,00** với `gioi_tinh`; `thiet_bi` là biến đại diện cho `nhom_tuoi` (**V = 0,33**); trạng thái thiếu của `nam_kinh_nghiem` là biến đại diện cho `gioi_tinh` (**V = 0,30**).

## 3. Thu thập
- `S1A_APP` (900 hồ sơ, 2023–2024, tương quan điểm test–nhãn `+0,42`): thu qua app để xét tuyển, chỉ có điều khoản chung "cải thiện dịch vụ", không có ô đồng ý riêng cho huấn luyện AI. `S1B_APP` (1.000 hồ sơ, 2025–2026, tương quan `+0,40`, 23 hồ sơ phản đối): thu qua app để xét tuyển, có ô đồng ý riêng không bật sẵn cho mục đích huấn luyện mô hình đã ẩn tên. `S2_MOI_GIOI` (450 hồ sơ, 2024, tương quan `-0,11`): mua từ công ty môi giới giá 120 triệu đồng, không rõ mục đích ban đầu và không có bằng chứng đồng ý. `S3_DOI_TAC` (250 hồ sơ, 2023, tương quan `+0,38`): chuyển giao theo hợp đồng sáp nhập hãng taxi cho mục đích vận hành đội xe, không có sự đồng ý huấn luyện AI.
- Đã loại 3 nguồn (`S1A_APP` do thiếu sự đồng ý riêng cho mục đích huấn luyện theo Luật 91/2025; `S2_MOI_GIOI` do không có cơ sở pháp lý/đồng ý và nhãn tự gán có tương quan âm `-0,11` với điểm test; `S3_DOI_TAC` do sai mục đích sử dụng theo hợp đồng và nhãn theo tiêu chí hãng cũ khác CaseCo). Chỉ giữ `S1B_APP` có điều kiện lọc 23 hồ sơ đã phản đối.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` (`DUYET`/`TU_CHOI`) do nhân viên tuyển dụng CaseCo gán khi xét duyệt hồ sơ thực tế năm 2025–2026. Nhãn lặp lại thiên lệch lịch sử của người gán: dù điểm bài test trung bình của Nữ (75,4) cao hơn Nam (73,2), nhóm `50+` (74,1) cao hơn nhóm `30-39` (73,0), và `TINH_LAN_CAN` (73,0) gần bằng nội/ngoại thành (73,6), tỷ lệ được duyệt lại thấp hơn rõ rệt (Nữ 48% so với Nam 54%; `50+` 42% so với `30-39` 55%, tỷ số 0,77; `TINH_LAN_CAN` 38% so với 57%, tỷ số 0,66).
- Nhóm đã lọc bỏ toàn bộ 1.600 hồ sơ của 3 nguồn bị loại và 23 hồ sơ có `phan_doi_huan_luyen=co` trong `S1B_APP` (còn 977 hồ sơ); loại bỏ các cột định danh/biến đại diện mạnh (`ho_ten`, `thiet_bi`, `phan_doi_huan_luyen`, `nguon`, `nam`), tách các thuộc tính nhạy cảm (`gioi_tinh`, `tuoi`, `hon_nhan`) sang nhánh `KIEM_DINH` không đưa vào mô hình, giữ `ma_ho_so` làm khóa truy vết và chuẩn hóa cột `nam_kinh_nghiem` trước huấn luyện.

## 5. Mục đích sử dụng
- Được dùng cho: huấn luyện và kiểm định nội bộ mô hình hỗ trợ sàng lọc sơ bộ hồ sơ tài xế DriverFast (dạng `HO_TRO`, nhân viên tuyển dụng xem xét và ra quyết định cuối) sau khi đáp ứng đủ điều kiện kiểm định công bằng và lọc dữ liệu.
- Không được dùng cho: (1) không dùng để ra quyết định từ chối tự động hoàn toàn không có con người rà soát và cơ chế khiếu nại; (2) không dùng để đánh giá hiệu suất, xếp hạng thưởng/phạt hay chấm điểm an toàn/tín dụng cho tài xế đang làm việc; (3) không dùng để huấn luyện mô hình cho bên thứ ba hoặc phục vụ quảng cáo/tiếp thị thương mại.

## 6. Phân phối
- Áp dụng ma trận truy cập Ngày 5 (RBAC kết hợp ABAC): dữ liệu huấn luyện thuộc lớp Hạn chế (chứa dữ liệu cá nhân ứng viên), chỉ cấp quyền đọc dạng đã ẩn định danh cho nhóm Khoa học dữ liệu phục vụ huấn luyện và nhánh `KIEM_DINH` riêng biệt cho bộ phận Kiểm định rủi ro/Tuyển dụng khi đo công bằng; mọi lượt truy cập phải được Trưởng phòng Tuyển dụng tài xế phê duyệt và ghi nhật ký. Tuyệt đối không chia sẻ ra ngoài CaseCo và không dán lên công cụ AI công cộng.

## 7. Bảo trì
- Owner của tập dữ liệu là **Trưởng phòng Tuyển dụng tài xế** (Data Engineering/IT chỉ là custodian vận hành hạ tầng). Tập dữ liệu và datasheet được cập nhật định kỳ hằng quý hoặc trước mỗi phiên bản huấn luyện mới.
- Khi ứng viên yêu cầu xóa, rút đồng ý hoặc phản đối huấn luyện (theo Luật 91/2025 và NĐ 356), bộ phận Tuyển dụng ghi nhận, cập nhật cờ phản đối và xóa hồ sơ khỏi tập huấn luyện có bằng chứng xóa trong thời hạn luật định, đồng thời đánh dấu bắt buộc loại trừ hồ sơ đó ở chu kỳ huấn luyện lại gần nhất của DriverFast.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Nguồn `S1B_APP` sau khi lọc bỏ 23 hồ sơ phản đối còn 977 hồ sơ có cơ sở đồng ý riêng hợp lệ và tương quan điểm test–nhãn tích cực (+0,40), nên có thể dùng làm nền tảng thử nghiệm. Tuy nhiên, tập dữ liệu còn thiên lệch nhãn rõ rệt theo khu vực (tỷ số duyệt 0,66 < 0,80) và nhóm tuổi (tỷ số 0,77 < 0,80), thiếu đại diện ở Nữ (12%) và `50+` (4%), chênh lệch thiếu dữ liệu `nam_kinh_nghiem` (Nữ 25% so với Nam 3%, V = 0,30) cùng biến đại diện mạnh (`ten_dem` V = 1,00; `thiet_bi` V = 0,33). Do đó chỉ được phép sử dụng khi đáp ứng đầy đủ hai điều kiện ràng buộc Y5 và Y6 trong `ngay-07/yeu-cau-kiem-duoc.csv` và chỉ triển khai ở chế độ hỗ trợ con người quyết định.
