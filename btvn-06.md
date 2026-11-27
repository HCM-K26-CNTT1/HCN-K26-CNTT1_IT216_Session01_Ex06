# BTVN6: THIẾT KẾ MÀN HÌNH KHO VOUCHER CỦA TÔI

## **Bước 1. Tính toán điều kiện sử dụng voucher cho giỏ hàng 85.000đ**

### **1.1. Thông tin giỏ hàng**

- Tổng tiền món: **85.000đ**.
- Thời gian đặt hàng: **12:10**.
- Số voucher tối đa được sử dụng: **01 voucher/đơn hàng**.
- Các voucher trong kho không được cộng dồn với nhau.

### **1.2. Tính toán từng voucher**

**Voucher V1: Giảm 15.000đ phí giao hàng**

- Điều kiện: Đơn có tiền món từ 100.000đ.
- Tiền món hiện tại: 85.000đ.
- Số tiền còn thiếu:

[ 100.000 - 85.000 = 15.000đ ]

Kết quả: Chưa đủ điều kiện sử dụng, khách cần mua thêm 15.000đ tiền món.

**Voucher V2: Giảm 10% tiền món (tối đa 20.000đ)**

- Điều kiện: Đơn có tiền món từ 60.000đ.
- Tiền món hiện tại: 85.000đ.
- Kiểm tra điều kiện:

[ 85.000 >= 60.000 ]

- Tính số tiền được giảm:

[ 85.000 * 10% = 8.500đ]

Kết quả: Đủ điều kiện sử dụng, được giảm **8.500đ** tiền món.

**Voucher V3: Giảm 30.000đ tiền món**

- Điều kiện: Đơn có tiền món từ 150.000đ.
- Tiền món hiện tại: 85.000đ.
- Số tiền còn thiếu:

[ 150.000 - 85.000 = 65.000đ ]

Kết quả: Chưa đủ điều kiện sử dụng, khách cần mua thêm 65.000đ tiền món.

**Voucher V4: Giảm 12.000đ tiền món**

- Điều kiện: Không yêu cầu giá trị đơn hàng tối thiểu.
- Tình trạng: Đã hết hạn từ hôm qua.

Kết quả: Không thể sử dụng vì voucher đã hết hạn.

**Voucher V5: Giảm 20.000đ phí giao hàng**

- Điều kiện: Không yêu cầu giá trị đơn hàng tối thiểu.
- Tình trạng: Đã hết lượt sử dụng hôm nay.

Kết quả: Không thể sử dụng vì voucher đã hết lượt.

### **1.3. Bảng tổng hợp kết quả**

| Voucher | Quyền lợi             | Kết quả                   |
| ------- | --------------------- | ------------------------- |
| V1      | Giảm 15.000đ phí giao | Còn thiếu 15.000đ         |
| V2      | Giảm 10% tiền món     | Đủ điều kiện, giảm 8.500đ |
| V3      | Giảm 30.000đ tiền món | Còn thiếu 65.000đ         |
| V4      | Giảm 12.000đ tiền món | Hết hạn                   |
| V5      | Giảm 20.000đ phí giao | Hết lượt                  |

### **1.4. Câu hỏi về quy tắc cộng dồn**

Nếu khách mua thêm để tổng tiền món đạt 100.000đ rồi chọn voucher V1:

- Ưu đãi tự động của ứng dụng: Giảm 15.000đ phí giao hàng.
- Voucher V1: Giảm 15.000đ phí giao hàng.
- Hai ưu đãi có cùng quyền lợi nên không được cộng dồn.

**Kết quả: Tổng phí giao hàng được giảm 15.000đ, không phải 30.000đ.**

### **1.5. Kết luận**

Với giỏ hàng hiện tại 85.000đ, khách hàng chỉ có thể sử dụng voucher V2 và được giảm 8.500đ tiền món.

- V1 và V3: Chưa đủ điều kiện.
- V4: Đã hết hạn.
- V5: Đã hết lượt sử dụng.

Vì vậy, trên màn hình Kho voucher cần phân loại rõ voucher dùng được ngay và voucher chưa dùng được, đồng thời hiển thị số tiền còn thiếu để khách hàng dễ nhận biết điều kiện sử dụng.

## **Bước 2. Dựng Wireframe màn hình Kho voucher trên FigJam**

**Yêu cầu thiết kế:**

- Phong cách Low-Fidelity (độ trung thực thấp).
- Màu sắc: Đen - trắng - xám.
- Ngôn ngữ: Tiếng Việt.
- Chia thành 2 nhóm: Dùng được ngay và Chưa dùng được.

### **2.1. Nhóm 1: Dùng được ngay**

**Voucher V2**

