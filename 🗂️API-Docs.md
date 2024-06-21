# 📋 Route Planning

## 🌍 Base URL
All routes begin with: `/api/...`

---

## ❤️ Favorites

### 🔍 Get User Favorites
- **GET** `/favorites/current`
  - Authentication Required: Yes
  - Retrieves all favorites of the authenticated user.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "favorites": [ { "id": 1, "product_id": 123, "product_type_id": 456, ... }, { "id": 2, "product_id": 789, "product_type_id": 1011, ... }, ... ] }
    ```

### 🗑️ Delete a Favorite
- **DELETE** `/favorites/<favorite_id>`
  - Authentication Required: Yes
  - Parameters:
    - `favorite_id` (integer) - ID of the favorite to delete
  - Deletes a favorite by its ID.
  - Success Status Code: 200 OK
  - Error (Favorite Not Found) Status Code: 404 Not Found
    ```json
    { "error": "Favorite not found" }
    ```
  - Error (Unauthorized) Status Code: 401 Unauthorized
    ```json
    { "error": "You are not authorized to delete this fav" }
    ```

---

## 📦 Order Items

### 🔍 Get All Order Items for an Order
- **GET** `/orders/<int:order_id>/order_items/`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to retrieve order items for
  - Retrieves all order items for a specific order.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "order_items": [ { "id": 1, "order_id": 123, "product_id": 456, "product_type_id": 789, "price": 20.0, "quantity": 2, "total_price": 40.0, "color": "Red", "size": "M", "image": "image_url.jpg", "name": "Product Name" } ] }
    ```

### ➕ Add an Item to an Order
- **POST** `/orders/<int:order_id>/order_items/`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to add an item to
  - Request Body:
    ```json
    { "product_id": 456, "product_type_id": 789, "price": 20.0, "quantity": 2, "total_price": 40.0, "color": "Red", "size": "M", "image": "image_url.jpg", "name": "Product Name" }
    ```
  - Adds a new item to the specified order.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 3, "order_id": 123, "product_id": 456, "product_type_id": 789, "price": 20.0, "quantity": 2, "total_price": 40.0, "color": "Red", "size": "M", "image": "image_url.jpg", "name": "Product Name" }
    ```

### 📝 Edit an Order Item
- **PUT** `/orders/<int:order_id>/order_items/<int:order_item_id>`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order
    - `order_item_id` (int) - ID of the order item to edit
  - Request Body:
    ```json
    { "quantity": 3, "total_price": 60.0 }
    ```
  - Edits an existing order item.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 1, "order_id": 123, "product_id": 456, "product_type_id": 789, "price": 20.0, "quantity": 3, "total_price": 60.0, "color": "Red", "size": "M", "image": "image_url.jpg", "name": "Product Name" }
    ```

### 🗑️ Delete an Order Item
- **DELETE** `/orders/<int:order_id>/order_items/<int:order_item_id>`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order
    - `order_item_id` (int) - ID of the order item to delete
  - Deletes an existing order item.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "message": "Your item has been removed from your order." }
    ```

---

## 🛒 Orders

### 🔍 Get All Orders
- **GET** `/orders/`
  - Authentication Required: No
  - Retrieves all orders.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "orders": [ { "id": 1, "status": "pending", "user_id": 123, "created_at": "2023-09-20 15:30:00", "updated_at": "2023-09-20 15:30:00" }, { "id": 2, "status": "paid", "user_id": 456, "created_at": "2023-09-21 10:45:00", "updated_at": "2023-09-21 10:45:00" } ] }
    ```

### 🔍 Get User's Current Order
- **GET** `/orders/current/pending`
  - Authentication Required: Yes
  - Retrieves the current order for the authenticated user.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 1, "status": "pending", "user_id": 123, "created_at": "2023-09-20 15:30:00", "updated_at": "2023-09-20 15:30:00" }
    ```

### 🔍 Get All User's Orders
- **GET** `/orders/current`
  - Authentication Required: Yes
  - Retrieves all orders for the authenticated user.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "user_orders": [ { "id": 1, "status": "pending", "user_id": 123, "created_at": "2023-09-20 15:30:00", "updated_at": "2023-09-20 15:30:00" }, { "id": 2, "status": "paid", "user_id": 123, "created_at": "2023-09-21 10:45:00", "updated_at": "2023-09-21 10:45:00" } ] }
    ```

