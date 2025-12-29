# BÁO CÁO KIỂM TRA DỮ LIỆU SẢN PHẨM

**Ngày tạo:** 2025-12-29  
**Người kiểm tra:** [Tên người kiểm tra]  
**Mục đích:** So sánh dữ liệu giữa OriginalProductData và NewProductData sau khi import vào store mới

---

## 📋 TỔNG QUAN

### File 1: OriginalProductData.xlsx
- **Kích thước file:** 83,410 bytes (81.5 KB)
- **Tổng số dòng:** [Cần điền]
- **Tổng số cột:** [Cần điền]
- **Số lượng products:** [Cần điền]
- **Số lượng variants:** [Cần điền]

### File 2: NewProductData.xlsx  
- **Kích thước file:** 64,454 bytes (62.9 KB)
- **Tổng số dòng:** [Cần điền]
- **Tổng số cột:** [Cần điền]
- **Số lượng products:** [Cần điền]
- **Số lượng variants:** [Cần điền]

### Nhận xét ban đầu
- ⚠️ File NewProductData nhỏ hơn OriginalProductData khoảng **19 KB** (giảm ~23%)
- Điều này có thể do:
  - [ ] Thiếu dữ liệu
  - [ ] Nén dữ liệu tốt hơn
  - [ ] Bỏ các cột không cần thiết
  - [ ] Giảm số lượng products/variants

---

## 1️⃣ KIỂM TRA CẤU TRÚC CỘT

### Danh sách các cột trong OriginalProductData:
```
[Ghi danh sách các cột tại đây]
1. Handle
2. Title
3. Body (HTML)
4. Vendor
5. Product Category
6. Type
7. Tags
8. Published
9. Option1 Name
10. Option1 Value
...
```

### Danh sách các cột trong NewProductData:
```
[Ghi danh sách các cột tại đây]
1. Handle
2. Title
3. Body (HTML)
...
```

### So sánh cột:

#### ✅ Các cột có trong cả 2 file:
- [Liệt kê các cột giống nhau]

#### ❌ Các cột BỊ THIẾU trong NewProductData:
- [ ] [Tên cột 1]
- [ ] [Tên cột 2]
- [ ] [Tên cột 3]
- **Tổng:** [Số lượng] cột

#### ➕ Các cột MỚI trong NewProductData (không có trong Original):
- [ ] [Tên cột 1]
- [ ] [Tên cột 2]
- **Tổng:** [Số lượng] cột

---

## 2️⃣ KIỂM TRA SẢN PHẨM (PRODUCTS)

### Phương pháp đếm:
Sử dụng cột **Handle** để xác định số lượng products duy nhất (mỗi product có một handle duy nhất, các variants của cùng product sẽ có cùng handle)

### Kết quả:
| Tiêu chí | OriginalProductData | NewProductData | Chênh lệch | Trạng thái |
|----------|---------------------|----------------|------------|-----------|
| Tổng số products | [Số] | [Số] | [+/-] | ✅/❌ |
| Products có variants | [Số] | [Số] | [+/-] | ✅/❌ |
| Products đơn giản | [Số] | [Số] | [+/-] | ✅/❌ |

### Danh sách products BỊ THIẾU (nếu có):
```
1. [Handle/Title của product 1]
2. [Handle/Title của product 2]
3. [Handle/Title của product 3]
...
```
**Tổng:** [Số lượng] products bị thiếu

### Danh sách products MỚI (nếu có):
```
1. [Handle/Title của product 1]
2. [Handle/Title của product 2]
...
```
**Tổng:** [Số lượng] products mới

---

## 3️⃣ KIỂM TRA BIẾN THỂ (VARIANTS)

### Kết quả:
| Tiêu chí | OriginalProductData | NewProductData | Chênh lệch | Trạng thái |
|----------|---------------------|----------------|------------|-----------|
| Tổng số variants | [Số dòng dữ liệu] | [Số dòng dữ liệu] | [+/-] | ✅/❌ |
| Variants có SKU | [Số] | [Số] | [+/-] | ✅/❌ |
| Variants có giá | [Số] | [Số] | [+/-] | ✅/❌ |
| Variants có hình ảnh | [Số] | [Số] | [+/-] | ✅/❌ |

### Phân tích chi tiết:

