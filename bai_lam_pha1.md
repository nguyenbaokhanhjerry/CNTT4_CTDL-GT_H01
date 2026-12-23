# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên: Nguyễn Bảo Khanh**
- **Lớp: CNTT 4**
- **Link repository: [github.com/nguyenbaokhanhjerry/CNTT4_CTDL-GT_H01](https://github.com/nguyenbaokhanhjerry/CNTT4_CTDL-GT_H01)**
- **Hệ điều hành (Windows/macOS): Windows**
- **Phiên bản Python (gõ `python --version`): 3.14.5**

## 4.1. Phân tích độ phức tạp

| Hàm          | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                          |
| ------------ | -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| tim_don_giat | O(N)                             | vì mã cần tìm có thể ở cuối hoặc đầu                                                                     |
| loc_trung    | O(N^2)                           | vì duyệt qua toàn bộ danh sách n và mỗi phần tử trong danh sách phải so sánh các phần tử trogn danh sách |
| goi_het      | O(N)                             |                                                                                                          |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào \_lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("")
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân
