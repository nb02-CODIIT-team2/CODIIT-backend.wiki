# Codi‐It ERD 설계 (Mermaid 기반)

- 본 문서는 Codi‐It 프로젝트의 데이터베이스 구조를 Mermaid ERD 형식으로 정의한 것입니다.  
- 아래 다이어그램은 주요 테이블 간의 관계, 각 테이블의 컬럼, 키(PK, FK), 제약조건 등을 포함합니다.
---

```mermaid
erDiagram
  User {
    string id
    string name
    string email
    string passwordHash
    string type
    string image
    int    points
    string gradeLevel
    datetime createdAt
    datetime updatedAt
    datetime deletedAt
  }
  Session {
    string id
    string userId
    string refreshToken
    datetime expiresAt
    datetime createdAt
  }
  PointTransaction {
    string id
    string userId
    int    delta
    string reason
    string orderId
    datetime createdAt
  }
  Store {
    string id
    string name
    string address
    string detailAddress
    string phoneNumber
    string content
    string image
    datetime createdAt
    datetime updatedAt
    string sellerId
  }
  FavoriteStore {
    string id
    string storeId
    string userId
    datetime createdAt
  }
  Cart {
    string id
    string buyerId
    int    quantity
    datetime createdAt
    datetime updatedAt
  }
  CartItem {
    string id
    string cartId
    string productId
    string sizeId
    int    quantity
    datetime createdAt
    datetime updatedAt
  }
  Product {
    string id
    string storeId
    string name
    string content
    string image
    int    price
    int    discountPrice
    int    discountRate
    datetime discountStartTime
    datetime discountEndTime
    int    sales
    datetime createdAt
    datetime updatedAt
    string categoryId
  }
  Category {
    string id
    string name
  }
  Stock {
    string id
    string productId
    string sizeId
    int    quantity
  }
  StockSize {
    string id
    string name
  }
  Order {
    string id
    string userId
    string storeId
    string recipientName
    string recipientPhone
    string address
    int    subtotal
    int    totalQuantity
    int    usePoint
    int    totalPrice
    string status
    datetime createdAt
    datetime updatedAt
  }
  Payment {
    string id
    string orderId
    int    price
    string status
    datetime createdAt
  }
  OrderItem {
    string id
    string orderId
    string productId
    int    quantity
    int    price
  }
  Notification {
    string id
    string userId
    string type
    string title
    string message
    string productId
    string inquiryId
    string orderId
    string storeId
    boolean isRead
    datetime readAt
    datetime createdAt
    datetime updatedAt
  }
  Review {
    string id
    string content
    int    rating
    datetime createdAt
    datetime updatedAt
    string userId
    string productId
  }
  Inquiry {
    string id
    string title
    string content
    string status
    boolean isSecret
    datetime createdAt
    datetime updatedAt
    string userId
    string productId
  }
  Answer {
    string id
    string content
    datetime createdAt
    datetime updatedAt
    string userId
    string inquiryId
  }
  User ||--o{ Session : has
  User o|--|| Store   : owns
  User ||--o{ FavoriteStore : favorites
  User o|--|| Cart    : has
  User ||--o{ Order   : places
  User ||--o{ Review  : writes
  User ||--o{ Inquiry : asks
  User ||--o{ Answer  : answers
  User ||--o{ PointTransaction : pointLogs
  User ||--o{ Notification : receives
  Store ||--o{ FavoriteStore : liked_by
  Store ||--o{ Product : lists
  Store ||--o{ Order   : receives
  Store ||--o{ Notification : notifies
  Cart ||--o{ CartItem : contains
  CartItem }o--|| Product   : for_product
  CartItem }o--|| StockSize : with_size
  Product ||--o{ Stock    : has
  Product }o--|| Category : in_category
  Product ||--o{ Review   : reviewed_by
  Product ||--o{ Inquiry  : asked_about
  Product ||--o{ CartItem : in_carts
  Product ||--o{ OrderItem: ordered_in
  Product ||--o{ Notification : notifies
  Stock }o--|| StockSize : size
  Stock }o--|| Product   : of_product
  Order ||--o{ OrderItem : includes
  Order ||--o| Payment   : payment
  Order ||--o{ Notification : notifies
  Order ||--o{ PointTransaction : pointLogs
  Review }o--|| Product : about
  Review }o--|| User    : by
  Inquiry }o--|| Product : about
  Inquiry }o--|| User    : by
  Answer  }o--|| Inquiry : replies_to
  Answer  }o--|| User    : by
  Notification }o--|| Product : opt_ref
  Notification }o--|| Inquiry : opt_ref
  Notification }o--|| Order   : opt_ref
  Notification }o--|| Store   : opt_ref
```