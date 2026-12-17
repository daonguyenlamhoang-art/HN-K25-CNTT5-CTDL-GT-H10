BÀI LÀM PHA 2 – HACKATHON 01

Mã đề: 10

Họ tên: Đào Nguyễn Lâm Hoàng

Lớp: CNTT5

Link repository: https://github.com/daonguyenlamhoang-art/HN-K25-CNTT5-CTDL-GT-H10

Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Gemini

Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://share.gemini.google/Er52POCjpEYv

4.6. Máy rời hàng chờ

Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

[x] roi_hang

4.7. Kiểm thử roi_hang với pytest

Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

Kết quả chạy python -m pytest -q test_roi_hang.py

[Dán kết quả chạy thật của lệnh: python -m pytest -q test_roi_hang.py]

4.8. Kiểm chứng và phân tích

a) Kết quả chạy python kiem_chung.py

[Dán toàn bộ kết quả chạy thật của lệnh: python kiem_chung.py]

Trường hợp

Đúng/Sai so với Mục 4.6

Nếu Sai: chỗ sai

TH1. Hàng rỗng

Đúng



TH2. Hàng chỉ có 1 máy, máy đó rời hàng

Đúng



TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới

Đúng



TH4. Mã bảo hành không có trong hàng

Đúng



b) Độ phức tạp của roi_hang

Bước

Độ phức tạp (xấu nhất)

Lý do (một câu)

Tìm node có giá trị value

$O(n)$

Trong trường hợp xấu nhất (node ở cuối hàng hoặc không tồn tại), phải duyệt tuần tự qua toàn bộ $n$ node từ head đến tail.

Gỡ node khỏi hàng (đã biết node đó và node đứng trước)

$O(1)$

Chỉ cần cập nhật lại con trỏ next của node đứng trước (và cập nhật head, tail, _size nếu cần) với số thao tác không đổi.

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, độ phức tạp tổng thể của roi_hang vẫn là $O(n)$ vì danh sách liên kết đôi vẫn không hỗ trợ truy cập ngẫu nhiên theo giá trị nên ta vẫn phải duyệt tuần tự từ đầu hàng để tìm node có giá trị value.
