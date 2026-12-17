# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên: Đào Nguyễn Lâm Hoàng
- **Lớp: CNTT5
- **Link repository: https://github.com/daonguyenlamhoang-art/HN-K25-CNTT5-CTDL-GT-H10
- **Hệ điều hành (Windows/macOS): Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.12.10

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Trong trường hợp xấu nhất không tìm thấy hoặc máy nằm ở cuối danh sách, vòng lặp `for` phải duyệt qua hết n phần tử của `ds_may`. |
| loc_trung | O(n^2) | Vòng lặp `for` duyệt qua n phần tử của `ds_may` và ở mỗi bước kiểm tra `not in ket_qua` trên list mất tối đa O(n) khi các mã không trùng nhau. |
| goi_het | O(n^2) | Vòng lặp `while` chạy n lần và mỗi lần gọi `ds_cho.pop(0)` phải dịch chuyển các phần tử còn lại của list sang trái mất O(n). |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
PDDP
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Trường hợp cơ sở chỉ kiểm tra `len(ma) == 1` nên với chuỗi đối xứng độ dài chẵn (hoặc chuỗi rỗng), sau khi cắt hai đầu hàm gọi đệ quy xuống chuỗi rỗng `""` mà không dừng lại. Khi đó lệnh so sánh `ma[0] != ma[-1]` truy cập vào chỉ số ngoài phạm vi của chuỗi rỗng nên gây ra lỗi `IndexError`.
