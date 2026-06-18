# BÀI TẬP SÁNG TẠO - KHỞI TẠO WORKFLOW SRS HOÀN CHỈNH

## Sinh viên: ....................................

## MSSV: .........................................

## Môn học: ......................................

---

# 1. PHÂN TÍCH & THIẾT KẾ NGHIỆP VỤ

## 1.1 Yêu cầu thô từ khách hàng

> "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

---

## 1.2 Mục tiêu nghiệp vụ

Xây dựng chức năng AI Product Recommendation giúp đề xuất các sản phẩm phù hợp cho người dùng dựa trên:

* Sản phẩm hiện tại đang xem.
* Lịch sử mua hàng của người dùng.
* Danh mục sản phẩm liên quan.
* Hành vi mua sắm trước đó.

Mục tiêu:

* Tăng tỷ lệ mua hàng.
* Tăng giá trị đơn hàng trung bình.
* Cải thiện trải nghiệm người dùng.

---

## 1.3 Input / Output

### Input

| STT | Dữ liệu            | Mô tả                     |
| --- | ------------------ | ------------------------- |
| 1   | User ID            | Mã người dùng             |
| 2   | Current Product ID | Sản phẩm đang xem         |
| 3   | Purchase History   | Danh sách sản phẩm đã mua |
| 4   | Product Catalog    | Danh mục sản phẩm         |

### Output

| STT | Dữ liệu               | Mô tả                      |
| --- | --------------------- | -------------------------- |
| 1   | Recommended Products  | Danh sách sản phẩm đề xuất |
| 2   | Recommendation Score  | Điểm phù hợp               |
| 3   | Recommendation Reason | Lý do đề xuất              |

---

## 1.4 Luồng xử lý nghiệp vụ

### Mô tả bằng văn bản

1. Người dùng truy cập trang chi tiết sản phẩm.
2. Hệ thống lấy thông tin sản phẩm đang xem.
3. Hệ thống truy xuất lịch sử mua hàng của người dùng.
4. AI Recommendation Engine phân tích dữ liệu.
5. Tính toán mức độ liên quan.
6. Chọn Top N sản phẩm phù hợp nhất.
7. Trả kết quả đề xuất lên giao diện.

---

## 1.5 Sơ đồ ASCII Workflow

```text
+------------------+
| User View Product|
+--------+---------+
         |
         v
+------------------+
| Get Product Info |
+--------+---------+
         |
         v
+------------------------+
| Get Purchase History   |
+-----------+------------+
            |
            v
+------------------------+
| Recommendation Engine  |
+-----------+------------+
            |
            v
+------------------------+
| Calculate Similarity   |
+-----------+------------+
            |
            v
+------------------------+
| Select Top Products    |
+-----------+------------+
            |
            v
+------------------------+
| Display Recommendation |
+------------------------+
```

---

# 2. THIẾT KẾ WORKFLOW PROMPT

## Prompt 1 - Phân tích yêu cầu

```text
You are a Senior Business Analyst.

Analyze the following business requirement:

"I want the system to automatically recommend related products when users are viewing an item, based on their purchase history."

Tasks:
1. Identify business goals.
2. Define actors.
3. Define inputs and outputs.
4. Describe business workflow.
5. List assumptions.
```

---

## Prompt 2 - Sinh Use Case Description

```text
Based on the analyzed requirement, create a complete Use Case Description.

Include:
- Use Case Name
- Goal
- Actors
- Preconditions
- Postconditions
- Main Flow
- Alternative Flows
- Exceptions
```

---

## Prompt 3 - Sinh Functional Requirements

```text
Generate Software Requirements Specification Functional Requirements.

Format:

FR-001
FR-002
FR-003

For each requirement provide:
- Requirement ID
- Description
- Priority
```

---

## Prompt 4 - Sinh Data Dictionary

```text
Generate a preliminary Data Dictionary for the AI Product Recommendation module.

Include:

Entity Name
Attribute Name
Data Type
Description
Constraints
```

---

## Prompt 5 - Tổng hợp SRS

```text
Combine all generated outputs into a mini Software Requirements Specification document containing:

1. Introduction
2. Use Case Description
3. Functional Requirements
4. Data Dictionary

Use professional IEEE-style formatting.
```

---

# 3. MINH CHỨNG THỰC TẾ (TEXT LOG)

## User

