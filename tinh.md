# DANH SÁCH 34 TỈNH, THÀNH PHỐ VIỆT NAM SAU SÁP NHẬP (TỪ 2025)

Theo Nghị quyết 202/2025/QH15 về sắp xếp đơn vị hành chính cấp tỉnh, Việt Nam gồm **34 đơn vị hành chính cấp tỉnh** (6 thành phố trực thuộc Trung ương và 28 tỉnh), trong đó có **23 đơn vị mới** hình thành từ việc sáp nhập 52 tỉnh/thành cũ và **11 đơn vị giữ nguyên**.

Tài liệu này dùng để tra cứu khi gom các thẻ `<path>` của bản đồ SVG 63 tỉnh cũ thành từng khối tỉnh mới bằng thẻ nhóm `<g>`.

---

## 1. Danh sách 23 cụm tỉnh/thành sáp nhập (Cần gom thẻ `<g>` trong SVG)

### Miền Bắc (8 cụm)

| STT | Tên tỉnh/thành mới | Các tỉnh/thành cũ gộp lại |
| :-: | :--- | :--- |
| 1 | **Tuyên Quang** | Tuyên Quang + Hà Giang |
| 2 | **Lào Cai** | Lào Cai + Yên Bái |
| 3 | **Thái Nguyên** | Thái Nguyên + Bắc Kạn |
| 4 | **Phú Thọ** | Phú Thọ + Vĩnh Phúc + Hòa Bình |
| 5 | **Bắc Ninh** | Bắc Ninh + Bắc Giang |
| 6 | **Hưng Yên** | Hưng Yên + Thái Bình |
| 7 | **TP. Hải Phòng** | TP. Hải Phòng + Hải Dương |
| 8 | **Ninh Bình** | Ninh Bình + Hà Nam + Nam Định |

### Miền Trung & Tây Nguyên (7 cụm)

| STT | Tên tỉnh/thành mới | Các tỉnh/thành cũ gộp lại |
| :-: | :--- | :--- |
| 9 | **Quảng Trị** | Quảng Trị + Quảng Bình |
| 10 | **TP. Đà Nẵng** | TP. Đà Nẵng + Quảng Nam |
| 11 | **Quảng Ngãi** | Quảng Ngãi + Kon Tum |
| 12 | **Gia Lai** | Gia Lai + Bình Định |
| 13 | **Khánh Hòa** | Khánh Hòa + Ninh Thuận |
| 14 | **Đắk Lắk** | Đắk Lắk + Phú Yên |
| 15 | **Lâm Đồng** | Lâm Đồng + Đắk Nông + Bình Thuận |

### Miền Nam (8 cụm)

| STT | Tên tỉnh/thành mới | Các tỉnh/thành cũ gộp lại |
| :-: | :--- | :--- |
| 16 | **TP. Hồ Chí Minh** | TP. Hồ Chí Minh + Bình Dương + Bà Rịa - Vũng Tàu |
| 17 | **Đồng Nai** | Đồng Nai + Bình Phước |
| 18 | **Tây Ninh** | Tây Ninh + Long An |
| 19 | **TP. Cần Thơ** | TP. Cần Thơ + Sóc Trăng + Hậu Giang |
| 20 | **Vĩnh Long** | Vĩnh Long + Bến Tre + Trà Vinh |
| 21 | **Đồng Tháp** | Đồng Tháp + Tiền Giang |
| 22 | **Cà Mau** | Cà Mau + Bạc Liêu |
| 23 | **An Giang** | An Giang + Kiên Giang |

---

## 2. Danh sách 11 tỉnh/thành giữ nguyên (Giữ nguyên thẻ `<path>` gốc)

1. **TP. Hà Nội**
2. **TP. Huế**
3. **Lai Châu**
4. **Điện Biên**
5. **Sơn La**
6. **Lạng Sơn**
7. **Cao Bằng**
8. **Quảng Ninh**
9. **Thanh Hóa**
10. **Nghệ An**
11. **Hà Tĩnh**

---

## 3. Ghi chú nhanh khi áp dụng vào bản đồ SVG

* **Cách gom nhanh trong VS Code:** Bọc các thẻ `<path>` của các tỉnh cũ thuộc cùng 1 cụm vào chung thẻ `<g class="tinh">` và đặt `id` theo tên tỉnh mới.
  ```xml
  <!-- Ví dụ gom cụm Đồng Tháp mới -->
  <a href="dongthap.html">
    <g id="tinh-dongthap" class="tinh">
      <path id="VN-45" d="..." /> <!-- Đồng Tháp cũ -->
      <path id="VN-46" d="..." /> <!-- Tiền Giang cũ -->
    </g>
  </a>
  ```
* **Mẹo tối ưu cho dự án 6 tỉnh:** Nếu chọn 6 tỉnh tiêu biểu là **Hà Nội, Quảng Ninh, Huế, Đà Nẵng, TP. Hồ Chí Minh, Đồng Tháp**, bạn chỉ cần gom đúng **3 cụm** (Đà Nẵng, TP.HCM, Đồng Tháp), 3 tỉnh còn lại giữ nguyên thẻ gốc.