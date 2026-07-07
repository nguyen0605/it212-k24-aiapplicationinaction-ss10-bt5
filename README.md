# BÀI 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Thiết kế luồng xử lý (Input/Output/Sơ đồ)

### Input (Dữ liệu đầu vào)
- `userId` (Long): ID người dùng đang xem sản phẩm
- `currentProductId` (Long): ID sản phẩm người dùng đang xem
- `limit` (int): Số lượng sản phẩm gợi ý trả về (mặc định: 5)

### Output (Kết quả trả về)
- `List<ProductRecommendationDTO>`: Danh sách sản phẩm gợi ý gồm: productId, name, thumbnail, price, relevanceScore, recommendReason (ví dụ: "Khách hàng thường mua kèm", "Dựa trên lịch sử mua hàng của bạn")

### Sơ đồ luồng logic (ASCII)

```
[User xem sản phẩm A]
        |
        v
[Gọi API: GET /api/v1/recommendations?productId=A&userId=U]
        |
        v
[RecommendationService]
        |
        |---> [Truy vấn lịch sử mua hàng của user U]
        |          (Bảng: orders + order_items)
        |
        |---> [Tìm danh mục của sản phẩm A]
        |          (Bảng: products.category_id)
        |
        |---> [Collaborative Filtering cơ bản:]
        |     "Những user mua A cũng hay mua sản phẩm nào?"
        |          (SQL: JOIN order_items WHERE productId=A)
        |
        v
[Tổng hợp + Loại trùng + Sắp xếp theo relevanceScore]
        |
        v
[Trả về List<ProductRecommendationDTO> (limit=5)]
        |
        v
[Frontend hiển thị "Sản phẩm gợi ý cho bạn"]
```

---

## 2. Workflow/Mega-Prompt đã sử dụng

```text
Hãy đóng vai trò là một Senior Business Analyst chuyên về hệ thống E-commerce và AI Recommendation.

Khách hàng đưa ra yêu cầu thô: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Nhiệm vụ của bạn: Chuyển hóa yêu cầu thô này thành một module SRS hoàn chỉnh gồm đầy đủ các phần sau. Thực hiện tuần tự từng phần, không bỏ qua bất kỳ phần nào:

**PHẦN 1 — Use Case Description:**
- Use Case Name: Gợi ý sản phẩm thông minh (AI Product Recommendation)
- Actor(s): Registered User, Guest User, Recommendation Engine
- Preconditions (Điều kiện tiên quyết)
- Main Success Scenario (Kịch bản thành công chính — tối thiểu 8 bước)
- Alternative Flows (Luồng thay thế): Xử lý khi user chưa có lịch sử mua hàng (cold start problem)
- Exception Flows (Luồng ngoại lệ): API recommendation timeout, database unavailable

**PHẦN 2 — Functional Requirements:**
- Liệt kê tối thiểu 8 yêu cầu chức năng theo chuẩn FR-ID | Title | Description | Input | Output | Business Rule
- BẮT BUỘC bao gồm:
  * FR cho trường hợp user mới chưa có lịch sử (cold start → fallback sang Best Seller của danh mục)
  * FR cho trường hợp loại trừ sản phẩm đã mua gần đây (trong 30 ngày) khỏi danh sách gợi ý
  * FR cho giới hạn hiệu năng: API response time ≤ 200ms

**PHẦN 3 — Data Dictionary (Từ điển dữ liệu sơ bộ):**
- Liệt kê các entity chính cần thiết: tên bảng, các cột quan trọng, kiểu dữ liệu, mô tả ý nghĩa nghiệp vụ
- Tập trung vào các bảng: recommendations_cache, user_purchase_history (view/materialized), product_similarity_score
```

---

## 3. Minh chứng thực tế (Text Log cuộc hội thoại)

