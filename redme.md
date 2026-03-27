# SRS — Hệ thống E-Commerce Kochi Lens

---

## Giới thiệu dự án

Công ty **Kochi Lens** xây dựng website bán thiết bị ngành ảnh. Hệ thống đảm bảo khách hàng đặt hàng trực tuyến và dữ liệu đơn hàng đồng bộ về Backend cho bộ phận Kho và Kế toán.

# Phần 1 — Mô hình hóa quy trình (Business Flow)

## 1.1 Các Actor

| Actor               | Loại      | Mô tả                                                |
|---------------------|-----------|------------------------------------------------------|
| **Admin**           | Primary   | Quản trị viên hệ thống — toàn quyền quản lý sản phẩm |
| **Customer**        | Primary   | Khách hàng (Guest / B2C / B2B) — xem và đặt hàng     |
| **Warehouse Staff** | Secondary | Nhân viên kho — theo dõi tồn kho, nhận cảnh báo      |
| **Payment Gateway** | External  | Cổng thanh toán VNPay / MoMo — xử lý giao dịch       |

---

## 1.2 Sơ đồ Use Case

```
╔══════════════════════════════════════════════════════════════════╗
║               Hệ thống PIM — Kochi Lens                          ║
║                                                                  ║
║  ┌─────────┐                                                     ║
║  │  Admin  │──────► (UC-01) Thêm / Sửa / Xóa sản phẩm            ║
║  └────┬────┘   │                                                 ║
║       │        ├───► (UC-02) Quản lý biến thể sản phẩm           ║
║       │        │           (màu, kích thước, tiêu cự)            ║
║       │        │                                                 ║
║       │        └───► (UC-03) Upload ảnh & mô tả sản phẩm         ║
║       │                                                          ║
║  ┌──────────┐                                                    ║
║  │ Customer │──────► (UC-04) Xem & lọc danh sách sản phẩm        ║
║  └────┬─────┘   │                                                ║
║       │         └───► (UC-05) Xem chi tiết & chọn biến thể       ║
║       │                                                          ║
║  ┌───────────┐                                                   ║
║  │ Warehouse │──────► (UC-06) Cập nhật số lượng tồn kho          ║
║  │   Staff   │   │                                               ║
║  └───────────┘   └───► (UC-07) Nhận cảnh báo tồn kho thấp        ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝

Chú thích màu:
  (UC-01..03) → Admin quản lý
  (UC-04..05) → Customer xem và tương tác
  (UC-06..07) → Warehouse Staff theo dõi
```

---

## 1.3 Đặc tả từng Use Case

### UC-01: Thêm / Sửa / Xóa sản phẩm

| Thuộc tính           | Nội dung                                                                         |
|----------------------|----------------------------------------------------------------------------------|
| **Actor chính**      | Admin                                                                            |
| **Mô tả**            | Admin tạo mới, chỉnh sửa thông tin hoặc ẩn/xóa sản phẩm                          |
| **Tiền điều kiện**   | Admin đã đăng nhập vào hệ thống quản trị                                         |
| **Luồng chính**      | Admin vào trang sản phẩm → Điền form → Validate → Lưu DB → Hiển thị trên website |
| **Luồng thay thế**   | SKU trùng → Hiển thị lỗi "SKU đã tồn tại", không lưu                             |
| **Hậu điều kiện**    | Sản phẩm được tạo với `status = draft`; Admin chủ động publish sang `active`     |

---

### UC-02: Quản lý biến thể sản phẩm

| Thuộc tính         | Nội dung                                                                                |
|--------------------|-----------------------------------------------------------------------------------------|
| **Actor chính**    | Admin                                                                                   |
| **Mô tả**          | Tạo và quản lý các phiên bản khác nhau của sản phẩm (màu, tiêu cự, khẩu độ)             |
| **Tiền điều kiện** | Sản phẩm cha đã được tạo trong hệ thống                                                 |
| **Luồng chính**    | Chọn sản phẩm → Thêm thuộc tính biến thể → Hệ thống tự sinh SKU biến thể → Lưu          |
| **Luồng thay thế** | Xóa biến thể khi `stock_qty > 0` → Hiển thị confirm cảnh báo                            |
| **Luồng ngoại lệ** | Biến thể đã có trong đơn hàng → Chỉ cho phép ẩn (`is_active = false`), không xóa vật lý |
| **Hậu điều kiện**  | Biến thể được lưu với SKU, giá, tồn kho độc lập                                         |

---

### UC-03: Upload ảnh & mô tả sản phẩm

| Thuộc tính          | Nội dung                                                                  |
|---------------------|-------------------------------------------------------------------------  |
| **Actor chính**     | Admin                                                                     |
| **Mô tả**           | Upload ảnh sản phẩm, viết mô tả và sắp xếp thứ tự hiển thị                |
| **Tiền điều kiện**  | Sản phẩm đã tồn tại trong hệ thống                                        |
| **Luồng chính**     | Chọn file → Preview → Sắp xếp thứ tự → Lưu                                |
| **Luồng thay thế**  | File > 5MB hoặc sai định dạng → Hiển thị lỗi, không upload                |
| **Hậu điều kiện**   | Ảnh được lưu trên storage, URL cập nhật vào trường `images` của sản phẩm  |

---

### UC-04: Xem & lọc danh sách sản phẩm

| Thuộc tính          | Nội dung                                                        |
|---------------------|-----------------------------------------------------------------|
| **Actor chính**     | Customer (Guest / B2C / B2B)                                    |
| **Mô tả**           | Khách hàng duyệt danh mục, lọc theo nhiều tiêu chí              |
| **Tiền điều kiện**  | Không yêu cầu đăng nhập                                         |
| **Luồng chính**     | Vào trang sản phẩm → Áp dụng filter → Kết quả cập nhật realtime |
| **Hậu điều kiện**   | Danh sách được lọc, URL cập nhật để share được                  |

---

### UC-05: Xem chi tiết & chọn biến thể