### ➕ Create New Order
- **POST** `/orders/`
  - Authentication Required: Yes
  - Request Body:
    ```json
    { "status": "pending" }
    ```
  - Creates a new order.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 3, "status": "pending", "user_id": 123, "created_at": "2023-09-22 09:15:00", "updated_at": "2023-09-22 09:15:00" }
    ```

### 📦 Place Order
- **PUT** `/orders/<int:order_id>/shipping`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to be placed
  - Updates the status of an order to "paid," indicating the order has been placed.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 1, "status": "paid", "user_id": 123, "created_at": "2023-09-20 15:30:00", "updated_at": "2023-09-22 10:00:00" }
    ```

### 📝 Edit an Order
- **PUT** `/orders/<int:order_id>`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to edit
  - Request Body (examples):
    ```json
    { "add": 10.0 }
    { "delete": 5.0 }
    { "minus": 3.0 }
    { "total_price": 50.0 }
    ```
  - Edits an existing order by adding, deleting, or modifying the total price.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 1, "status": "pending", "user_id": 123, "created_at": "2023-09-20 15:30:00", "updated_at": "2023-09-22 10:30:00" }
    ```

### 🗑️ Delete an Order
- **DELETE** `/orders/<int:order_id>`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to delete
  - Deletes an existing order.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "message": "Order deleted successfully" }
    ```

---

## 🏷️ Product

### 🔍 Get All Products
- **GET** `/products/`
  - Authentication Required: No
  - Retrieves all products.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "products": [ { "id": 1, "name": "Product Name", "description": "Product description.", "price": 20.0, "category_id": 123, "image": "image_url.jpg" } ] }
    ```

### ➕ Create New Product
- **POST** `/products/`
  - Authentication Required: Yes
  - Request Body:
    ```json
    { "name": "Product Name", "description": "Product description.", "price": 20.0, "category_id": 123, "image": "image_url.jpg" }
    ```
  - Creates a new product.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 2, "name": "Product Name", "description": "Product description.", "price": 20.0, "category_id": 123, "image": "image_url.jpg" }
    ```

### 📝 Edit a Product
- **PUT** `/products/<int:product_id>`
  - Authentication Required: Yes
  - Parameters:
    - `product_id` (int) - ID of the product to edit
  - Request Body:
    ```json
    { "name": "Updated Product Name", "description": "Updated product description.", "price": 25.0, "category_id": 456, "image": "updated_image_url.jpg" }
    ```
  - Edits an existing product.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 2, "name": "Updated Product Name", "description": "Updated product description.", "price": 25.0, "category_id": 456, "image": "updated_image_url.jpg" }
    ```

### 🗑️ Delete a Product
- **DELETE** `/products/<int:product_id>`
  - Authentication Required: Yes
  - Parameters:
    - `product_id` (int) - ID of the product to delete
  - Deletes an existing product.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "message": "Product deleted successfully" }
    ```

---

## 📦 Order Details

### 🔍 Get All Order Details
- **GET** `/orders/<int:order_id>/details/`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order to retrieve details for
  - Retrieves all order details for a specific order.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "order_details": [ { "id": 1, "order_id": 123, "product_id": 456, "product_type_id": 789, "price": 20.0, "quantity": 2, "total_price": 40.0, "color": "Red", "size": "M", "image": "image_url.jpg", "name": "Product Name" } ] }
    ```

### 🗑️ Delete an Order Detail
- **DELETE** `/orders/<int:order_id>/details/<int:order_detail_id>`
  - Authentication Required: Yes
  - Parameters:
    - `order_id` (int) - ID of the order
    - `order_detail_id` (int) - ID of the order detail to delete
  - Deletes an existing order detail.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "message": "Order detail deleted successfully" }
    ```

---

## 🛍️ Categories

### 🔍 Get All Categories
- **GET** `/categories/`
  - Authentication Required: No
  - Retrieves all categories.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "categories": [ { "id": 1, "name": "Category Name", "description": "Category description." } ] }
    ```

### ➕ Create New Category
- **POST** `/categories/`
  - Authentication Required: Yes
  - Request Body:
    ```json
    { "name": "Category Name", "description": "Category description." }
    ```
  - Creates a new category.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 2, "name": "Category Name", "description": "Category description." }
    ```

### 📝 Edit a Category
- **PUT** `/categories/<int:category_id>`
  - Authentication Required: Yes
  - Parameters:
    - `category_id` (int) - ID of the category to edit
  - Request Body:
    ```json
    { "name": "Updated Category Name", "description": "Updated category description." }
    ```
  - Edits an existing category.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "id": 2, "name": "Updated Category Name", "description": "Updated category description." }
    ```

### 🗑️ Delete a Category
- **DELETE** `/categories/<int:category_id>`
  - Authentication Required: Yes
  - Parameters:
    - `category_id` (int) - ID of the category to delete
  - Deletes an existing category.
  - Success Status Code: 200 OK
  - Response:
    ```json
    { "message": "Category deleted successfully" }
    ```

---