#### Products có số lượng variants KHÔNG KHỚP:
| Product Handle | Original Variants | New Variants | Chênh lệch |
|----------------|-------------------|--------------|------------|
| [handle-1] | [số] | [số] | [+/-] |
| [handle-2] | [số] | [số] | [+/-] |

---

## 4️⃣ KIỂM TRA THÔNG TIN CHI TIẾT

### A. Thông tin cơ bản (Required fields)

| Trường thông tin | OriginalProductData | NewProductData | Trạng thái |
|------------------|---------------------|----------------|-----------|
| **Handle** (bắt buộc) | ✅ Đầy đủ | ✅/❌ | ✅/❌ |
| **Title** (bắt buộc) | ✅ Đầy đủ | ✅/❌ | ✅/❌ |
| **Vendor** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Type** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Tags** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |

### B. Thông tin variants

| Trường thông tin | OriginalProductData | NewProductData | Trạng thái |
|------------------|---------------------|----------------|-----------|
| **SKU** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Barcode** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Price** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Compare at Price** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Inventory** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Weight** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |

### C. Hình ảnh

| Trường thông tin | OriginalProductData | NewProductData | Trạng thái |
|------------------|---------------------|----------------|-----------|
| **Image Src** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Image Position** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Image Alt Text** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Variant Image** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |

### D. SEO

| Trường thông tin | OriginalProductData | NewProductData | Trạng thái |
|------------------|---------------------|----------------|-----------|
| **SEO Title** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **SEO Description** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |

### E. Options (Tùy chọn)

| Trường thông tin | OriginalProductData | NewProductData | Trạng thái |
|------------------|---------------------|----------------|-----------|
| **Option1 Name** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Option1 Value** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Option2 Name** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Option2 Value** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Option3 Name** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |
| **Option3 Value** | [số dòng có dữ liệu] | [số dòng có dữ liệu] | ✅/❌ |

---

## 5️⃣ KIỂM TRA DỮ LIỆU TRỐNG

### Tỷ lệ dữ liệu trống theo cột quan trọng:

#### OriginalProductData:
| Cột | Số ô trống | Tỷ lệ (%) | Ghi chú |
|-----|-----------|-----------|---------|
| Handle | [số] | [%] | Không được trống |
| Title | [số] | [%] | Không được trống |
| Price | [số] | [%] | Nên có giá |
| SKU | [số] | [%] | Tùy chọn |
| Image Src | [số] | [%] | Nên có ảnh |
| ... | ... | ... | ... |

#### NewProductData:
| Cột | Số ô trống | Tỷ lệ (%) | So với Original | Ghi chú |
|-----|-----------|-----------|----------------|---------|
| Handle | [số] | [%] | [+/- %] | Không được trống |
| Title | [số] | [%] | [+/- %] | Không được trống |
| Price | [số] | [%] | [+/- %] | Nên có giá |
| SKU | [số] | [%] | [+/- %] | Tùy chọn |
| Image Src | [số] | [%] | [+/- %] | Nên có ảnh |
| ... | ... | ... | ... | ... |

---

## 6️⃣ MẪU DỮ LIỆU SO SÁNH

### Product đầu tiên (OriginalProductData):
```
Handle: [handle-value]
Title: [product-title]
Vendor: [vendor-name]
Type: [product-type]
Tags: [tags]
Price: [price]
SKU: [sku]
Variants: [số lượng]
Images: [số lượng]
```

### Product đầu tiên (NewProductData):
```
Handle: [handle-value]
Title: [product-title]
Vendor: [vendor-name]
Type: [product-type]
Tags: [tags]
Price: [price]
SKU: [sku]
Variants: [số lượng]
Images: [số lượng]
```

### So sánh:
- [ ] ✅ Dữ liệu khớp hoàn toàn
- [ ] ⚠️ Có sự khác biệt (ghi rõ bên dưới)

**Các điểm khác biệt:**
1. [Mô tả sự khác biệt 1]
2. [Mô tả sự khác biệt 2]

---

## 7️⃣ VẤN ĐỀ PHÁT HIỆN

### 🔴 VẤN ĐỀ NGHIÊM TRỌNG (Critical Issues)
Các vấn đề này CẦN được giải quyết ngay:

1. **[Tên vấn đề 1]**
   - Mô tả: [Chi tiết vấn đề]
   - Ảnh hưởng: [Mức độ ảnh hưởng]
   - Giải pháp đề xuất: [Cách khắc phục]

2. **[Tên vấn đề 2]**
   - Mô tả: [Chi tiết vấn đề]
   - Ảnh hưởng: [Mức độ ảnh hưởng]
   - Giải pháp đề xuất: [Cách khắc phục]

### 🟡 VẤN ĐỀ CẦN KIỂM TRA (Warnings)
Các vấn đề này NÊN được xem xét:

1. **[Tên vấn đề 1]**
   - Mô tả: [Chi tiết vấn đề]
   - Khuyến nghị: [Gợi ý xử lý]

2. **[Tên vấn đề 2]**
   - Mô tả: [Chi tiết vấn đề]
   - Khuyến nghị: [Gợi ý xử lý]

### 🟢 THÔNG TIN (Informational)
Các điểm cần lưu ý:

1. [Thông tin 1]
2. [Thông tin 2]

---

## 8️⃣ KHUYẾN NGHỊ

### Hành động cần thực hiện NGAY:
1. **[Hành động 1]**
   - Mức độ ưu tiên: 🔴 Cao / 🟡 Trung bình / 🟢 Thấp
   - Mô tả: [Chi tiết]
   - Deadline: [Thời gian]

2. **[Hành động 2]**
   - Mức độ ưu tiên: 🔴 Cao / 🟡 Trung bình / 🟢 Thấp
   - Mô tả: [Chi tiết]
   - Deadline: [Thời gian]

### Hành động NÊN thực hiện:
1. [Hành động 1]
2. [Hành động 2]

### Hành động XEM XÉT trong tương lai:
1. [Hành động 1]
2. [Hành động 2]

---

## 9️⃣ KẾT LUẬN

### Tóm tắt:
[Viết tóm tắt ngắn gọn về tình trạng dữ liệu sau khi import]

### Đánh giá tổng thể:
- [ ] ✅ **HOÀN HẢO** - Dữ liệu đã được import đầy đủ và chính xác
- [ ] 🟢 **TỐT** - Dữ liệu tốt, có một số vấn đề nhỏ không ảnh hưởng
- [ ] 🟡 **CHẤP NHẬN ĐƯỢC** - Có một số vấn đề cần khắc phục nhưng có thể sử dụng
- [ ] 🟠 **CẦN CẢI THIỆN** - Có nhiều vấn đề cần được giải quyết
- [ ] 🔴 **KHÔNG ĐẠT** - Cần import lại hoặc sửa chữa nghiêm trọng

### Phần trăm hoàn thành:
- **Products:** [%] products đã được import đầy đủ
- **Variants:** [%] variants đã được import đầy đủ
- **Thông tin:** [%] các trường thông tin đã được điền đầy đủ

### Kết luận cuối cùng:
[Viết kết luận chi tiết về tình trạng dữ liệu và các bước tiếp theo]

---

## 📎 PHỤ LỤC

### A. Công thức kiểm tra sử dụng

#### Đếm products duy nhất:
```excel
=COUNTA(UNIQUE(A:A)) - 1  // Trừ 1 để loại header
```

#### Đếm variants:
```excel
=COUNTA(A:A) - 1  // Trừ 1 để loại header
```

#### Tính tỷ lệ trống:
```excel
=COUNTBLANK(range) / COUNTA(range) * 100
```

### B. Checklist kiểm tra nhanh

- [ ] Số lượng products khớp
- [ ] Số lượng variants khớp
- [ ] Tất cả products có Title
- [ ] Tất cả products có Handle
- [ ] Tất cả variants có Price
- [ ] Hình ảnh products đầy đủ
- [ ] Thông tin SEO đầy đủ
- [ ] Tags được giữ nguyên
- [ ] Vendor được giữ nguyên
- [ ] Product Type được giữ nguyên
- [ ] Options (Size, Color, etc.) đầy đủ
- [ ] SKU đầy đủ (nếu có trong original)
- [ ] Inventory tracking đúng
- [ ] Giá gốc và giá sale đúng

### C. Liên hệ

**Người thực hiện:** [Tên]  
**Email:** [Email]  
**Ngày hoàn thành:** [Ngày]

---

*Báo cáo này được tạo để đảm bảo chất lượng dữ liệu sau khi import từ OriginalProductData sang store mới (NewProductData).*
