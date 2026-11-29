
# Sprint 1: System Architecture & Scope Definition
 
**Project:** FreshBasket — Online Grocery Platform
**Course:** E-Commerce (SDLC Project)
**Sprint:** 1 of 6
 
---
 
## Section 1: Target Audience & Market Focus
 
**Primary Persona:**
Working professionals, university students, and young families aged 22–45 living in Pakistan's mid-sized cities (for example Hyderabad and Jamshoro). They have limited time for weekly shopping, are comfortable using a phone or laptop, and want everyday groceries delivered to their door without visiting a market.
 
**Core Pain Point:**
Weekly grocery shopping means travelling to a market or store, comparing prices by hand, and sometimes discovering on arrival that an item is out of stock. Small neighbourhood shops rarely publish prices or stock online, so shoppers cannot plan a purchase in advance. FreshBasket lets a shopper browse groceries by aisle, see current price and availability for each item, and place one order for home delivery.
 
**Domain Scope:**
Food Services — online grocery retail covering fresh produce, dairy and eggs, pantry staples, beverages, and packaged snacks.
 
**Out of scope for the MVP:** restaurant food delivery, meal kits, subscription boxes, expiry-date tracking for perishables, delivery routing, and online card payments.
 
---
 
## Section 2: MVP Feature Scope
 
| Category | Feature Name | Description | Priority |
|---|---|---|---|
| Authentication | User Registration & Authentication | Password hashing (bcrypt) and token-based authentication using Laravel Sanctum. | High (MVP) |
| Catalog | Product List & Search | Browse groceries by aisle (category) with filtering and keyword search by product name. | High (MVP) |
| Cart | Cart Management | Persistent cart per user: add items, change quantities, remove items. | High (MVP) |
| Checkout | Order Processing | Delivery address capture, mock payment or Cash on Delivery, and creation of an order with its line items. | High (MVP) |
| Admin | Inventory Control | Administrative CRUD operations for products, prices, and stock levels. | Medium |
 
---
 
## Section 3: Tech Stack Selection & Justification
 
**Frontend Framework: React (Vite)**
Justification: A grocery session is cart-heavy and interactive — adding items, changing quantities, and filtering aisles — which suits React's component-state model better than server-rendered Blade templates. Vite produces a static build that low-cost shared hosting can serve directly, avoiding the Node.js runtime that a server-rendered framework such as Next.js would require.
 
**Backend Infrastructure: Laravel (PHP)**
Justification: Laravel includes authentication (Sanctum), request validation, ORM-based migrations, and queue support out of the box, which fits a solo semester timeline better than assembling the same pieces by hand in Express. It also runs on inexpensive PHP hosting, whereas Django or Spring Boot generally need a VPS or container-based deployment.
 
**Database Management System: MySQL**
Justification: Checkout must create an order and reduce stock together or not at all, so a relational engine with ACID transactions is a better fit than a document store such as MongoDB. MySQL is chosen over PostgreSQL mainly because most shared hosting plans provide it, and nothing in this schema needs PostgreSQL-only features.
 
**Caching & Asynchronous Processing (Optional): Laravel file/database cache and queue drivers**
Justification: The category list and product listing pages change rarely, so they can be cached with Laravel's built-in file cache. Order-confirmation messages can be pushed through the database queue driver. Redis would scale better, but it adds a service to host and is not needed at MVP size.
 
---
 
## Section 4: Entity-Relationship Diagram (ERD)
 
**Cardinality summary:**
- One `USER` places many `ORDERS` (1:N)
- One `USER` owns exactly one `CART` (1:1)
- One `CART` contains many `CART_ITEMS` (1:N)
- One `PRODUCT` can appear in many `CART_ITEMS` (1:N)
- One `ORDER` contains one or more `ORDER_ITEMS` (1:N, minimum 1)
- One `PRODUCT` can appear in many `ORDER_ITEMS` (1:N)
- One `CATEGORY` groups many `PRODUCTS` (1:N)
```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--|| CART : owns
    CART ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : added_as
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : ordered_in
    CATEGORIES ||--o{ PRODUCTS : groups
 
    USERS {
        INT id PK
        VARCHAR(255) email
        VARCHAR(255) password_hash
        VARCHAR(150) full_name
        VARCHAR(20) phone
        TIMESTAMP created_at
    }
 
    CATEGORIES {
        INT id PK
        VARCHAR(100) name
        VARCHAR(100) slug
    }
 
    PRODUCTS {
        INT id PK
        INT category_id FK
        VARCHAR(180) name
        TEXT description
        DECIMAL price
        VARCHAR(20) unit
        INT stock_quantity
        TIMESTAMP created_at
    }
 
    CART {
        INT id PK
        INT user_id FK
        TIMESTAMP updated_at
    }
 
    CART_ITEMS {
        INT id PK
        INT cart_id FK
        INT product_id FK
        INT quantity
    }
 
    ORDERS {
        INT id PK
        INT user_id FK
        DECIMAL total_amount
        VARCHAR(30) status
        VARCHAR(30) payment_method
        TEXT delivery_address
        TIMESTAMP created_at
    }
 
    ORDER_ITEMS {
        INT id PK
        INT order_id FK
        INT product_id FK
        INT quantity
        DECIMAL unit_price
    }
```
 
**Key constraints and data-type notes:**
- Money columns (`price`, `total_amount`, `unit_price`) are `DECIMAL(10,2)`, never floating point.
- `stock_quantity` and all `quantity` columns are unsigned integers and must not be negative.
- `users.email` is `UNIQUE`; `categories.slug` is `UNIQUE`.
- `cart.user_id` is `UNIQUE`, which enforces the 1:1 cart-per-user relationship.
- `(cart_id, product_id)` is `UNIQUE` in `cart_items`, so a product appears once per cart and `quantity` handles multiples.
- `products.unit` describes how the item is sold (for example `kg`, `litre`, `pack`, `dozen`).
- `order_items.unit_price` stores the price at the time of purchase, so past orders stay accurate if the product price changes later.
- `status` on `orders` is limited at the application layer to `pending`, `confirmed`, `out_for_delivery`, `delivered`, or `cancelled`.
**Foreign-key delete/update policies:**
 
| Foreign key | On delete | On update |
|---|---|---|
| `products.category_id` → `categories.id` | RESTRICT | CASCADE |
| `cart.user_id` → `users.id` | CASCADE | CASCADE |
| `cart_items.cart_id` → `cart.id` | CASCADE | CASCADE |
| `cart_items.product_id` → `products.id` | CASCADE | CASCADE |
| `orders.user_id` → `users.id` | RESTRICT | CASCADE |
| `order_items.order_id` → `orders.id` | CASCADE | CASCADE |
| `order_items.product_id` → `products.id` | RESTRICT | CASCADE |
 
**Normalization:** the schema is in third normal form. Order line items live in their own table instead of repeating inside `orders`, and category details are stored once in `categories`.
 
