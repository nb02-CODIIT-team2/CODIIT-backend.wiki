```mermaid
erDiagram

  User ||--o| Store : "owns (1 ↔ 0..1)"
  User ||--o{ Session : "has"
  User ||--o{ FavoriteStore : "favorites"
  User ||--o| Cart : "has (1 ↔ 0..1)"
  User ||--o{ Order : "places"
  User ||--o{ Review : "writes"
  User ||--o{ Inquiry : "asks"
  User ||--o{ Answer : "answers"
  User ||--o{ PointTransaction : "point logs"
  User ||--o{ Notification : "receives"

  Store ||--o{ FavoriteStore : "by users"
  Store ||--o{ Product : "has"
  Store ||--o{ Order : "gets"
  Store ||--o{ Notification : "has"

  Cart ||--o{ CartItem : "contains"
  CartItem }o--|| Product : "for"
  CartItem }o--|| StockSize : "size"

  Product ||--o{ Stock : "has"
  Product }o--|| Category : "belongs to"
  Product ||--o{ Review : "has"
  Product ||--o{ Inquiry : "has"
  Product ||--o{ CartItem : "in carts"
  Product ||--o{ OrderItem : "in orders"
  Product ||--o{ Notification : "notifies"

  Stock }o--|| Product : "of"
  Stock }o--|| StockSize : "size"

  Order }o--|| User : "by"
  Order }o--|| Store : "from"
  Order ||--o{ OrderItem : "includes"
  Order ||--o{ PointTransaction : "point logs"
  Order ||--o| Payment : "has (1 ↔ 0..1)"
  Order ||--o{ Notification : "notifies"

  Payment }o--|| Order : "for"

  Notification }o--|| User : "to"
  Notification }o--|| Product : "about"
  Notification }o--|| Inquiry : "about"
  Notification }o--|| Order : "about"
  Notification }o--|| Store : "about"

  Review }o--|| User : "by"
  Review }o--|| Product : "for"

  Inquiry }o--|| User : "by"
  Inquiry }o--|| Product : "for"
  Inquiry ||--o| Answer : "has (1 ↔ 0..1)"
  Inquiry ||--o{ Notification : "notifies"

  Answer }o--|| User : "by"
  Answer }o--|| Inquiry : "to"

  PointTransaction }o--|| User : "for"
  PointTransaction }o--|| Order : "refers"

  FavoriteStore }o--|| User : "user"
  FavoriteStore }o--|| Store : "store"

  Category ||--o{ Product : "has"

  StockSize ||--o{ Stock : "has"
  StockSize ||--o{ CartItem : "used by"

  User {
    String id PK
    String email UNIQUE
    String passwordHash
    String type  "UserType enum"
    Int    points
    String gradeLevel "GradeLevel enum"
    DateTime createdAt
    DateTime updatedAt
    DateTime deletedAt
  }

  Session {
    String id PK
    String userId FK
    String refreshToken UNIQUE
    DateTime expiresAt
    DateTime createdAt
  }

  Store {
    String id PK
    String sellerId UNIQUE FK
    String name
    String address
    String phoneNumber
    DateTime createdAt
    DateTime updatedAt
  }

  FavoriteStore {
    String id PK
    String userId FK
    String storeId FK
    DateTime createdAt
    "UNIQUE(userId,storeId)"
  }

  Cart {
    String id PK
    String buyerId UNIQUE FK
    Int quantity
    DateTime createdAt
    DateTime updatedAt
  }

  CartItem {
    String id PK
    String cartId FK
    String productId FK
    String sizeId FK
    Int quantity
    DateTime createdAt
    DateTime updatedAt
    "UNIQUE(cartId,productId,sizeId)"
  }

  Product {
    String id PK
    String storeId FK
    String categoryId FK
    String name
    Int price
    Int discountPrice
    Int discountRate
    DateTime discountStartTime
    DateTime discountEndTime
    Int sales
    DateTime createdAt
    DateTime updatedAt
  }

  Category {
    String id PK
    String name UNIQUE "CategoryType enum"
  }

  Stock {
    String id PK
    String productId FK
    String sizeId FK
    Int quantity
  }

  StockSize {
    String id PK
    String name
  }

  Order {
    String id PK
    String userId FK
    String storeId FK
    Int subtotal
    Int totalQuantity
    Int usePoint
    Int totalPrice
    String status "OrderStatus enum"
    DateTime createdAt
    DateTime updatedAt
  }

  Payment {
    String id PK
    String orderId UNIQUE FK
    Int price
    String status "PaymentStatus enum"
    DateTime createdAt
  }

  OrderItem {
    String id PK
    String orderId FK
    String productId FK
    Int quantity
    Int price
  }

  Notification {
    String id PK
    String userId FK
    String type "NotificationType enum"
    String productId FK
    String inquiryId FK
    String orderId FK
    String storeId FK
    Boolean isRead
    DateTime readAt
    DateTime createdAt
    DateTime updatedAt
    "UNIQUE(userId,type,productId,inquiryId,orderId,storeId)"
  }

  Review {
    String id PK
    String userId FK
    String productId FK
    Int rating
    DateTime createdAt
    DateTime updatedAt
  }

  Inquiry {
    String id PK
    String userId FK
    String productId FK
    String status "AnswerStatus enum"
    Boolean isSecret
    DateTime createdAt
    DateTime updatedAt
  }

  Answer {
    String id PK
    String userId FK
    String inquiryId UNIQUE FK
    DateTime createdAt
    DateTime updatedAt
  }

  PointTransaction {
    String id PK
    String userId FK
    String orderId FK
    Int delta
    String reason
    DateTime createdAt
  }
```