| Thuộc tính          | Nội dung                                                                |
|---------------------|-------------------------------------------------------------------------|
| **Actor chính**     | Customer                                                                |
| **Mô tả**           | Xem thông tin chi tiết sản phẩm, chọn biến thể và thêm vào giỏ          |
| **Tiền điều kiện**  | Sản phẩm tồn tại với `status = active`                                  |
| **Luồng chính**     | Vào trang chi tiết → Chọn biến thể → Kiểm tra tồn kho → Thêm vào giỏ    |
| **Luồng thay thế**  | Biến thể hết hàng → Hiển thị badge "Hết hàng", disable nút thêm vào giỏ |
| **Hậu điều kiện**   | Sản phẩm được thêm vào giỏ hàng với số lượng chọn                       |

---

### UC-06: Cập nhật số lượng tồn kho

| Thuộc tính         | Nội dung                                                                   |
|--------------------|----------------------------------------------------------------------------|
| **Actor chính**    | Warehouse Staff                                                            |
| **Mô tả**          | Nhập hàng về kho, điều chỉnh tồn kho sau kiểm kê                           |
| **Tiền điều kiện** | Nhân viên kho đã đăng nhập, sản phẩm/biến thể tồn tại                      |
| **Luồng chính**    | Tìm sản phẩm → Nhập số lượng nhập/xuất → Xác nhận → Tồn kho được cập nhật  |
| **Hậu điều kiện**  | `stock_qty` được cập nhật, lịch sử nhập/xuất được ghi nhận                 |

---

### UC-07: Nhận cảnh báo tồn kho thấp

| Thuộc tính         | Nội dung                                                                           |
|--------------------|------------------------------------------------------------------------------------|
| **Actor chính**    | Warehouse Staff                                                                    |
| **Mô tả**          | Hệ thống tự động gửi cảnh báo khi tồn kho xuống dưới ngưỡng                        |
| **Tiền điều kiện** | `min_stock_alert` đã được cấu hình cho sản phẩm/biến thể                           |
| **Luồng chính**    | `stock_qty <= min_stock_alert` → Hệ thống gửi email + notification trong dashboard |
| **Hậu điều kiện**  | Nhân viên kho được thông báo để đặt hàng bổ sung                                   |

---

## 1.4 Sơ đồ Activity — Luồng đặt hàng

> Mô tả toàn bộ luồng từ lúc Customer chọn sản phẩm đến khi thanh toán thành công.  
> Phân theo **3 swimlane**: Customer | Hệ thống (PIM/OMS) | Cổng thanh toán

```
┌──────────────────┬────────────────────────────┬────────────────────────┐
│    CUSTOMER      │    HỆ THỐNG (PIM / OMS)    │   CỔNG THANH TOÁN      │
├──────────────────┼────────────────────────────┼────────────────────────┤
│                  │                            │                        │
│    ●  [START]    │                            │                        │
│    │             │                            │                        │
│    ▼             │                            │                        │
│  Xem danh sách   │                            │                        │
│  sản phẩm        │                            │                        │
│    │             │                            │                        │
│    ▼             │                            │                        │
│  Chọn sản phẩm ──┼──►  Hiển thị chi tiết      │                        │
│                  │     Kiểm tra tồn kho       │                        │
│                  │     realtime               │                        │
│                  │          │                 │                        │
│                  │     ◆ Còn hàng?           │                        │
│                  │     Có │   Hết │           │                        │
│  "Hết hàng" ◄───┼─────────┘       │           │                        │
│  (badge, UX)     │                │           │                        │
│                  │     ◄──────────┘           │                        │
│                  │                            │                        │
│  Chọn biến thể ──┼──►  Validate SKU           │                        │
│  (màu, tiêu cự)  │     Kiểm tra tồn kho lần 2 │                        │
│                  │          │                 │                        │
│  ◄───────────────┼──────────┘                 │                        │
│                  │                            │                        │
│  Thêm vào giỏ    │                            │                        │
│  Chọn số lượng ──┼──►  Tính tổng đơn hàng     │                        │
│                  │     subtotal + VAT + ship  │                        │
│                  │          │                 │                        │
│  ◄───────────────┼──────────┘                 │                        │
│                  │                            │                        │
│  Tiến hành       │                            │                        │
│  thanh toán      │                            │                        │
│  Nhập địa chỉ ───┼──►  Tạo Draft Order        │                        │
│                  │     (ghi nhận tạm thời)    │                        │
│                  │          │                 │                        │
│                  │          └────────────────►│  Xử lý giao dịch       │
│                  │                            │  VNPay / MoMo          │
│                  │                            │          │             │
│                  │                            │     ◆ Thành công?     │
│                  │                            │     Có  │   Không │    │
│                  │  Xác nhận Sale Order ◄─────┼─────────┘         │    │
│                  │  Trừ tồn kho               │              Thông báo │
│                  │  Gửi sang OMS              │              thất bại  │
│                  │          │                 │                   │    │
│  Nhận email ◄────┼──────────┘                 │              Thử lại ──┘
│  xác nhận        │                            │                        │
│    │             │                            │                        │
│    ●  [END]      │                            │                        │
└──────────────────┴────────────────────────────┴────────────────────────┘
```

---

## 1.5 Ghi chú luồng nghiệp vụ

**Kiểm tra tồn kho 2 lần:**
Tồn kho được kiểm tra tại bước xem sản phẩm (hiển thị UI) và một lần nữa tại bước validate biến thể (server-side) nhằm tránh race condition khi nhiều khách hàng cùng mua một sản phẩm còn ít hàng.

**Draft Order trước khi thanh toán:**
Draft Order được tạo ngay khi customer nhấn "Tiến hành thanh toán" để giữ slot sản phẩm. Nếu thanh toán không hoàn thành trong **30 phút**, Draft Order tự động bị hủy và tồn kho được hoàn trả.

**Retry thanh toán:**
Customer được phép thử lại tối đa **3 lần** trong cùng một phiên. Sau 3 lần thất bại, Draft Order bị hủy và khách hàng phải bắt đầu lại quy trình.

