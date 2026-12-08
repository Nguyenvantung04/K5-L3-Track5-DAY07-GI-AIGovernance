# Lab 7: ghi chép của nhóm

**Nhóm:** GI   **Thành viên có mặt:** @Nguyenvantung04, @phamtuan2xx3-alt, @BSFactor

## Bốn câu hỏi

1. **Nguồn dữ liệu cần cân nhắc kỹ trước khi quyết định**

   Nhóm cân nhắc lâu nhất ở nguồn `S1A_APP` vì nguồn này có tới 900 hồ sơ và tương quan điểm test–nhãn đạt +0,42 (cao nhất trong 4 nguồn), nên rất hấp dẫn về mặt lượng dữ liệu. Tuy nhiên, điều khoản chung về "cải thiện dịch vụ" không chứng minh sự đồng ý riêng cho huấn luyện AI theo Luật 91/2025, nên nhóm chốt loại `S1A_APP` cùng `S2_MOI_GIOI` và `S3_DOI_TAC`, chỉ giữ `S1B_APP` có điều kiện lọc 23 hồ sơ đã phản đối (còn 977 hồ sơ). Chất lượng dự đoán không thể thay thế căn cứ pháp lý sử dụng dữ liệu.

2. **Số liệu đáng chú ý và ảnh hưởng đến quyết định**

   Sau khi lọc nguồn, nhóm `TINH_LAN_CAN` có điểm test trung bình 73,0, gần với nội/ngoại thành 73,6, nhưng tỷ lệ được duyệt chỉ 38% so với 57%; tỷ số tỷ lệ duyệt là 0,66. Nhóm `50+` có điểm test trung bình 74,1, cao hơn nhóm `30-39` là 73,0, nhưng tỷ số tỷ lệ duyệt theo tuổi chỉ 0,77. Cần kiểm tra thiên lệch nhãn lịch sử, không thể coi nhãn duyệt là thước đo năng lực khách quan; các số này phù hợp với kết luận `DUNG_CO_DIEU_KIEN` trong datasheet và yêu cầu Y5 về kiểm định trước phát hành. Đây là tỷ lệ trên nhãn lịch sử, chưa phải kết quả của mô hình DriverFast.

3. **Bỏ `gioi_tinh` có làm mô hình hết thiên lệch theo giới không?**

   Không. Trên 977 hồ sơ, tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính; trạng thái thiếu `nam_kinh_nghiem` có V = 0,30. Cột kinh nghiệm thiếu ở Nữ 25% so với Nam 3%, chênh lệch 22 điểm phần trăm, nên mô hình vẫn có thể học thông tin đại diện dù bỏ `gioi_tinh`. Quyết định thuộc tính đã bỏ `ho_ten` và giữ riêng `gioi_tinh`, `tuoi`, `hon_nhan` để kiểm định; tuy nhiên `nam_kinh_nghiem` vẫn là đặc trưng nên cần xử lý thiếu dữ liệu và kiểm tra độ nhạy theo nhóm. Điền giá trị thiếu không tự động loại bỏ thiên lệch. Y6 đặt ngưỡng chênh lệch thiếu không quá 5 điểm phần trăm; Y1 và Y5 yêu cầu đo lại công bằng trên tập kiểm định độc lập.

4. **Hệ thống có mức theo luật khác tác động nội bộ**

   DriverFast A10 được xếp sơ bộ `THAP` theo luật nhưng tác động nội bộ `CAO`, vì khuyến nghị từ chối ảnh hưởng cơ hội việc làm và sinh kế ứng viên. Theo phạm vi nêu trong Handout 18, mục VI.5 của Danh mục QĐ 33/2026 áp dụng chấm điểm hồ sơ phục vụ quản lý nhà nước, dịch vụ công thuộc Bộ Xây dựng, không phải tuyển tài xế của doanh nghiệp. Vì vậy không suy từ việc xử lý hồ sơ trong lĩnh vực vận tải để xếp DriverFast vào mục này. A05 phát hiện gian lận và A08 SafeScore cũng có tác động nội bộ `CAO` dù mức luật sơ bộ `THAP`; vẫn cần quyền xem lại quyết định, kiểm soát giữ tiền/xét thưởng và xử lý khiếu nại. Các rủi ro tương ứng đã được ghi tại R01–R05 trong risk register.

## Câu hỏi nhóm mang sang Ngày 8

- Để cân nhắc đề xuất bổ sung tuyển dụng vào Danh mục, cần thêm bằng chứng nào ngoài tỷ số duyệt theo vùng 0,66, theo tuổi 0,77 và sự thiếu đại diện của nhóm `50+` chỉ 40/977 hồ sơ? Cần đo thêm số người bị ảnh hưởng, tỷ lệ từ chối sai theo nhãn năng lực được rà soát độc lập, số khiếu nại, tỷ lệ đảo quyết định và thiệt hại sinh kế; đồng thời phân biệt bất bình đẳng quan sát được với nguyên nhân gây ra nó.
- Nhân viên tuyển dụng có quyền và đủ thời gian xem hồ sơ gốc, hiểu lý do khuyến nghị và đảo quyết định hay chỉ xác nhận đầu ra AI? Cần đối chiếu Điều 8 khoản 2 của NĐ 142/2026 với quy trình thực tế và bằng chứng xem xét từng trường hợp trước khi kết luận có giám sát thực chất. Với nhóm `50+` hiện chỉ có 40 hồ sơ trong toàn bộ tập đã lọc, cần bổ sung dữ liệu đánh giá độc lập để đáp ứng yêu cầu tối thiểu 100 hồ sơ mỗi nhóm của Y1 trước khi kết luận đạt.

## Nguồn tham chiếu

- [Số liệu datasheet sau lọc](../ket-qua/so-lieu-datasheet.md), [quyết định nguồn](quyet-dinh-nguon.csv), [quyết định thuộc tính](quyet-dinh-thuoc-tinh.csv) và [datasheet](datasheet.md).
- [Yêu cầu Y1–Y6](yeu-cau-kiem-duoc.csv), [danh mục AI](../capstone/khung-ai/danh-muc-ai.csv), [risk register](risk-register.csv) và [Handout 18](../docs/handouts/18-huong-dan-lab-7.md).
- Nhóm có dùng trợ lý AI hỗ trợ rà soát khái niệm và bố cục trình bày; toàn bộ số liệu và kết luận đã được nhóm đối chiếu trực tiếp với ket-qua/so-lieu-datasheet.md, các file CSV của nhóm và slide theo RULES.md.
