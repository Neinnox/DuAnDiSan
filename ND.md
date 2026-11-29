# KẾ HOẠCH DỰ ÁN WEB: BẢN ĐỒ DI SẢN 3 MIỀN VIỆT NAM

## 1. Tổng quan dự án
- **Môn học:** Tin học 12 (chia 2 giai đoạn chấm điểm: KTTX2 và KTTX3).
- **Chủ đề:** Giới thiệu văn hóa và di sản tiêu biểu 3 miền Bắc – Trung – Nam thông qua bản đồ Việt Nam 34 tỉnh/thành sau sáp nhập (theo [tinh.md](tinh.md)).
- **Công nghệ:** **100% HTML và CSS thuần** (không sử dụng JavaScript) — đảm bảo đúng trọng tâm kiến thức trên lớp và dễ dàng giải thích cơ chế hoạt động với giáo viên.
- **Phong cách & Bảng màu (Cổ điển – Văn hóa):**
  - Màu nền chính: Kem ngà (`#FAF6F0`)
  - Màu chữ chính: Nâu đen (`#2C1E16`)
  - Màu nhấn (Header, tiêu đề, 6 tỉnh khi hover): Đỏ son (`#9E2A2B`) kết hợp vàng đồng (`#C99700`)
  - Màu bản đồ phân tách trạng thái:
    - 6 tỉnh trọng điểm (có nội dung): Vàng đất nhạt (`#DFBE99`)
    - 28 tỉnh nền (chưa cập nhật): Be kem nhạt (`#EAE0D5`), khi hover chỉ trầm nhẹ (`#D8CCBE`) để không nhầm với 6 tỉnh chính.

---

## 2. Kiến trúc trang web (Mô hình 3 tầng)
Tổng quy mô gồm **19 file HTML** (`index.html` + 6 trang tỉnh + 12 trang di sản), **2 file CSS** (`layout.css`, `effects.css`) và **1 file khung mẫu** (`mau-disan.html` dùng để nhân bản nội dung):

1. **Tầng 1 — Trang chủ (`index.html` — 1 trang):**
   - **Thanh lọc 3 miền:** 4 nút radio (`Tất cả | Miền Bắc | Miền Trung | Miền Nam`) đặt ở đầu `.khung-chinh` để lọc vùng trên bản đồ và mục chọn nhanh bên dưới.
   - **Cột trái:** Bản đồ Việt Nam dạng SVG chuẩn 34 tỉnh/thành sau sáp nhập (đầy đủ hai quần đảo Hoàng Sa và Trường Sa, có nhãn tên nhận diện 6 tỉnh trọng điểm).
   - **Cột phải:** Khung xem trước cố định chiều cao (tránh giật giao diện):
     - Mặc định tự chạy slideshow các ảnh di sản quy định sẵn.
     - Lia chuột vào **1 trong 6 tỉnh trọng điểm** -> chuyển sang ảnh và mô tả ngắn của tỉnh đó.
     - Lia chuột vào **28 tỉnh nền còn lại** -> hiện khung thông báo chung (*"Hiện chưa cập nhật nội dung của tỉnh/thành này. Vui lòng chọn 1 trong 6 tỉnh được đánh dấu trên bản đồ để khám phá di sản."*).
   - **Phần dưới:** Mục chọn nhanh 6 tỉnh chia làm 3 cột (Miền Bắc – Miền Trung – Miền Nam) để dự phòng nếu người xem không bấm trên bản đồ.
   - **Footer chuẩn hóa:** Dùng chung cho toàn bộ 19 trang (thông tin nhóm, phân công, nguồn bản đồ Nghị quyết 202/2025/QH15 và nguồn tư liệu UNESCO / Cục Di sản Văn hóa).

2. **Tầng 2 — Trang trung gian tỉnh (6 trang — 2 Bắc, 2 Trung, 2 Nam):**
   - Dùng chung 1 khung mẫu.
   - Gồm: Thanh đường dẫn (`Trang chủ > Tên Tỉnh`), giới thiệu ngắn về văn hóa/địa giới tỉnh (nhắc rõ địa giới mới sau sáp nhập với Đà Nẵng, TP.HCM, Đồng Tháp), **2 thẻ (Card) lớn** có gắn nhãn phân loại di sản (`Di sản Thế giới UNESCO`, `Di sản Phi vật thể`, `Di tích Quốc gia đặc biệt`,...) để bấm chọn 1 trong 2 di sản, và `<footer>` chuẩn hóa.