**Xác nhận Sale Order:**
Sau khi thanh toán thành công, hệ thống đồng thời: (1) trừ `stock_qty` của biến thể, (2) chuyển trạng thái đơn sang `confirmed`, (3) đẩy thông tin sang OMS cho bộ phận kho xử lý.

---
# Phần 2 — Đặc tả chức năng (User Stories)

## Quy ước

**Cấu trúc User Story:**
```
"Là một [actor], tôi muốn [hành động] để [mục đích / lợi ích]."
```

**Mức độ ưu tiên:**

| Ký hiệu  | Mức  | Ý nghĩa                                       |
|--------- |----- |---------------------------------------------- |
| 🔴       | Cao  | Bắt buộc có trong MVP — không ship nếu thiếu  |
| 🟡       | Vừa  | Nên có trong sprint 1–2 sau MVP               |
| 🟢       | Thấp | Nice-to-have, có thể defer sang phase sau     |

**Trạng thái:**

| Ký hiệu | Ý nghĩa                   |
|---------|---------------------------|
| `[ ]`   | Chưa implement            |
| `[x]`   | Đã implement & test pass  |

---

## Nhóm Admin — Quản lý sản phẩm

---

### US-PIM-01 — Thêm sản phẩm mới

**Ưu tiên:** 🔴 Cao | **Actor:** Admin | **UC liên quan:** UC-01

> **"Là một Admin, tôi muốn thêm sản phẩm mới với đầy đủ thông tin (tên, SKU, barcode, mô tả, giá, thuế VAT) để danh mục hàng hóa của Kochi Lens luôn được cập nhật và chính xác."**

**Acceptance Criteria:**

- [ ] Form tạo sản phẩm có validate SKU — hiển thị lỗi ngay khi blur khỏi field nếu SKU đã tồn tại trong hệ thống
- [ ] SKU chỉ chấp nhận ký tự chữ hoa, số và dấu gạch ngang (regex: `^[A-Z0-9\-]+$`)
- [ ] Barcode có thể nhập tay hoặc scan qua camera (trên thiết bị hỗ trợ)
- [ ] Thuế VAT bắt buộc chọn từ dropdown: `0%` / `8%` / `10%`
- [ ] Giá bán (VNĐ) bắt buộc, phải là số nguyên dương
- [ ] Lưu thành công → toast notification `"Sản phẩm [tên] đã được tạo"` → sản phẩm xuất hiện trong danh sách với `status = draft`
- [ ] Admin phải chủ động nhấn "Publish" để chuyển sang `status = active`, sản phẩm mới hiển thị cho Customer
- [ ] Mọi thao tác tạo/sửa/xóa sản phẩm đều được ghi vào audit log (ai, khi nào, thay đổi gì)

**Định nghĩa hoàn thành (DoD):**
- Unit test validate SKU pass
- Integration test: tạo sản phẩm → kiểm tra xuất hiện trong DB với đúng status
- UI review với PO

---

### US-PIM-02 — Quản lý biến thể sản phẩm

**Ưu tiên:** 🔴 Cao | **Actor:** Admin | **UC liên quan:** UC-02

> **"Là một Admin, tôi muốn tạo các biến thể sản phẩm theo màu sắc và phiên bản ống kính để mỗi biến thể có SKU riêng, giá riêng và tồn kho riêng biệt, giúp quản lý hàng hóa chính xác hơn."**

**Acceptance Criteria:**

- [ ] Admin có thể thêm các thuộc tính biến thể: Màu sắc, Tiêu cự, Khẩu độ tối đa
- [ ] Hệ thống tự sinh SKU biến thể theo quy tắc: `[SKU_cha]-[Màu viết tắt 3 ký tự]-[Size]`  
  *Ví dụ:* Sản phẩm `KL-50MM` + màu đen + f/1.4 → `KL-50MM-BLK-F14`
- [ ] Admin có thể ghi đè giá (price override) cho từng biến thể; nếu để trống → dùng giá sản phẩm cha
- [ ] Mỗi biến thể quản lý `stock_qty` độc lập
- [ ] Xóa biến thể khi `stock_qty > 0` → hiển thị dialog: *"Biến thể này còn [X] sản phẩm trong kho. Bạn có chắc muốn xóa?"*
- [ ] Biến thể đã xuất hiện trong đơn hàng → không cho xóa vật lý, chỉ cho phép ẩn (`is_active = false`)
- [ ] Danh sách biến thể có thể sắp xếp thứ tự hiển thị bằng kéo thả

---

### US-PIM-03 — Upload ảnh sản phẩm

**Ưu tiên:** 🟡 Vừa | **Actor:** Admin | **UC liên quan:** UC-03

> **"Là một Admin, tôi muốn upload nhiều ảnh cho mỗi sản phẩm và chỉ định ảnh đại diện để khách hàng có thể xem hàng từ nhiều góc độ trước khi quyết định mua thiết bị ảnh."**

**Acceptance Criteria:**

- [ ] Hỗ trợ upload tối đa **10 ảnh/sản phẩm**, định dạng: `JPG`, `PNG`, `WEBP`
- [ ] Kích thước tối đa **5MB/ảnh** — nếu vượt quá, hiển thị lỗi cụ thể: *"File [tên] vượt quá 5MB"*
- [ ] Hệ thống tự resize ảnh về **1200×1200px** (crop center) — không làm mất tỷ lệ khung hình
- [ ] Kéo thả để sắp xếp thứ tự; ảnh đứng đầu tự động là **ảnh đại diện (thumbnail)**
- [ ] Hiển thị preview ngay khi chọn file, trước khi upload lên server
- [ ] Có thể gắn ảnh riêng cho từng biến thể sản phẩm
- [ ] Xóa ảnh: hiển thị confirm nếu đó là ảnh đại diện duy nhất

---

### US-PIM-04 — Cập nhật giá và khuyến mãi

**Ưu tiên:** 🟡 Vừa | **Actor:** Admin | **UC liên quan:** UC-01

> **"Là một Admin, tôi muốn cập nhật giá bán và thiết lập giá khuyến mãi có thời hạn để linh hoạt trong các chiến dịch marketing theo mùa của Kochi Lens."**

**Acceptance Criteria:**

- [ ] `promo_price` phải nhỏ hơn `sale_price` — validate client-side và server-side
- [ ] Cấu hình `promo_from` và `promo_to` qua datetime picker (timezone: UTC+7)
- [ ] Sau khi hết `promo_to`, cron job (chạy mỗi 5 phút) tự động ẩn giá khuyến mãi
- [ ] Trên website: hiển thị giá khuyến mãi nổi bật + giá gốc gạch chân + badge `"Giảm X%"`
- [ ] Phần trăm giảm giá được tính tự động: `round((sale_price - promo_price) / sale_price * 100)`
- [ ] Giá được đồng bộ sang OMS — đơn hàng luôn dùng giá hiệu lực tại thời điểm đặt (snapshot)

---

## Nhóm Customer — Trải nghiệm mua hàng

---

### US-PIM-05 — Tìm kiếm và lọc sản phẩm

**Ưu tiên:** 🔴 Cao | **Actor:** Customer (Guest / B2C / B2B) | **UC liên quan:** UC-04

> **"Là một khách hàng, tôi muốn lọc sản phẩm theo danh mục, thương hiệu và khoảng giá để nhanh chóng tìm được thiết bị ảnh phù hợp với nhu cầu và ngân sách của mình."**

**Acceptance Criteria:**

- [ ] Filter panel gồm các tiêu chí: Danh mục, Thương hiệu, Khoảng giá (range slider), Tình trạng (`Còn hàng` / `Tất cả`)
- [ ] Có thể kết hợp nhiều tiêu chí filter cùng lúc (AND logic)
- [ ] Kết quả cập nhật tức thì sau khi thay đổi filter (debounce **300ms**) — không reload trang
- [ ] Hiển thị số lượng kết quả: *"Tìm thấy 24 sản phẩm"*
- [ ] Có thể xóa từng filter riêng lẻ (tag có nút ×) hoặc nhấn *"Xóa tất cả bộ lọc"*
- [ ] URL được cập nhật theo filter để có thể chia sẻ: `/products?category=lens&brand=Sony&minPrice=5000000`
- [ ] Sắp xếp kết quả theo: Mới nhất, Giá tăng dần, Giá giảm dần, Bán chạy

---

### US-PIM-06 — Xem tồn kho theo biến thể

**Ưu tiên:** 🔴 Cao | **Actor:** Customer | **UC liên quan:** UC-05

> **"Là một khách hàng, tôi muốn xem trạng thái tồn kho theo từng biến thể ngay trên trang chi tiết sản phẩm để biết màu sắc hoặc phiên bản ống kính nào còn hàng trước khi thêm vào giỏ."**

**Acceptance Criteria:**

- [ ] Biến thể hết hàng (`stock_qty = 0`) hiển thị mờ (opacity 40%) + label `"Hết hàng"`, không thể chọn
- [ ] Tồn kho cập nhật **realtime** — ưu tiên WebSocket; fallback polling mỗi **30 giây** nếu WebSocket thất bại
- [ ] Khi Customer chọn biến thể, giá và ảnh đại diện thay đổi tương ứng (animation fade 200ms)
- [ ] Nút *"Thêm vào giỏ"* bị disable nếu biến thể hết hàng hoặc chưa chọn biến thể
- [ ] Hiển thị cảnh báo *"Chỉ còn X sản phẩm"* khi `stock_qty <= 5` và > 0
- [ ] Nếu sản phẩm hết hàng hoàn toàn (tất cả biến thể = 0): hiển thị button *"Thông báo khi có hàng"* (feature phase 2)

---

### US-PIM-07 — Nhận email xác nhận đơn hàng

**Ưu tiên:** 🔴 Cao | **Actor:** Customer (Guest / B2C / B2B) | **UC liên quan:** UC-01, UC-05

> **"Là một khách hàng, tôi muốn nhận được email xác nhận đơn hàng ngay sau khi thanh toán thành công để tôi an tâm về giao dịch và có thể tra cứu thông tin đơn hàng bất cứ lúc nào."**

**Acceptance Criteria:**

- [ ] Email gửi trong vòng **2 phút** sau khi `payment_status = 'paid'` (SLA — cần monitor)
- [ ] Nội dung email bao gồm:
  - Số đơn hàng (format: `KL-YYYYMMDD-XXXX`)
  - Danh sách sản phẩm: tên + biến thể + số lượng + đơn giá
  - Tổng tiền hàng, VAT, phí ship, **tổng thanh toán**
  - Địa chỉ giao hàng
  - Phương thức thanh toán
- [ ] Có link tra cứu trạng thái: `kochilens.vn/orders/{order_number}`
- [ ] Gửi cho cả **Guest checkout** (dùng email nhập tại bước thanh toán)
- [ ] Admin có thể gửi lại email xác nhận từ trang quản lý đơn hàng (manual resend)
- [ ] Template email responsive — hiển thị đúng trên mobile

---

## Nhóm Warehouse Staff — Quản lý kho

---

### US-PIM-08 — Cảnh báo tồn kho thấp

**Ưu tiên:** 🟡 Vừa | **Actor:** Warehouse Staff | **UC liên quan:** UC-07

> **"Là một nhân viên kho, tôi muốn nhận cảnh báo khi tồn kho của một sản phẩm hoặc biến thể xuống dưới ngưỡng tối thiểu để kịp thời liên hệ nhà cung cấp và đặt hàng bổ sung."**

**Acceptance Criteria:**

- [ ] Ngưỡng cảnh báo (`min_stock_alert`) có thể cấu hình riêng cho từng sản phẩm/biến thể
- [ ] Cảnh báo gửi qua **email** + **notification** trong dashboard (notification bell icon)
- [ ] Tần suất gửi: tối đa **1 lần/sản phẩm/ngày** — tránh spam khi tồn kho dao động quanh ngưỡng
- [ ] Trang báo cáo tồn kho thấp: hiển thị danh sách, hỗ trợ lọc theo danh mục, export CSV
- [ ] Lịch sử nhập/xuất kho lưu đầy đủ: timestamp, số lượng thay đổi, người thực hiện, lý do
- [ ] Khi nhập hàng về và `stock_qty > min_stock_alert`: tự động đánh dấu cảnh báo là đã giải quyết

---

## Tổng hợp User Stories

| ID        | User Story                  | Actor           | Ưu tiên | UC liên quan |
|-----------|-----------------------------|---------------  |---------|--------------|
| US-PIM-01 | Thêm sản phẩm mới           | Admin           | 🔴 Cao | UC-01         |
| US-PIM-02 | Quản lý biến thể sản phẩm   | Admin           | 🔴 Cao | UC-02         |
| US-PIM-03 | Upload ảnh sản phẩm         | Admin           | 🟡 Vừa | UC-03         |
| US-PIM-04 | Cập nhật giá và khuyến mãi  | Admin           | 🟡 Vừa | UC-01         |
| US-PIM-05 | Tìm kiếm và lọc sản phẩm    | Customer        | 🔴 Cao | UC-04         |
| US-PIM-06 | Xem tồn kho theo biến thể   | Customer        | 🔴 Cao | UC-05         |
| US-PIM-07 | Nhận email xác nhận đơn hàng| Customer        | 🔴 Cao | UC-01, UC-05  |
| US-PIM-08 | Cảnh báo tồn kho thấp       | Warehouse Staff | 🟡 Vừa | UC-07         |

**Tổng:** 8 User Stories — 5 ưu tiên Cao, 3 ưu tiên Vừa.

---
# Phần 3 — Đặc tả dữ liệu (Data Schema)

## 3.1 Tổng quan các Entity

| Entity           | Mô tả                          | Số trường |
|------------------|--------------------------------|-----------|
| `Partner`        | Khách hàng (Guest / B2C / B2B) | 12        |
| `Product`        | Thông tin sản phẩm chính       | 17        |
| `ProductVariant` | Biến thể của sản phẩm          | 11        |
| `Order`          | Đơn hàng                       | 20        |
| `OrderLine`      | Dòng chi tiết trong đơn hàng   | 12        |

**Quy ước:**

| Ký hiệu | Ý nghĩa                  |
|---------|--------------------------|
| `PK`    | Primary Key — khóa chính |
| `FK`    | Foreign Key — khóa ngoại |
| `UQ`    | Unique — giá trị duy nhất|
| ✅      | Bắt buộc (NOT NULL)      |
| —       | Tùy chọn (nullable)      |

---

## 3.2 Entity: Partner (Khách hàng)

Lưu thông tin tất cả các loại khách hàng: khách vãng lai (Guest), khách hàng cá nhân (B2C) và khách hàng doanh nghiệp (B2B).

| Trường              | Kiểu dữ liệu | Ràng buộc | Mô tả                                                |
|---------------------|--------------|-----------|------------------------------------------------------|
| `id`                | UUID         | ✅ PK    | Định danh duy nhất, tự sinh                           |
| `name`              | VARCHAR(255) | ✅       | Họ tên (B2C) hoặc tên công ty (B2B)                   |
| `partner_type`      | ENUM         | ✅       | `guest` / `b2c` / `b2b`                               |
| `email`             | VARCHAR(255) | ✅ UQ    | Email — duy nhất, dùng để xác nhận đơn hàng           |
| `phone`             | VARCHAR(20)  | —         | Số điện thoại                                         |
| `tax_code`          | VARCHAR(20)  | —         | Mã số thuế (MST) — bắt buộc nếu `partner_type = 'b2b'`|
| `company_name`      | VARCHAR(255) | —         | Tên công ty — chỉ áp dụng với B2B                     |
| `shipping_address`  | TEXT         | ✅       | Địa chỉ giao hàng mặc định (số nhà, tên đường)        |
| `province`          | VARCHAR(100) | —         | Tỉnh / Thành phố                                      |
| `district`          | VARCHAR(100) | —         | Quận / Huyện                                          |
| `ward`              | VARCHAR(100) | —         | Phường / Xã                                           |
| `is_active`         | BOOLEAN      | ✅       | Trạng thái tài khoản — default: `true`                |
| `created_at`        | TIMESTAMP    | ✅       | Ngày tạo tài khoản                                    |
| `updated_at`        | TIMESTAMP    | ✅       | Lần cập nhật cuối                                     |

**Ràng buộc nghiệp vụ:**

```
IF partner_type = 'b2b' THEN tax_code IS NOT NULL
IF partner_type = 'guest' THEN
  → Không tạo tài khoản (no password)
  → Chỉ lưu email + địa chỉ trong Order, không tạo bản ghi Partner
```

---

## 3.3 Entity: Product (Sản phẩm)

Lưu toàn bộ thông tin sản phẩm chính. Sản phẩm có thể có nhiều biến thể (ProductVariant).

| Trường        | Kiểu dữ liệu | Ràng buộc | Mô tả                                                             
|---------------|--------------|-----------|----------------------------------------------------------
| `id`          | UUID         | ✅ PK     | Định danh duy nhất 
| `name`        | VARCHAR(500) | ✅        | Tên sản phẩm 
| `sku`         | VARCHAR(50)  | ✅ UQ     | Mã hàng nội bộ — duy nhất, chỉ chứa `[A-Z0-9\-]` 
| `barcode`     | VARCHAR(50)  | — UQ       | Mã vạch EAN-13 / UPC-A 
| `description` | TEXT         | —          | Mô tả sản phẩm (HTML được phép) 
| `category_id` | UUID         | ✅ FK     | Danh mục sản phẩm → `Category.id` 
| `brand`       | VARCHAR(100) | —          | Thương hiệu 
| `sale_price`  | DECIMAL(15,2)| ✅         | Giá bán (VNĐ) — phải > 0 
| `promo_price` | DECIMAL(15,2)| —           | Giá khuyến mãi — phải < `sale_price` nếu có 
| `promo_from`  | TIMESTAMP    | —           | Bắt đầu khuyến mãi (UTC+7) 
| `promo_to`    | TIMESTAMP    | —           | Kết thúc khuyến mãi — phải > `promo_from` 
| `vat_rate`    | DECIMAL(5,2) | ✅         | Thuế VAT: `0` / `8` / `10` (%) 
| `has_variants`| BOOLEAN      | ✅         | Sản phẩm có biến thể hay không — default: `false` 
| `status`      | ENUM         | ✅         | `draft` / `active` / `archived` — default: `draft` 
| `images`      | JSONB        | —           | Danh sách ảnh: `[{"url": "...", "order": 1, "is_primary": true}]` 
| `created_by`  | UUID         | ✅ FK      | Admin tạo sản phẩm → `User.id` 
| `created_at`  | TIMESTAMP    | ✅         |  Thời điểm tạo 
| `updated_at`  | TIMESTAMP    | ✅         | Lần cập nhật cuối 
 