```markdown
### LƯỢT CHAT: Xây dựng SRS Module Gợi ý sản phẩm thông minh

**User Prompt:**
> [Nội dung Mega-Prompt ở trên]

**AI Response:**

# MODULE SRS: AI PRODUCT RECOMMENDATION — SHOP AI

---

## PHẦN 1: USE CASE DESCRIPTION

### UC-RECOMMEND-01: Gợi ý sản phẩm thông minh khi xem chi tiết

**Use Case Name:** Gợi ý sản phẩm thông minh (AI Product Recommendation)  
**Actor(s):** Registered User, Guest User, Recommendation Engine (hệ thống nội bộ)  
**Preconditions:**
- Người dùng đang xem trang chi tiết một sản phẩm (Product Detail Page).
- API endpoint `/api/v1/recommendations` đang hoạt động bình thường.

**Main Success Scenario (Kịch bản thành công — Registered User):**
1. Người dùng điều hướng đến trang chi tiết sản phẩm A (productId = X).
2. Frontend tự động gọi: `GET /api/v1/recommendations?productId=X&userId=U&limit=5`.
3. `RecommendationController` nhận request và chuyển đến `RecommendationService`.
4. `RecommendationService` truy vấn lịch sử mua hàng của User U trong 90 ngày qua.
5. Hệ thống thực hiện thuật toán Item-Based Collaborative Filtering: "Những user đã mua sản phẩm X cũng hay mua sản phẩm nào khác?"
6. Hệ thống tính điểm `relevanceScore` cho từng sản phẩm ứng viên, loại bỏ các sản phẩm đã mua trong 30 ngày gần nhất, hết hàng (out of stock), hoặc không còn kinh doanh.
7. Sắp xếp giảm dần theo `relevanceScore` và lấy top 5.
8. Kết quả được cache vào Redis (TTL = 10 phút) với key `recommend:{productId}:{userId}`.
9. Trả về danh sách `List<ProductRecommendationDTO>` trong ≤ 200ms.
10. Frontend hiển thị section "Sản phẩm gợi ý cho bạn" bên dưới trang chi tiết.

**Alternative Flow A1: Cold Start (User chưa có lịch sử mua hàng)**
- A1.1: Bước 4 trả về danh sách rỗng (lịch sử = 0 giao dịch).
- A1.2: Hệ thống chuyển sang chiến lược fallback: Truy vấn Top Best Seller của cùng category với sản phẩm X trong 7 ngày qua.
- A1.3: Thêm nhãn "Sản phẩm phổ biến trong danh mục này" vào `recommendReason`.
- A1.4: Tiếp tục từ bước 6 của Main Scenario.

**Exception Flow E1: Recommendation service timeout**
- E1.1: Nếu bước 5–7 mất quá 200ms, hệ thống trả về fallback response ngay lập tức.
- E1.2: Fallback: Lấy Top 5 Best Seller toàn hệ thống (kết quả pre-computed, lưu sẵn trong Redis).
- E1.3: Ghi log cảnh báo `WARN: RecommendationService timeout for productId=X, fallback to global bestseller`.

---

## PHẦN 2: FUNCTIONAL REQUIREMENTS

| FR-ID | Title | Description | Input | Output | Business Rule |
|:------|:------|:-----------|:------|:-------|:-------------|
| FR-REC-001 | Gợi ý dựa trên Collaborative Filtering | Hệ thống phân tích pattern mua hàng: "User đã mua A thường cũng mua B" để sinh danh sách gợi ý cá nhân hóa. | userId, productId, limit | List<ProductRecommendationDTO> (max = limit) | Chỉ gợi ý sản phẩm đang ACTIVE và còn hàng (stock > 0). |
| FR-REC-002 | Fallback Cold Start — Best Seller by Category | Khi user chưa có lịch sử mua hàng (tổng orders = 0), hệ thống trả về Top N Best Seller của cùng danh mục với sản phẩm đang xem. | categoryId của sản phẩm đang xem, limit | List<ProductRecommendationDTO> với reason="Phổ biến trong danh mục" | Best Seller được tính theo doanh số 7 ngày gần nhất, cập nhật mỗi giờ. |
| FR-REC-003 | Loại trừ sản phẩm đã mua gần đây | Các sản phẩm user đã mua thành công trong 30 ngày gần nhất KHÔNG được xuất hiện trong danh sách gợi ý (tránh gợi ý vô nghĩa). | userId | Danh sách blacklist productId (trong 30 ngày) | Áp dụng cho Registered User. Guest User không có blacklist. |
| FR-REC-004 | Loại trừ sản phẩm đang xem | Sản phẩm đang được xem (currentProductId) không được xuất hiện trong danh sách kết quả gợi ý. | currentProductId | — | Bắt buộc áp dụng mọi trường hợp. |
| FR-REC-005 | Cache kết quả gợi ý | Kết quả gợi ý được cache tại Redis để giảm tải DB. Key format: `recommend:{productId}:{userId}` (Registered) hoặc `recommend:{productId}:guest` (Guest). | — | Cache hit rate ≥ 95% trong điều kiện bình thường | TTL của cache = 10 phút. Xóa cache khi dữ liệu mua hàng của user cập nhật. |
| FR-REC-006 | API Response Time ≤ 200ms | Toàn bộ quá trình từ nhận request đến trả về response phải hoàn thành trong vòng 200ms ở điều kiện P95 (95th percentile), bao gồm cả thời gian truy vấn DB và tính toán. | — | Thời gian phản hồi | Nếu vượt 200ms, tự động fallback sang cached response hoặc global bestseller. |
| FR-REC-007 | Hiển thị lý do gợi ý (Recommendation Reason) | Mỗi sản phẩm gợi ý phải kèm theo nhãn giải thích ngắn gọn cho người dùng biết TẠI SAO sản phẩm đó được gợi ý. | — | `recommendReason: String` (ví dụ: "Khách hàng thường mua kèm", "Phổ biến trong danh mục", "Dựa trên lịch sử mua hàng") | Tối đa 50 ký tự. |
| FR-REC-008 | Ghi nhận Impression và Click để cải thiện model | Hệ thống ghi nhận mỗi lần danh sách gợi ý được hiển thị (Impression) và mỗi lần người dùng click vào sản phẩm gợi ý (Click) để phục vụ tính toán CTR và cải thiện thuật toán. | userId/sessionId, productId, action (IMPRESSION/CLICK), timestamp | Ghi vào bảng `recommendation_events` | Dữ liệu events được xử lý batch mỗi 1 giờ để cập nhật similarity score. |

---

## PHẦN 3: DATA DICTIONARY (Sơ bộ)

### Bảng: `recommendations_cache`
| Cột | Kiểu dữ liệu | Mô tả |
|:----|:------------|:------|
| cache_key | VARCHAR(255) PK | Key format: `recommend:{productId}:{userId}` |
| recommended_products | JSON | Mảng JSON chứa danh sách ProductRecommendationDTO |
| created_at | TIMESTAMP | Thời điểm cache được tạo |
| expires_at | TIMESTAMP | Thời điểm cache hết hạn (created_at + 10 phút) |

> Lưu ý: Trong thực tế, bảng này được quản lý bởi Redis, không phải MySQL.

### Bảng: `recommendation_events`
| Cột | Kiểu dữ liệu | Mô tả |
|:----|:------------|:------|
| id | BIGINT PK AUTO_INCREMENT | Khóa chính |
| user_id | BIGINT NULL | ID người dùng (NULL nếu là Guest) |
| session_id | VARCHAR(100) | Session ID cho Guest tracking |
| source_product_id | BIGINT | Sản phẩm đang xem khi hiển thị gợi ý |
| recommended_product_id | BIGINT | Sản phẩm được gợi ý |
| action | ENUM('IMPRESSION','CLICK') | Loại tương tác |
| created_at | TIMESTAMP | Thời điểm xảy ra sự kiện |

### View: `product_similarity_score` (Materialized, cập nhật mỗi giờ)
| Cột | Kiểu dữ liệu | Mô tả |
|:----|:------------|:------|
| product_a_id | BIGINT | Sản phẩm A |
| product_b_id | BIGINT | Sản phẩm B được gợi ý khi xem A |
| similarity_score | FLOAT | Điểm tương đồng (0.0 — 1.0), tính bằng Cosine Similarity trên ma trận mua hàng |
| co_purchase_count | INT | Số lần A và B được mua trong cùng một đơn hàng (trong 90 ngày) |
| last_updated | TIMESTAMP | Thời điểm cập nhật gần nhất |
```