| Thành phần        | Nội dung hiển thị    |
| ----------------- | -------------------- |
| Mã voucher        | V2                   |
| Quyền lợi         | Giảm 10% tiền món    |
| Mức giảm tối đa   | 20.000đ              |
| Điều kiện         | Đơn từ 60.000đ       |
| Giỏ hàng hiện tại | 85.000đ              |
| Số tiền được giảm | 8.500đ               |
| Trạng thái        | Đủ điều kiện sử dụng |
| Nút chức năng     | Áp dụng              |

**Cách thiết kế thẻ V2:**

**V2 - Voucher giảm giá**

Dùng được ngay

# **Giảm 8.500đ**

Giảm 10% tiền món, tối đa 20.000đ

Điều kiện: Đơn từ 60.000đ

Giỏ hàng hiện tại: 85.000đ

Đủ điều kiện sử dụng voucher.

**ÁP DỤNG**

Vùng nút bấm tối thiểu 48 × 48 dp. Bấm một chạm, không cần nhập mã.

### **2.2. Nhóm 2: Chưa dùng được**

**Voucher V1**

| Thành phần        | Nội dung hiển thị          |
| ----------------- | -------------------------- |
| Mã voucher        | V1                         |
| Quyền lợi         | Giảm 15.000đ phí giao hàng |
| Điều kiện         | Đơn từ 100.000đ            |
| Giỏ hàng hiện tại | 85.000đ                    |
| Trạng thái        | Chưa đủ điều kiện          |
| Thông báo         | Còn thiếu 15.000đ tiền món |

**V1 - Voucher giảm phí giao hàng**

Chưa đủ điều kiện

**Giảm 15.000đ phí giao hàng**

Điều kiện: Đơn từ 100.000đ

Giỏ hàng hiện tại: 85.000đ

**Còn thiếu 15.000đ tiền món**

**Voucher V3**

| Thành phần        | Nội dung hiển thị          |
| ----------------- | -------------------------- |
| Mã voucher        | V3                         |
| Quyền lợi         | Giảm 30.000đ tiền món      |
| Điều kiện         | Đơn từ 150.000đ            |
| Giỏ hàng hiện tại | 85.000đ                    |
| Trạng thái        | Chưa đủ điều kiện          |
| Thông báo         | Còn thiếu 65.000đ tiền món |

**V3 - Voucher giảm tiền món**

Chưa đủ điều kiện

**Giảm 30.000đ tiền món**

Điều kiện: Đơn từ 150.000đ

Giỏ hàng hiện tại: 85.000đ

**Còn thiếu 65.000đ tiền món**

**Voucher V4**

V4 - Giảm 12.000đ tiền món

Hết hạn

Voucher đã hết hạn từ hôm qua.

**Voucher V5**

V5 - Giảm 20.000đ phí giao hàng

Hết lượt

Voucher đã hết lượt sử dụng hôm nay.

### **2.3. Bố cục tổng thể trên FigJam**

```
┌──────────────────────────────────┐
│       KHO VOUCHER CỦA TÔI         │
├──────────────────────────────────┤
│        GIỎ HÀNG HIỆN TẠI          │
│             85.000đ              │
│           Đặt lúc 12:10          │
├──────────────────────────────────┤
│          DÙNG ĐƯỢC NGAY           │
│                                  │
│  ┌────────────────────────────┐  │
│  │ V2                         │  │
│  │ Giảm 8.500đ                │  │
│  │ Đơn từ 60.000đ             │  │
│  │                            │  │
│  │       [ ÁP DỤNG ]          │  │
│  └────────────────────────────┘  │
├──────────────────────────────────┤
│         CHƯA DÙNG ĐƯỢC            │
│                                  │
│  ┌────────────────────────────┐  │
│  │ V1 - Giảm 15.000đ phí ship │  │
│  │ Còn thiếu 15.000đ          │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌────────────────────────────┐  │
│  │ V3 - Giảm 30.000đ tiền món │  │
│  │ Còn thiếu 65.000đ          │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌────────────────────────────┐  │
│  │ V4 - Giảm 12.000đ          │  │
│  │ [ HẾT HẠN ]                │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌────────────────────────────┐  │
│  │ V5 - Giảm 20.000đ          │  │
│  │ [ HẾT LƯỢT ]               │  │
│  └────────────────────────────┘  │
└──────────────────────────────────┘
```

## **Bước 3. Viết chữ cho thẻ V1 và V2**

Mỗi voucher có một dòng mô tả trạng thái, không vượt quá 60 ký tự (bao gồm dấu cách và dấu câu).

| Voucher | Nội dung mô tả trạng thái                      | Số ký tự |
| ------- | ---------------------------------------------- | -------- |
| V1      | Còn thiếu 15.000đ tiền món để sử dụng voucher. | 48       |
| V2      | Đủ điều kiện! Áp dụng ngay để giảm 8.500đ.     | 45       |
# HCN-K26-CNTT1_IT216_Session01_Ex06