**Ràng buộc nghiệp vụ:**

```
promo_price < sale_price  (nếu promo_price IS NOT NULL)
promo_from < promo_to     (nếu thiết lập khuyến mãi)

Hiển thị cho Customer: status = 'active' ONLY
Trong OMS/lịch sử:     status IN ('active', 'archived')
Không được đặt hàng mới: status = 'archived'
```

**Giá hiệu lực (Effective Price):**

```
IF NOW() BETWEEN promo_from AND promo_to AND promo_price IS NOT NULL:
    effective_price = promo_price
ELSE:
    effective_price = sale_price
```

---

## 3.4 Entity: ProductVariant (Biến thể)

Mỗi sản phẩm có thể có nhiều biến thể. Biến thể quản lý tồn kho độc lập.

| Trường             | Kiểu dữ liệu | Ràng buộc | Mô tả 
|--------------------|--------------|-----------|------------------------------------------------------
| `id`               | UUID         | ✅ PK     | Định danh biến thể 
| `product_id`       | UUID         | ✅ FK     | Sản phẩm cha → `Product.id` 
| `variant_sku`      | VARCHAR(80)  | ✅ UQ     | SKU biến thể — duy nhất toàn hệ thống 
| `color`            | VARCHAR(50)  | —         | Màu sắc 
| `size`             | VARCHAR(50)  | —         | Kích thước / Tiêu cự ống kính (ví dụ: 50mm) 
| `aperture`         | VARCHAR(20)  | —         | Khẩu độ tối đa (ví dụ: f/1.4) 
| `price_override`   | DECIMAL(15,2)| —         | Giá riêng — nếu NULL thì dùng `Product.sale_price` 
| `stock_qty`        | INTEGER      | ✅        | Số lượng tồn kho hiện tại — phải >= 0 
| `min_stock_alert`  | INTEGER      | —         | Ngưỡng cảnh báo tồn kho thấp 
| `barcode`          | VARCHAR(50)  | — UQ      | Barcode riêng của biến thể 
| `image_url`        | VARCHAR(500) | —         | Ảnh đại diện riêng của biến thể 
| `is_active`        | BOOLEAN      | ✅        | Biến thể còn kinh doanh — default: `true` 
| `created_at`       | TIMESTAMP    | ✅        | Thời điểm tạo 

**Quy tắc sinh SKU biến thể:**

```
variant_sku = [SKU_cha] + "-" + [3 ký tự màu viết hoa] + "-" + [kích thước]

Ví dụ:
  Product.sku = "KL-50MM"
  color = "Black" → "BLK"
  size = "50mm"
  → variant_sku = "KL-50MM-BLK-50MM"
```

**Ràng buộc nghiệp vụ:**

```
stock_qty >= 0  (không được âm)
Xóa vật lý: chỉ khi variant.id KHÔNG có trong OrderLine
Xóa khi có trong OrderLine: chỉ set is_active = false
```

---

## 3.5 Entity: Order (Đơn hàng)

Lưu toàn bộ thông tin đơn hàng. Địa chỉ giao hàng và thông tin khách hàng được snapshot tại thời điểm đặt.

| Trường             | Kiểu dữ liệu | Ràng buộc | Mô tả 
|------------------- |------------- |-----------|--------------------------------------------------
| `id`               | UUID         | ✅ PK     | Định danh duy nhất 
| `order_number`     | VARCHAR(30)  | ✅ UQ     | Số đơn hàng — format: `KL-YYYYMMDD-XXXX` 
| `partner_id`       | UUID         | — FK      | Khách hàng → `Partner.id` (NULL nếu Guest) 
| `guest_email`      | VARCHAR(255) | —         | Email Guest — bắt buộc nếu `partner_id IS NULL` 
| `status`           | ENUM         | ✅        | `draft` / `confirmed` / `cancelled` 
| `delivery_status`  | ENUM         | —         | `pending` / `delivering` / `delivered` 
| `invoice_status`   | ENUM         | —         | `not_invoiced` / `invoiced` 
| `shipping_name`    | VARCHAR(255) | ✅       | Tên người nhận (snapshot) 
| `shipping_phone`   | VARCHAR(20)  | ✅       | SĐT người nhận (snapshot) 
| `shipping_address` | TEXT         | ✅       | Địa chỉ giao hàng (snapshot) 
| `shipping_province`| VARCHAR(100) | —         | Tỉnh / Thành phố giao hàng 
| `subtotal`         | DECIMAL(15,2)| ✅       | Tổng tiền hàng (chưa VAT, chưa ship) 
| `vat_amount`       | DECIMAL(15,2)| ✅       | Tổng tiền thuế VAT 
| `shipping_fee`     | DECIMAL(15,2)| ✅       | Phí vận chuyển 
| `total_amount`     | DECIMAL(15,2)| ✅       | Tổng thanh toán = subtotal + vat_amount + shipping_fee 
| `payment_method`   | ENUM         | —         | `vnpay` / `momo` / `cod` 
| `payment_status`   | ENUM         | —         | `pending` / `paid` / `failed` 
| `payment_ref`      | VARCHAR(100) | —         | Mã giao dịch từ cổng thanh toán 
| `note`             | TEXT         | —         | Ghi chú của khách hàng 
| `confirmed_at`     | TIMESTAMP    | —         | Thời điểm xác nhận đơn 
| `cancelled_at`     | TIMESTAMP    | —         | Thời điểm hủy đơn 
| `cancel_reason`    | TEXT         | —         | Lý do hủy 
| `created_at`       | TIMESTAMP    | ✅       | Thời điểm tạo đơn 