3. **Tầng 3 — Trang chi tiết di sản (12 trang — mỗi tỉnh 2 di sản):**
   - Nhân bản từ file mẫu `mau-disan.html`.
   - Gồm đầy đủ các thẻ HTML cơ bản: Nhãn phân loại di sản + tiêu đề, banner ảnh, đoạn văn giới thiệu (`<p>`), danh sách nét đặc sắc (`<ul>`), bảng thông tin nhanh (`<table>`), thư viện ảnh minh họa (`<figure>`, `<figcaption>`), cụm nút điều hướng cuối trang (**Quay lại trang tỉnh** + **Xem di sản còn lại của tỉnh**), và `<footer>` chuẩn hóa.

### Danh sách chốt 6 tỉnh – 12 di sản & Tên file
| Miền      | Tỉnh/Thành (34 tỉnh mới)                      | File trang tỉnh  | Di sản 1 (`-disan1.html`)                        | Di sản 2 (`-disan2.html`)                       |
| :-------- | :-------------------------------------------- | :--------------- | :----------------------------------------------- | :---------------------------------------------- |
| **Bắc**   | **TP. Hà Nội**                                | `hanoi.html`     | Hoàng thành Thăng Long *(Vật thể UNESCO)*        | Văn Miếu – Quốc Tử Giám *(Quốc gia đặc biệt)*   |
| **Bắc**   | **Quảng Ninh**                                | `quangninh.html` | Vịnh Hạ Long *(Thiên nhiên UNESCO)*              | Quần thể di tích Yên Tử *(Quốc gia đặc biệt)*   |
| **Trung** | **TP. Huế**                                   | `hue.html`       | Quần thể di tích Cố đô Huế *(Vật thể UNESCO)*    | Nhã nhạc cung đình Huế *(Phi vật thể UNESCO)*   |
| **Trung** | **TP. Đà Nẵng** *(gồm Quảng Nam cũ)*          | `danang.html`    | Phố cổ Hội An *(Vật thể UNESCO)*                 | Thánh địa Mỹ Sơn *(Vật thể UNESCO)*             |
| **Nam**   | **TP. Hồ Chí Minh** *(gồm Bình Dương, BR-VT)* | `tphcm.html`     | Địa đạo Củ Chi *(Lịch sử)*                       | Di tích Nhà tù Côn Đảo *(Quốc gia đặc biệt)*    |
| **Nam**   | **Đồng Tháp** *(gồm Tiền Giang cũ)*           | `dongthap.html`  | Vườn quốc gia Tràm Chim *(Thiên nhiên / Ramsar)* | Nghệ thuật Đờn ca tài tử *(Phi vật thể UNESCO)* |

### Cấu trúc thư mục
Đặt tất cả file `.html` và `.css` nằm phẳng cùng 1 thư mục gốc để tránh lỗi đường dẫn tương đối (`../`). Chỉ chia thư mục con trong `images/`:

```text
DuAnDiSan/
├── index.html               # Trang chủ chứa bản đồ SVG + bộ lọc 3 miền
├── layout.css               # File CSS bố cục (chấm KTTX2)
├── effects.css              # File CSS hiệu ứng nâng cấp (chấm KTTX3)
├── mau-disan.html           # File mẫu gửi cho thành viên nhóm điền nội dung
│
├── hanoi.html               # Trang tỉnh Hà Nội (tương tự cho 6 tỉnh)
├── hanoi-disan1.html        # Trang chi tiết di sản 1 của Hà Nội
├── hanoi-disan2.html        # Trang chi tiết di sản 2 của Hà Nội
│   ... (tổng 6 trang tỉnh + 12 trang di sản)
│
└── images/
    ├── slideshow/           # Ảnh chạy mặc định ở trang chủ
    ├── hanoi/               # Ảnh của tỉnh và 2 di sản thuộc tỉnh
    └── ...                  # (quangninh/, hue/, danang/, tphcm/, dongthap/)
```

---

## 3. Lộ trình 2 đợt kiểm tra (Tách 2 file CSS)

Trong thẻ `<head>` của các file HTML, luôn đặt `effects.css` nằm **dưới** `layout.css` để các quy tắc hiệu ứng ghi đè mượt mà lên trạng thái mặc định:

```html
<link rel="stylesheet" href="layout.css">
<!-- Đợt KTTX3 chỉ cần mở dòng dưới này ra -->
<!-- <link rel="stylesheet" href="effects.css"> -->
```