Analyze the following business requirement:

"I want the system to automatically recommend related products when users are viewing an item, based on their purchase history."

Tasks:

1. Identify business goals.
2. Define actors.
3. Define inputs and outputs.
4. Describe business workflow.
5. List assumptions.

---

## Antigravity

### Business Goals

* Increase conversion rate.
* Improve user engagement.
* Increase average order value.

### Actors

* Customer
* Recommendation Engine
* Product Database

### Inputs

* User ID
* Product ID
* Purchase History

### Outputs

* Recommended Product List
* Recommendation Score

### Workflow

1. User opens product page.
2. System retrieves current product.
3. System retrieves purchase history.
4. Recommendation engine calculates relevance.
5. System displays recommendations.

### Assumptions

* User is logged in.
* Purchase history exists.
* Product catalog is available.

---

## User

Generate a complete Use Case Description.

---

## Antigravity

### Use Case Name

Generate Product Recommendations

### Primary Actor

Customer

### Goal

Provide personalized product recommendations.

### Preconditions

* User is authenticated.
* Product page is opened.

### Main Flow

1. User views product.
2. System retrieves user history.
3. System analyzes data.
4. System generates recommendations.
5. System displays recommendations.

### Alternative Flow

A1. No purchase history available.
A2. Recommend based on product category.

### Exceptions

E1. Product data unavailable.
E2. Recommendation service failure.

### Postconditions

Recommendations are displayed successfully.

---

## User

Generate Functional Requirements.

---

## Antigravity

FR-001
System shall retrieve the current product information.

FR-002
System shall retrieve user purchase history.

FR-003
System shall analyze relationships between products.

FR-004
System shall generate personalized recommendations.

FR-005
System shall display top recommended products.

FR-006
System shall support recommendation fallback logic.

FR-007
System shall log recommendation activities.

---

## User

Generate Data Dictionary.

---

## Antigravity

### User

| Field  | Type    | Description            |
| ------ | ------- | ---------------------- |
| UserID | Integer | Unique user identifier |
| Name   | String  | User name              |

### Product

| Field       | Type    | Description        |
| ----------- | ------- | ------------------ |
| ProductID   | Integer | Product identifier |
| ProductName | String  | Product name       |
| CategoryID  | Integer | Product category   |

### PurchaseHistory

| Field     | Type    | Description       |
| --------- | ------- | ----------------- |
| HistoryID | Integer | Record ID         |
| UserID    | Integer | Buyer ID          |
| ProductID | Integer | Purchased product |

### Recommendation

| Field            | Type    | Description          |
| ---------------- | ------- | -------------------- |
| RecommendationID | Integer | Recommendation ID    |
| UserID           | Integer | User ID              |
| ProductID        | Integer | Recommended Product  |
| Score            | Decimal | Recommendation score |

---

# 4. MINI SRS KẾT QUẢ CUỐI

## Use Case

Generate Product Recommendations

### Actor

Customer

### Goal

Provide personalized recommendations based on purchase history.

### Main Flow

1. User views a product.
2. System loads user purchase history.
3. AI engine analyzes purchasing behavior.
4. System identifies relevant products.
5. Recommendations are displayed.

---

## Functional Requirements

| ID     | Requirement                     |
| ------ | ------------------------------- |
| FR-001 | Retrieve current product        |
| FR-002 | Retrieve purchase history       |
| FR-003 | Analyze product relevance       |
| FR-004 | Generate recommendation list    |
| FR-005 | Display top recommendations     |
| FR-006 | Support fallback recommendation |
| FR-007 | Log recommendation activity     |

---

## Data Dictionary

### User

* UserID : Integer
* Name : String

### Product

* ProductID : Integer
* ProductName : String
* CategoryID : Integer

### PurchaseHistory

* HistoryID : Integer
* UserID : Integer
* ProductID : Integer

### Recommendation

* RecommendationID : Integer
* UserID : Integer
* ProductID : Integer
* Score : Decimal

---

# KẾT LUẬN

Workflow Prompt đã chuyển đổi thành công yêu cầu thô của khách hàng thành tài liệu SRS cơ bản gồm:

* Phân tích nghiệp vụ
* Use Case Description
* Functional Requirements
* Data Dictionary

Đồng thời cung cấp minh chứng thực nghiệm dưới dạng hội thoại đầy đủ với LLM.