**Format số đơn hàng:**

```
KL-YYYYMMDD-XXXX

Trong đó:
  KL   = Kochi Lens prefix
  YYYY = Năm (4 chữ số)
  MM   = Tháng (2 chữ số, có padding)
  DD   = Ngày (2 chữ số, có padding)
  XXXX = Số thứ tự trong ngày (4 chữ số, có padding, reset mỗi ngày)

Ví dụ: KL-20260327-0001, KL-20260327-0002
```

---

## 3.6 Entity: OrderLine (Chi tiết đơn hàng)

Mỗi đơn hàng có một hoặc nhiều dòng, mỗi dòng tương ứng với một sản phẩm/biến thể.

> **Lý do snapshot:** Giá, tên sản phẩm được lưu lại tại thời điểm đặt hàng. Khi Admin cập nhật giá sau này, lịch sử đơn hàng vẫn chính xác — đây là yêu cầu bắt buộc cho hệ thống kế toán.

| Trường          | Kiểu dữ liệu | Ràng buộc | Mô tả 
|-----------------|--------------|-----------|---------------------------------------------------------------------------
| `id`            | UUID         | ✅ PK     | Định danh dòng 
| `order_id`      | UUID         | ✅ FK     | Đơn hàng → `Order.id` 
| `product_id`    | UUID         | ✅ FK     | Sản phẩm → `Product.id` 
| `variant_id`    | UUID         | — FK      | Biến thể → `ProductVariant.id` (NULL nếu không có biến thể) 
| `product_name`  | VARCHAR(500) | ✅        | **[Snapshot]** Tên sản phẩm tại thời điểm đặt 
| `variant_sku`   | VARCHAR(80)  | ✅        | **[Snapshot]** SKU tại thời điểm đặt 
| `variant_attrs` | JSONB        | —         | **[Snapshot]** Thuộc tính biến thể: `{"color": "Black", "size": "50mm"}` 
| `qty`           | INTEGER      | ✅        | Số lượng mua — phải >= 1 
| `unit_price`    | DECIMAL(15,2)| ✅        | **[Snapshot]** Đơn giá tại thời điểm đặt 
| `vat_rate`      | DECIMAL(5,2) | ✅        | **[Snapshot]** Thuế VAT áp dụng cho dòng 
| `vat_amount`    | DECIMAL(15,2)| ✅        | Tiền thuế của dòng = `unit_price × qty × vat_rate / 100` 
| `line_total`    | DECIMAL(15,2)| ✅        | Thành tiền = `qty × unit_price` (chưa VAT) 

**Tính toán:**

```
vat_amount = unit_price × qty × (vat_rate / 100)
line_total  = unit_price × qty
line_grand  = line_total + vat_amount

Order.subtotal   = SUM(line_total)
Order.vat_amount = SUM(vat_amount)
Order.total_amount = subtotal + vat_amount + shipping_fee
```

---

## 3.7 Quan hệ giữa các Entity (ERD)

```
┌──────────────┐        ┌──────────────────┐
│   Partner    │        │     Category     │
│───────────── │        │──────────────────│
│ id (PK)      │        │ id (PK)          │
│ name         │        │ name             │
│ partner_type │        │ parent_id (FK)   │
│ email        │        └────────┬─────────┘
│ tax_code     │                 │ 1
│ ...          │                 │
└──────┬───────┘                 │ N
       │ 1                ┌──────┴───────────────────────────┐
       │                  │           Product                │
       │ N                │──────────────────────────────────│
┌──────┴───────┐          │ id (PK)                          │
│    Order     │          │ name                             │
│───────────── │          │ sku (UQ)                         │
│ id (PK)      │          │ barcode (UQ)                     │
│ order_number │          │ sale_price                       │
│ partner_id   ├─────────►│ vat_rate                         │
│ status       │          │ has_variants                     │
│ total_amount │          │ status                           │
│ ...          │          │ category_id (FK) ───────────────►│ Category
└──────┬───────┘          └───────────────┬──────────────────┘
       │ 1                                │ 1
       │                                  │
       │ N                                │ N
┌──────┴───────────┐        ┌─────────────┴────────────-─┐
│   OrderLine      │        │      ProductVariant        │
│───────────────── │        │─────────────────────────── │
│ id (PK)          │        │ id (PK)                    │
│ order_id (FK)    │        │ product_id (FK)            │
│ product_id (FK) ─┼───────►│ variant_sku (UQ)           │
│ variant_id (FK) ─┼───────►│ color / size / aperture    │
│ product_name*    │        │ price_override             │
│ variant_sku*     │        │ stock_qty                  │
│ unit_price*      │        │ min_stock_alert            │
│ qty              │        │ is_active                  │
│ line_total       │        └────────────────────────────┘
└──────────────────┘

* Snapshot tại thời điểm đặt hàng
```

**Bảng quan hệ:**

| Quan hệ                   | Cardinality | Ghi chú 
|---------------------------|-------------|------------------------------------------------
| Partner → Order           | 1:N         | Một khách hàng có nhiều đơn hàng 
| Order → OrderLine         | 1:N         | Một đơn hàng có nhiều dòng sản phẩm 
| Product → ProductVariant  | 1:N         | Một sản phẩm có nhiều biến thể 
| Product → OrderLine       | 1:N         | Một sản phẩm xuất hiện ở nhiều đơn 
| ProductVariant → OrderLine| 1:N         | Một biến thể xuất hiện ở nhiều đơn 
| Category → Product        | 1:N         | Một danh mục chứa nhiều sản phẩm 
| Category → Category       | 1:N         | Danh mục cha → danh mục con (self-referencing) 

---

## 3.8 Luồng trạng thái đơn hàng (Order State Machine)

