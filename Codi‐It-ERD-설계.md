```mermaid
erDiagram

  User ||--o| Store : owns
  User ||--o{ Session : has
  User ||--o{ FavoriteStore : favorites
  User ||--o| Cart : has
  User ||--o{ Order : places
  User ||--o{ Review : writes
  User ||--o{ Inquiry : asks
  User ||--o{ Answer : answers
  User ||--o{ PointTransaction : point_logs
  User ||--o{ Notification : receives

  Store ||--o{ FavoriteStore : by_users
  Store ||--o{ Product : has
  Store ||--o{ Order : gets
  Store ||--o{ Notification : has

  Cart ||--o{ CartItem : contains
  CartItem }o--|| Product : for
  CartItem }o--|| StockSize : size

  Product ||--o{ Stock : has
  Product }o--|| Category : belongs_to
  Product ||--o{ Review : has
  Product ||--o{ Inquiry : has
  Product ||--o{ CartItem : in_carts
  Product ||--o{ OrderItem : in_orders
  Product ||--o{ Notification : notifies

  Stock }o--|| Product : of
  Stock }o--|| StockSize : size

  Order }o--|| User : by
  Order }o--|| Store : from
  Order ||--o{ OrderItem : includes
  Order ||--o{ PointTransaction : point_logs
  Order ||--o| Payment : has
  Order ||--o{ Notification : notifies

  Payment }o--|| Order : for

  Notification }o--|| User : to
  Notification }o--|| Product : about
  Notification }o--|| Inquiry : about
  Notification }o--|| Order : about
  Notification }o--|| Store : about

  Review }o--|| User : by
  Review }o--|| Product : for

  Inquiry }o--|| User : by
  Inquiry }o--|| Product : for
  Inquiry ||--o| Answer : has
  Inquiry ||--o{ Notification : notifies

  Answer }o--|| User : by
  Answer }o--|| Inquiry : to

  PointTransaction }o--|| User : for
  PointTransaction }o--|| Order : refers

  FavoriteStore }o--|| User : user
  FavoriteStore }o--|| Store : store

  Category ||--o{ Product : has

  StockSize ||--o{ Stock : has
  StockSize ||--o{ CartItem : used_by

  User {
    string id PK
    string email
    string passwordHash
    string type
    int    points
    string gradeLevel
    date   createdAt
    date   updatedAt
    date   deletedAt
  }

  Session {
    string id PK
    string userId FK
    string refreshToken
    date   expiresAt
    date   createdAt
  }

  Store {
    string id PK
    string sellerId FK
    string name
    string address
    string phoneNumber
    date   createdAt
    date   updatedAt
  }

  FavoriteStore {
    string id PK
    string userId FK
    string storeId FK
    date   createdAt
  }

  Cart {
    string id PK
    string buyerId FK
    int    quantity
    date   createdAt
    date   updatedAt
  }

  CartItem {
    string id PK
    string cartId FK
    string productId FK
    string sizeId FK
    int    quantity
    date   createdAt
    date   updatedAt
  }

  Product {
    string id PK
    string storeId FK
    string categoryId FK
    string name
    int    price
    int    discountPrice
    int    discountRate
    date   discountStartTime
    date   discountEndTime
    int    sales
    date   createdAt
    date   updatedAt
  }

  Category {
    string id PK
    string name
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

  Order {
    string id PK
    string userId FK
    string storeId FK
    int    subtotal
    int    totalQuantity
    int    usePoint
    int    totalPrice
    string status
    date   createdAt
    date   updatedAt
  }

  Payment {
    string id PK
    string orderId FK
    int    price
    string status
    date   createdAt
  }

  OrderItem {
    string id PK
    string orderId FK
    string productId FK
    int    quantity
    int    price
  }

  Notification {
    string  id PK
    string  userId FK
    string  type
    string  productId FK
    string  inquiryId FK
    string  orderId FK
    string  storeId FK
    boolean isRead
    date    readAt
    date    createdAt
    date    updatedAt
  }

  Review {
    string id PK
    string userId FK
    string productId FK
    int    rating
    date   createdAt
    date   updatedAt
  }

  Inquiry {
    string  id PK
    string  userId FK
    string  productId FK
    string  status
    boolean isSecret
    date    createdAt
    date    updatedAt
  }

  Answer {
    string id PK
    string userId FK
    string inquiryId FK
    date   createdAt
    date   updatedAt
  }

  PointTransaction {
    string id PK
    string userId FK
    string orderId FK
    int    delta
    string reason
    date   createdAt
  }
```