| Đợt chấm | File CSS sử dụng | Mục tiêu & Nội dung hoàn thiện |
| :--- | :--- | :--- |
| **KTTX2 (Bản nền)** | `layout.css` | Dựng hoàn chỉnh khung HTML, chia cột Flexbox/Grid, phối màu phân biệt 6 tỉnh chính vs 28 tỉnh nền, chỉnh font, khóa tỉ lệ khung ảnh (`aspect-ratio: 16/9; object-fit: cover`), gắn đầy đủ link bấm qua lại giữa 19 trang và `<footer>` chung. **Ẩn sẵn** các `.the-anh` phụ, khung thông báo chưa cập nhật và các ảnh slideshow từ thứ 2 trở đi (chỉ hiện ảnh 1 mặc định) để giao diện gọn gàng. Thanh lọc radio có thể ẩn ở KTTX2 hoặc hiển thị dạng nút tĩnh. |
| **KTTX3 (Nâng cấp)** | `layout.css` + `effects.css` | Kích hoạt toàn bộ hiệu ứng tương tác: phóng nhẹ & đổi màu tỉnh khi lia chuột (`scale(1.08–1.1)`), chuyển ảnh xem trước và khung thông báo chung mượt mà bằng `opacity` + `transition` kết hợp `:has()`, chạy slideshow mặc định bằng `@keyframes`, kích hoạt bộ lọc 3 miền bằng `<input type="radio">` + `:checked`, thêm `transition` và đổ bóng cho các thẻ Card. |

---

## 4. Giải pháp kỹ thuật thuần HTML/CSS

### 4.1. Bản đồ SVG & Xử lý tỉnh sau sáp nhập
- **Nguồn tải SVG miễn phí:** amCharts (bản Low), SimpleMaps (bản Blank SVG), hoặc Wikimedia Commons.
- **Kiểm tra chủ quyền:** Đảm bảo hiển thị đầy đủ quần đảo Hoàng Sa và Trường Sa (nếu file tải về bị thiếu thì bổ sung trực tiếp bằng thẻ `<circle>` và `<text>` trong SVG).
- **Xử lý sáp nhập & thứ tự vẽ DOM (tránh bị che khi phóng to):**
  - Vì SVG vẽ theo thứ tự xuất hiện trong HTML (không dùng được `z-index` cho `<path>`/`<g>` con), **bắt buộc đưa toàn bộ 6 tỉnh có di sản xuống cuối cùng bên trong thẻ `<svg>`** để khi phóng to không bị các tỉnh nền kế bên đè mất viền.
  - *Với 3 cụm sáp nhập trọng điểm (Đà Nẵng, TP.HCM, Đồng Tháp):* Ưu tiên dùng **Union** trong Figma/Inkscape để hàn thành 1 `<path>` duy nhất, xóa sạch ranh giới cũ ở giữa (hoặc gom trong `<g class="tinh">` và đồng bộ `stroke` trùng màu `fill` khi hover).
  - *Với 28 tỉnh chưa cập nhật:* Không bọc thẻ `<a>`, gắn class `.tinh-cho` kèm class vùng miền (`mien-bac`, `mien-trung`, `mien-nam`). Nên gom đủ 20 cụm sáp nhập còn lại theo [tinh.md](tinh.md) vào `<g class="tinh-cho mien-...">` để khi lia chuột vào tỉnh nào cũng sáng liền đúng địa giới 34 tỉnh mới.
- **Cách nhúng vào HTML:** Dán trực tiếp code `<svg>...</svg>` vào bên trong `index.html` (không dùng `<img>` hay `<object>`) để CSS bắt được `:hover`, `:focus-within` và liên kết với cột xem trước bên phải.

### 4.2. Phóng to tỉnh & phân biệt 2 trạng thái hover
Đặt mức phóng to vừa phải (`1.08` – `1.1`) để **TP. Huế** và **TP. Đà Nẵng mới** (nằm sát nhau) không lấn che quá mạnh lên nhau khi hover:

```css
/* 6 tỉnh có nội dung */
.tinh {
  fill: #DFBE99;
  transform-box: fill-box;
  transform-origin: center;
  transition: transform 0.25s ease, fill 0.25s ease;
  cursor: pointer;
}
.tinh:hover,
.tinh:focus-within {
  fill: #9E2A2B;
  transform: scale(1.1);
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.35));
}

/* 28 tỉnh chưa cập nhật */
.tinh-cho {
  fill: #EAE0D5;
  transition: fill 0.2s ease;
  cursor: default;
}
.tinh-cho:hover {
  fill: #D8CCBE;
}
```

