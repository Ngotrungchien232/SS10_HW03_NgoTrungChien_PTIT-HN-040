# TÀI LIỆU SRS TỔNG HỢP (AI-ASSISTED ANALYSIS)

---

# 1. PHÂN TÍCH & LỰA CHỌN CHIẾN LƯỢC TÀI LIỆU HÓA (Checkout Flow)

## 1.1 Đáp án lựa chọn

**Phương án tối ưu: Phương án B**

---

## 1.2 Lý do lựa chọn

- Giữ toàn bộ ngữ cảnh hệ thống (global context)
- Truy vết được luồng end-to-end từ `/api/v1/checkout`
- Hiểu được toàn bộ kiến trúc:
  - Controller → Service → Repository → Security Filter
- Phù hợp để tạo tài liệu SRS dạng hệ thống (system-level specification)
- Giảm rủi ro thiếu bước nghiệp vụ khi tổng hợp

---

## 1.3 Rủi ro phương án khác

### Phương án A (VSCode + Copilot)

- Context bị chia nhỏ theo file
- Không thấy được toàn bộ flow checkout
- Dễ thiếu logic quan trọng (JWT, validation, security filter)

### Phương án C (Copy vào ChatGPT/Gemini)

- Giới hạn context window
- Mất quan hệ giữa các module
- Chỉ phân tích snapshot, không có khả năng điều hướng code

---

# 2. FUNCTIONAL REQUIREMENTS - AUTHENTICATION MODULE

## 2.1 Authentication Overview

FR-01: Hệ thống xác thực bằng username/password và JWT  
FR-02: Kiểm tra trạng thái tài khoản trước khi login  
FR-03: Từ chối nếu tài khoản Inactive

---

## 2.2 Login Requirements

FR-04: Cho phép đăng nhập hợp lệ  
FR-05: Kiểm tra mật khẩu mã hóa  
FR-06: Tăng số lần sai mật khẩu  
FR-07: Khóa tài khoản nếu sai > 5 lần  
FR-08: Reset bộ đếm sau khi hết thời gian khóa

---

## 2.3 JWT Token Management

FR-09: Tạo JWT khi login thành công  
FR-10: JWT chứa userId, role, expiry  
FR-11: Validate JWT cho mọi request  
FR-12: Token hết hạn → yêu cầu login lại / refresh  
FR-13: Logout → vô hiệu hóa token

---

## 2.4 RBAC

FR-14: Phân quyền theo role trong token  
FR-15: Kiểm tra quyền trước API access  
FR-16: Không có quyền → trả 403

---

## 2.5 Edge Cases

FR-17: Inactive account không được login  
FR-18: Sai mật khẩu > 5 lần → khóa tài khoản  
FR-19: Token sai định dạng → 401  
FR-20: Log toàn bộ lỗi xác thực

---

# 3. CART SERVICE - BUSINESS RULES & LOGIC FIX

## 3.1 Logic Issues phát hiện

- Quantity chưa được validate (có thể âm hoặc = 0)
- Không kiểm tra inventory trước khi thêm giỏ hàng
- Thiếu rule chống vượt tồn kho
- Chưa validate trạng thái sản phẩm

---

## 3.2 Business Rules

### Product Validation

BR-01: Product phải tồn tại  
BR-02: Không tồn tại → báo lỗi  
BR-03: Product phải ở trạng thái bán được

---

### Quantity Validation

BR-04: Quantity > 0  
BR-05: Quantity ≤ 0 → reject  
BR-06: Quantity không vượt inventory  
BR-07: (existing + new) ≤ inventory

---

### Cart Processing

BR-08: Nếu tồn tại → cộng dồn quantity  
BR-09: Nếu chưa tồn tại → tạo mới CartItem  
BR-10: Mỗi user chỉ có 1 CartItem / product

---

### Data Consistency

BR-11: Save phải atomic  
BR-12: Không được partial update

---

### Error Handling

BR-13: Log toàn bộ lỗi  
BR-14: Trả lỗi rõ ràng theo rule vi phạm

---

### Future Extension

BR-15: Cho phép mở rộng promotion / limit rule

---

# 4. KẾT LUẬN CHUNG

## 4.1 Điểm cốt lõi

- AI-first IDE (Antigravity) phù hợp nhất cho phân tích hệ thống lớn
- SRS chất lượng cao cần:
  - Context đầy đủ
  - Luồng end-to-end
  - Edge case rõ ràng

## 4.2 Giá trị kỹ thuật rút ra

- Không phân tích code theo file rời rạc
- Luôn ưu tiên phân tích theo flow nghiệp vụ
- Business Rules là cầu nối giữa code và hệ thống thật

---
