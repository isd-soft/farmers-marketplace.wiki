![database](https://github.com/user-attachments/assets/2dfb1b0a-f16a-43f4-b10b-b7ae16d2ac07)

#### **1. Users Table**
- **Purpose**: Stores information about the users of the application, including both customers and farmers.
- **Key Fields**:
  - `id`: Unique identifier for each user.
  - `enabled`: Indicates whether the user’s account is active.
  - `first_name`, `last_name`: User’s name.
  - `email`: Unique email address for login.
  - `phone_number`: User’s contact number.
  - `description`: Profile description (useful for farmers).
  - `address`: User’s physical address.
  - `password`: Encrypted password for authentication.
  - `rating`, `review_count`: Average rating and number of reviews (useful for farmers).
  - `free_delivery_from`: Minimum purchase amount for free delivery (useful for farmers).
  - `created_date`: Timestamp for when the account was created.

#### **2. Categories Table**
- **Purpose**: Defines product categories (e.g., fruits, vegetables).
- **Key Fields**:
  - `id`: Unique identifier for each category.
  - `title`: Name of the category.

#### **3. Roles Table**
- **Purpose**: Defines user roles (e.g., customer, farmer, admin).
- **Key Fields**:
  - `id`: Unique identifier for each role.
  - `role`: Name of the role.

#### **4. User_Role Table**
- **Purpose**: Associates users with their roles.
- **Key Fields**:
  - `user_id`: Foreign key referencing the `users` table.
  - `role_id`: Foreign key referencing the `roles` table.

#### **5. Products Table**
- **Purpose**: Stores details about products listed by farmers.
- **Key Fields**:
  - `id`: Unique identifier for each product.
  - `title`, `description`: Basic details about the product.
  - `unit_type`: Unit of measurement (e.g., kg, liter).
  - `price_per_unit`: Price of the product per unit.
  - `discount_percent`: Any discount applied to the product.
  - `quantity`: Stock availability.
  - `category_id`: Foreign key referencing the `categories` table.
  - `user_id`: Foreign key referencing the farmer in the `users` table.
  - `rating`, `review_count`: Product ratings and number of reviews.
  - `created_date`: Timestamp when the product was added.

#### **6. Farmer_Reviews Table**
- **Purpose**: Stores reviews left by customers for farmers.
- **Key Fields**:
  - `id`: Unique identifier for each review.
  - `content`: Review content.
  - `rating`: Rating given to the farmer.
  - `creator_id`: Foreign key referencing the customer in the `users` table.
  - `farmer_id`: Foreign key referencing the farmer in the `users` table.
  - `created_date`: Timestamp when the review was created.

#### **7. Product_Reviews Table**
- **Purpose**: Stores reviews left by customers for products.
- **Key Fields**:
  - `id`: Unique identifier for each review.
  - `content`: Review content.
  - `rating`: Rating given to the product.
  - `creator_id`: Foreign key referencing the customer in the `users` table.
  - `product_id`: Foreign key referencing the `products` table.
  - `created_date`: Timestamp when the review was created.

#### **8. Orders Table**
- **Purpose**: Stores details about customer orders.
- **Key Fields**:
  - `id`: Unique identifier for each order.
  - `order_status`: Current status of the order (e.g., pending, completed).
  - `customer_id`: Foreign key referencing the `users` table.
  - `farmer_id`: Foreign key referencing the farmer in the `users` table.
  - `delivery_type_id`: Foreign key referencing delivery options.
  - `total_items_price`: Total cost of items.
  - `total_delivery_price`: Delivery cost.
  - `total_price`: Overall total cost.
  - `created_date`: Timestamp when the order was created.

#### **9. Items_In_Order Table**
- **Purpose**: Tracks products included in each order.
- **Key Fields**:
  - `id`: Unique identifier.
  - `order_id`: Foreign key referencing the `orders` table.
  - `product_id`: Foreign key referencing the `products` table.
  - `price_per_unit`: Price of the product at the time of the order.
  - `quantity`: Quantity purchased.

#### **10. Items_In_Cart Table**
- **Purpose**: Temporarily stores products in customers’ carts before purchase.
- **Key Fields**:
  - `id`: Unique identifier.
  - `user_id`: Foreign key referencing the `users` table.
  - `product_id`: Foreign key referencing the `products` table.
  - `quantity`: Quantity added to the cart.

#### **11. Delivery_Type_Farmer Table**
- **Purpose**: Stores delivery options and prices set by farmers.
- **Key Fields**:
  - `id`: Unique identifier.
  - `price`: Delivery price.
  - `type`: Type of delivery (e.g., courier, pickup).
  - `farmer_id`: Foreign key referencing the farmer in the `users` table.

#### **12. Messages Table**
- **Purpose**: Stores messages in customer-farmer conversations.
- **Key Fields**:
  - `id`: Unique identifier.
  - `conversation_id`: Foreign key referencing the `conversations` table.
  - `sender_id`: Foreign key referencing the sender in the `users` table.
  - `content`: Message content.
  - `sent_at`: Timestamp when the message was sent.

#### **13. Conversations Table**
- **Purpose**: Tracks customer-farmer conversations.
- **Key Fields**:
  - `id`: Unique identifier.
  - `customer_id`: Foreign key referencing the customer in the `users` table.
  - `farmer_id`: Foreign key referencing the farmer in the `users` table.
  - `created_at`: Timestamp when the conversation started.

#### **14. Images Table**
- **Purpose**: Stores images for products.
- **Key Fields**:
  - `id`: Unique identifier.
  - `bytes`: Image file in binary format.
  - `product_id`: Foreign key referencing the `products` table.

#### **15. Wishlist Table**
- **Purpose**: Tracks products that customers wish to purchase later.
- **Key Fields**:
  - `id`: Unique identifier.
  - `user_id`: Foreign key referencing the `users` table.
  - `product_id`: Foreign key referencing the `products` table.

#### **16. Planned_Orders Table**
- **Purpose**: Allows customers to plan future orders for specific products.
- **Key Fields**:
  - `id`: Unique identifier.
  - `customer_id`: Foreign key referencing the `users` table.
  - `product_id`: Foreign key referencing the `products` table.
  - `delivery_type_id`: Foreign key referencing delivery options.
  - `quantity`: Number of units planned.
  - `day_of_week`, `time`: When the order should be placed.
  - `active`: Indicates if the planned order is active.
  - `created_date`: Timestamp when the planned order was created.

#### **17. Verification_Tokens Table**
- **Purpose**: Stores tokens for verifying user accounts.
- **Key Fields**:
  - `id`: Unique identifier.
  - `token`: Token string.
  - `user_id`: Foreign key referencing the `users` table.
  - `expiry_date`: Token expiration timestamp.

#### **18. Refresh_Tokens Table**
- **Purpose**: Stores tokens for maintaining user sessions.
- **Key Fields**:
  - `id`: Unique identifier.
  - `token`: Token string.
  - `user_id`: Foreign key referencing the `users` table.

#### **19. Flyway_Schema_History Table**
- **Purpose**: Tracks database migrations using Flyway.
- **Key Fields**:
  - `version`: Version of the migration.
  - `description`: Description of the migration.
  - `type`: Type of migration (e.g., SQL).
  - `script`: Script name.
  - `checksum`: Validation checksum.
  - `installed_by`: User who installed the migration.
  - `installed_on`: Timestamp when the migration was applied.
  - `success`: Indicates whether the migration succeeded.