### Trạng thái `Order.status`

```
                        ┌─────────┐
         Tạo đơn        │         │
   ──────────────────►  │  draft  │
                        │         │
                        └────┬────┘
                             │
              Thanh toán thành công
              (payment_status = 'paid')
                             │
                             ▼
                        ┌───────────┐
                        │ confirmed │──────────────────────────────────┐
                        │           │                                  │
                        └─────┬─────┘                                  │
                              │                                        │
              Admin hủy đơn   │                                        │
              (manual)        │                                        │
                              ▼                                        ▼
                        ┌───────────┐                    delivery_status: pending
                        │ cancelled │                            │
                        └───────────┘                            │ Bàn giao đơn vị vận chuyển
                                                                 ▼
                                                    delivery_status: delivering
                                                                 │
                                                                 │ Giao thành công
                                                                 ▼
                                                    delivery_status: delivered
                                                                 │
                                                                 │
                                                                 ▼
                                                       invoice_status: invoiced
                                                       (Kế toán xuất hóa đơn VAT)
```

### Quy tắc chuyển trạng thái

| Từ trạng thái | Đến trạng thái      | Điều kiện                        | Người thực hiện 
|-------------- |---------------------|----------------------------------|----------------
| `draft`       | `confirmed`         | `payment_status = 'paid'`        | Hệ thống tự động 
| `draft`       | `cancelled`         | Timeout 30 phút không thanh toán | Cron job tự động 
| `confirmed`   | `cancelled`         | Admin thao tác thủ công          | Admin 
| `confirmed`   | không thể → `draft` | ❌ Không cho phép                | — 
| `cancelled`   | không thể chuyển    | ❌ Trạng thái cuối               | — 

### Trạng thái `payment_status`

```
pending → paid     (thanh toán thành công)
pending → failed   (thanh toán thất bại)
failed  → pending  (customer thử lại — tối đa 3 lần)
```

---

## 3.9 Yêu cầu phi chức năng (NFR)

| Loại | Yêu cầu | Đo lường |
|------|---------|----------|
| **Hiệu năng** | Trang danh sách sản phẩm load < 2 giây với tối đa 1.000 sản phẩm | Lighthouse P95 |
| **Tồn kho realtime** | Độ trễ cập nhật tồn kho ≤ 5 giây sau khi đơn hàng được xác nhận | Server-side timestamp diff |
| **Thanh toán** | Timeout phiên thanh toán: 10 phút kể từ lúc redirect đến VNPay/MoMo | Session timer |
| **Email** | Gửi email xác nhận trong ≤ 2 phút sau `payment_status = 'paid'` | Email queue monitor |
| **Bảo mật** | Giá sản phẩm tính toán server-side — không tin tưởng giá từ client request | Code review |
| **Tính sẵn sàng** | Uptime ≥ 99.5% (ngoại trừ maintenance window đã thông báo trước) | Uptime monitor |
| **Tính toàn vẹn dữ liệu** | Snapshot giá và tên sản phẩm trong `OrderLine` — lịch sử đơn hàng không thay đổi | Database constraint |
| **Audit log** | Mọi thao tác tạo/sửa/xóa sản phẩm và đơn hàng được ghi nhận đầy đủ | Log review |
| **Concurrent** | Hệ thống xử lý đúng khi nhiều Customer cùng mua sản phẩm còn ít hàng | Pessimistic locking hoặc optimistic concurrency |

---

## 3.10 Glossary

| Thuật ngữ               | Định nghĩa 
|-------------------------|------------------------------------------------------------------------------------------------
| **SKU**                 | Stock Keeping Unit — mã định danh hàng hóa nội bộ, duy nhất trong toàn hệ thống 
| **Barcode**             | Mã vạch theo chuẩn EAN-13 hoặc UPC-A, dùng cho thiết bị scan tại kho 
| **Biến thể (Variant)**  | Phiên bản khác nhau của cùng một sản phẩm (khác màu, kích thước, tiêu cự ống kính) 
| **Price Override**      | Giá riêng của biến thể, ghi đè lên giá của sản phẩm cha 
| **Draft Order**         | Đơn hàng tạm thời, tạo trước khi thanh toán để giữ slot hàng trong kho 
| **Sale Order**          | Đơn hàng đã được xác nhận sau khi thanh toán thành công (`status = confirmed`) 
| **Snapshot**            | Bản sao dữ liệu lưu tại một thời điểm cụ thể — không thay đổi kể cả khi dữ liệu gốc bị cập nhật 
| **VAT**                 | Value Added Tax — thuế giá trị gia tăng, áp dụng 3 mức: 0%, 8%, 10% 
| **PIM**                 | Product Information Management — hệ thống quản lý thông tin sản phẩm 
| **OMS**                 | Order Management System — hệ thống quản lý đơn hàng (xử lý kho + kế toán) 
| **Guest**               | Khách vãng lai — đặt hàng không cần tạo tài khoản, nhận xác nhận qua email 
| **B2C**                 | Business to Consumer — khách hàng cá nhân có tài khoản đăng ký 
| **B2B**                 | Business to Business — khách hàng doanh nghiệp, có MST để xuất hóa đơn VAT 
| **MST**                 | Mã số thuế doanh nghiệp — bắt buộc với khách hàng B2B để xuất hóa đơn VAT 
| **Effective Price**     | Giá hiệu lực tại thời điểm hiện tại: `promo_price` (nếu đang trong thời gian KM) hoặc `sale_price` 
| **Race Condition**      | Tình huống nhiều request cùng đọc/ghi dữ liệu gây ra kết quả sai — ví dụ: 2 khách cùng mua 1 hàng còn lại 
| **Pessimistic Locking** | Khóa bản ghi database trước khi đọc để ngăn race condition — dùng `SELECT FOR UPDATE` 
| **Debounce**            | Kỹ thuật trì hoãn thực thi hàm cho đến khi người dùng ngừng thao tác trong X milliseconds 
| **Cron Job**            | Tác vụ chạy tự động theo lịch định kỳ — ví dụ: tắt giá KM sau khi hết hạn 

---




