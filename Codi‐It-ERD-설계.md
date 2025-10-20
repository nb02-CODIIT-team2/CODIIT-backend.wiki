---
config:
  layout: dagre
---
erDiagram
%%{ init: { 'themeVariables': { 'fontSize': '100px'}} }%%
    User {
      string id PK
      string name
      string email UK
      string passwordHash
      string type "UserType (BUYER/SELLER)"
      string image
      int    points "default 0"
      string gradeLevel "GradeLevel (GREEN/ORANGE/RED/BLACK/VIP)"
      datetime createdAt
      datetime updatedAt
      datetime deletedAt
    }
    Session {
      string id PK
      string userId FK
      string refreshToken UK
      datetime expiresAt
      datetime createdAt
    }
    PointTransaction {
      string id PK
      string userId FK
      int    delta
      string reason
      string orderId FK
      datetime createdAt
    }
    Store {
      string id PK
      string name
      string address
      string detailAddress
      string phoneNumber
      string content
      string image
      datetime createdAt
      datetime updatedAt
      string sellerId FK,UK
    }
    FavoriteStore {
      string id PK
      string storeId FK
      string userId FK
      datetime createdAt
      "UK(userId, storeId)"
    }
    Cart {
      string id PK
      string buyerId FK,UK
      int    quantity "default 0"
      datetime createdAt
      datetime updatedAt
    }
    CartItem {
      string id PK
      string cartId FK
      string productId FK
      string sizeId FK
      int    quantity
      datetime createdAt
      datetime updatedAt
      "UK(cartId, productId, sizeId)"
    }
    Product {
      string id PK
      string storeId FK
      string name
      string content
      string image
      int    price
      int    discountPrice
      int    discountRate
      datetime discountStartTime
      datetime discountEndTime
      int    sales "default 0"
      datetime createdAt
      datetime updatedAt
      string categoryId FK
    }
    Category {
      string id PK
      string name "CategoryType (TOP/BOTTOM/DRESS/OUTER/SKIRT/SHOES/ACC)"
    }
    Stock {
      string id PK
      string productId FK
      string sizeId FK
      int    quantity
    }
    StockSize {
      string id PK
      string name
    }
    "Order" {
      string id PK
      string userId FK
      string storeId FK
      int    totalPrice
      string status "OrderStatus (COMPLETEDPAYMENT/CANCELED/PROCESSING/SHIPPED)"
      datetime createdAt
      datetime updatedAt
    }
    OrderItem {
      string id PK
      string orderId FK
      string productId FK
      int    quantity
      int    price
    }
    Notification {
      string id PK
      string userId FK
      string type "NotificationType (ORDER_UPDATE/PROMOTION/SYSTEM_ALERT)"
      string message
      boolean isRead "default false"
      datetime createdAt
    }
    Review {
      string id PK
      string content
      int    rating
      datetime createdAt
      datetime updatedAt
      string userId FK
      string productId FK
    }
    Inquiry {
      string id PK
      string title
      string content
      string status "AnswerStatus (WaitingAnswer/CompletedAnswer)"
      boolean isSecret "default false"
      datetime createdAt
      datetime updatedAt
      string userId FK
      string productId FK
    }
    Answer {
      string id PK
      string content
      datetime createdAt
      datetime updatedAt
      string userId FK
      string inquiryId FK
    }
    User ||--o{ Session : "has"
    User ||--o| Store : "owns (SELLER)"
    User ||--o{ FavoriteStore : "favorites"
    User ||--o{ Notification : "receives"
    User ||--o| Cart : "owns"
    User ||--o{ "Order" : "places"
    User ||--o{ Review : "writes"
    User ||--o{ Inquiry : "asks"
    User ||--o{ Answer : "answers"
    User ||--o{ PointTransaction : "points logs"
    Store ||--o{ FavoriteStore : "is favored"
    Store ||--o{ Product : "lists"
    Store ||--o{ "Order" : "receives"
    Cart ||--o{ CartItem : "contains"
    CartItem }o--|| Product : "for"
    CartItem }o--|| StockSize : "size"
    Product ||--o{ Stock : "has"
    Product }o--|| Category : "in"
    Product ||--o{ Review : "reviews"
    Product ||--o{ Inquiry : "inquiries"
    Product ||--o{ OrderItem : "ordered"
    Product ||--o{ CartItem : "in carts"
    Stock }o--|| StockSize : "size of"
    Stock }o--|| Product : "of"
    "Order" ||--o{ OrderItem : "has items"
    "Order" ||--o{ PointTransaction : "point logs"
    Inquiry ||--o{ Answer : "replies"