### 4.3. Lia chuột bản đồ bên trái -> Đổi cột bên phải mượt mà (`:has()` + `opacity`)
- **Trong `layout.css` (KTTX2):** Ẩn sẵn các thẻ xem trước phụ (`.the-anh:not(.mac-dinh)`, `#thong-bao-chua-co { display: none; }`).
- **Trong `effects.css` (KTTX3):** Xếp chồng các thẻ `.the-anh` và `#thong-bao-chua-co` trong cùng một khung chiều cao cố định (`.khung-xem-truoc { position: relative; }`), bật `display: block` nhưng ẩn bằng `opacity: 0; pointer-events: none; transition: opacity 0.3s ease;` để chuyển cảnh mượt, không giật:

```css
/* Khi lia vào tỉnh có nội dung hoặc tỉnh chưa cập nhật -> ẩn slideshow mặc định */
.khung-chinh:has(.tinh:hover, .tinh:focus-within, .tinh-cho:hover) .the-anh.mac-dinh {
  opacity: 0;
  pointer-events: none;
}

/* Lia vào tỉnh nào -> hiện đúng thẻ ảnh của tỉnh đó */
.khung-chinh:has(#tinh-hue:hover, #tinh-hue:focus-within) #anh-hue {
  opacity: 1;
  pointer-events: auto;
}

/* Lia vào bất kỳ tỉnh nào trong 28 tỉnh chưa cập nhật -> hiện 1 thông báo chung */
.khung-chinh:has(.tinh-cho:hover) #thong-bao-chua-co {
  opacity: 1;
  pointer-events: auto;
}
```

### 4.4. Bộ lọc 3 miền bằng `<input type="radio">` + `:checked`
- Đặt 4 thẻ `<input type="radio" name="mien">` (ẩn nút tròn bằng CSS, dùng `<label>` làm nút bấm) ngay đầu `.khung-chinh`.
- Dùng `:has(#loc-bac:checked)` để làm mờ (VD: `opacity: 0.28`) các tỉnh thuộc `.mien-trung`, `.mien-nam` trên SVG và các cột không thuộc miền Bắc ở phần chọn nhanh (tương tự cho Miền Trung và Miền Nam).

### 4.5. Slideshow ảnh mặc định khi chưa lia chuột (`@keyframes`)
- Ở `layout.css`: chỉ hiển thị ảnh đầu tiên trong `.khung-slide` để KTTX2 không bị dàn dọc toàn bộ ảnh.
- Ở `effects.css`: xếp chồng các ảnh trong `.khung-slide` bằng `position: absolute; inset: 0;`, dùng `@keyframes` thay đổi `opacity` từ `0 -> 1 -> 0` kết hợp `animation-delay` cách đều nhau (ví dụ: 3 ảnh, tổng vòng lặp `9s`, mỗi ảnh trễ `0s`, `3s`, `6s`).

---

## 5. Phân công & Quy ước làm việc nhóm

### Phân chia nhiệm vụ (Nhóm 9 — 5 thành viên)
- **Nhóm trưởng — Nguyễn Bảo Gia An:** Thiết kế khung bố cục chung, bản đồ SVG & tổng hợp hoàn thiện trang web.
- **4 Thành viên — Nguyễn Đặng Gia Huy, Lê Gia Thoại, Bùi Hưu Trọng, Lê Hoàng Nhựt Tiến:** Mỗi bạn biên tập HTML **3 di sản** từ `mau-disan.html`, tìm hình ảnh của 3 di sản đó & kiểm tra nội dung (tổng `4 × 3 = 12` di sản).

### Quy tắc bắt buộc khi thành viên điền nội dung
1. **Chỉ sửa văn bản & đường dẫn** ở những vị trí có ghi chú `<!-- ĐIỀN ... -->` (bao gồm nhãn phân loại di sản và link nút chuyển sang di sản còn lại của tỉnh), tuyệt đối không xóa thẻ đóng/mở HTML và không sửa phần `<footer>` chung.
2. **Không tự ý đổi tên `class` hoặc `id`** để tránh mất định dạng khi ghép với `layout.css`.
3. **Không tự chỉnh giao diện thủ công:** Không chèn `style="..."`, không dùng thẻ `<center>` hay spam thẻ `<br>` để căn chỉnh.
4. **Đặt tên file chuẩn:** Viết thường, không dấu tiếng Việt, không chứa khoảng trắng (dùng dấu gạch nối `-`).
