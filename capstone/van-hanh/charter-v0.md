# Charter quản trị dữ liệu CaseCo · v0 · Nhóm GI

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: Danh mục AI ([danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv)) gồm 11 hệ thống AI đang vận hành/đề xuất tại CaseCo (7 hệ thống AI chính thức `A01, A03, A05, A06, A08, A10, A11` và 4 công cụ shadow AI `A12–A15` phát hiện qua khảo sát 14 phản hồi), trong đó 8 hệ thống tác động nội bộ mức CAO gồm Phát hiện cuốc xe gian lận (`A05`), Điểm an toàn lái xe SafeScore (`A08`), DriverFast (`A10`), Chatbot hỗ trợ tài xế (`A11`) và 4 công cụ shadow AI (`A12–A15`); theo Luật 134/2025 & NĐ 142/2026 gồm 0 CAO, 2 TRUNG_BINH (`A06, A13`) và 9 THAP. CaseCo ưu tiên quản trị trước **DriverFast** (tác động trực tiếp sinh kế ứng viên, tập dữ liệu có thiên lệch theo khu vực 0,66 và tuổi 0,77 dù mức theo QĐ 33/2026 & NĐ 142/2026 là `THAP`) và khoanh vùng ngay 4 công cụ **shadow AI** có nguy cơ rò rỉ dữ liệu khách hàng, nhân sự, hợp đồng và mã nguồn.
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: Các kiểm soát K1–K8 ([vong-doi.csv](../../ngay-07/vong-doi.csv)) được tái sử dụng trực tiếp tại `DINH_HINH` (cơ sở pháp lý K6, DPIA K7), `DU_LIEU` (catalog/lineage K1, chất lượng K2, phân loại trường K3, đồng ý theo mục đích K6, quyền phản đối/xóa K8), `XAY_DUNG` (lineage đặc trưng K1, ma trận truy cập K4), `TRIEN_KHAI` (truy cập K4, quyền phản đối K8) và `THU_HOI` (lịch lưu giữ & tiêu hủy có bằng chứng K5).
- Kiểm soát mới riêng cho AI và giai đoạn của nó: Bổ sung kiểm soát lấp hai giai đoạn trống là `KIEM_DINH` (kiểm định công bằng theo nhóm với tỷ số duyệt ≥ 0,80, chặn biến đại diện Cramér's V ≥ 0,20, kiểm định ảo giác/tình huống biên trước phát hành) và `GIAM_SAT` (giám sát trôi dạt dữ liệu/mô hình, theo dõi tỷ lệ khiếu nại và tỷ lệ con người đảo quyết định định kỳ khi vận hành thực tế).
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: Mọi tập dữ liệu trước khi đưa vào huấn luyện đều bắt buộc có datasheet đủ 7 mục với số liệu thực đo (`ket-qua/so-lieu-datasheet.md`, mẫu tại [datasheet.md](../../ngay-07/datasheet.md)); quyền phê duyệt datasheet thuộc về **Trưởng phòng nghiệp vụ sở hữu hệ thống** (ví dụ Trưởng phòng Tuyển dụng tài xế cho DriverFast) phối hợp Pháp chế/Nhân sự bảo vệ DLCN, không giao cho Data Engineering hay IT.
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: Các thuộc tính được bảo vệ theo Bộ luật Lao động 2019 khoản 8 Điều 3 (`gioi_tinh`, `tuoi`, `hon_nhan`) không được đưa vào đặc trưng mô hình mà tách sang nhánh `KIEM_DINH` ([quyet-dinh-thuoc-tinh.csv](../../ngay-07/quyet-dinh-thuoc-tinh.csv)) để đo công bằng; đồng thời loại bỏ biến định danh/biến đại diện mạnh (`ho_ten` có `ten_dem` V = 1,00; `thiet_bi` V = 0,33) và xử lý chênh lệch thiếu dữ liệu `nam_kinh_nghiem` (Nữ 25% so với Nam 3%, V = 0,30).
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Chuyển hóa bốn nguyên tắc OECD cốt lõi (`QUYEN_CON_NGUOI`, `MINH_BACH`, `AN_TOAN`, `TRACH_NHIEM`) cùng hai điều kiện ràng buộc rút từ datasheet (`Y5`, `Y6`, mở rộng sang `TANG_TRUONG_BAO_TRUM`) trong [yeu-cau-kiem-duoc.csv](../../ngay-07/yeu-cau-kiem-duoc.csv) thành yêu cầu có chỉ số định lượng, ngưỡng số (ví dụ tỷ số duyệt ≥ 0,80, Cramér's V < 0,20, 100% hồ sơ phản đối được lọc), dữ liệu kiểm, owner là chức danh nghiệp vụ (`Trưởng phòng Tuyển dụng tài xế`) và nhịp kiểm định kỳ (`MOI_PHIEN_BAN`, `HANG_THANG`, `MOI_QUYET_DINH`).

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>
