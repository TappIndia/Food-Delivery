# 🍔 Food Delivery Database Schema

---

## 👤 users
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150) UNIQUE,
    phone VARCHAR(15),
    password VARCHAR(255),
    role_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (role_id) REFERENCES roles(id)
);
````

---

## 🧑‍💼 roles

```sql
CREATE TABLE roles (
    id INT PRIMARY KEY,
    name VARCHAR(50) -- customer, admin, delivery
);
```

---

## 📍 addresses

```sql
CREATE TABLE addresses (
    id INT PRIMARY KEY,
    user_id INT,
    address_line TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

---

## 🍽️ restaurants

```sql
CREATE TABLE restaurants (
    id INT PRIMARY KEY,
    name VARCHAR(150),
    owner_id INT,
    address TEXT,
    city VARCHAR(100),
    rating DECIMAL(2,1) DEFAULT 0,
    is_open TINYINT(1) DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (owner_id) REFERENCES users(id)
);
```

---

## 🍱 categories

```sql
CREATE TABLE categories (
    id INT PRIMARY KEY,
    restaurant_id INT,
    name VARCHAR(100),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(id) ON DELETE CASCADE
);
```

---

## 🍔 menu_items

```sql
CREATE TABLE menu_items (
    id INT PRIMARY KEY,
    restaurant_id INT,
    category_id INT,
    name VARCHAR(150),
    description TEXT,
    price DECIMAL(10,2),
    is_available TINYINT(1) DEFAULT 1,
    image VARCHAR(255),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(id),
    FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

---

## 🛒 cart

```sql
CREATE TABLE cart (
    id INT PRIMARY KEY,
    user_id INT,
    menu_item_id INT,
    quantity INT DEFAULT 1,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (menu_item_id) REFERENCES menu_items(id)
);
```

---

## 📦 orders

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    restaurant_id INT,
    address_id INT,
    status_id INT,
    total_amount DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(id),
    FOREIGN KEY (address_id) REFERENCES addresses(id),
    FOREIGN KEY (status_id) REFERENCES order_status(id)
);
```

---

## 📊 order_status

```sql
CREATE TABLE order_status (
    id INT PRIMARY KEY,
    name VARCHAR(50) -- pending, confirmed, preparing, delivered
);
```

---

## 📋 order_items

```sql
CREATE TABLE order_items (
    id INT PRIMARY KEY,
    order_id INT,
    menu_item_id INT,
    quantity INT,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (menu_item_id) REFERENCES menu_items(id)
);
```

---

## 💳 payments

```sql
CREATE TABLE payments (
    id INT PRIMARY KEY,
    order_id INT,
    payment_method_id INT,
    payment_status_id INT,
    transaction_id VARCHAR(255),
    paid_at TIMESTAMP NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (payment_method_id) REFERENCES payment_methods(id),
    FOREIGN KEY (payment_status_id) REFERENCES payment_status(id)
);
```

---

## 💰 payment_methods

```sql
CREATE TABLE payment_methods (
    id INT PRIMARY KEY,
    name VARCHAR(50) -- cod, upi, card, wallet
);
```

---

## 💲 payment_status

```sql
CREATE TABLE payment_status (
    id INT PRIMARY KEY,
    name VARCHAR(50) -- pending, completed, failed
);
```

---

## 🚴 delivery

```sql
CREATE TABLE delivery (
    id INT PRIMARY KEY,
    order_id INT,
    delivery_boy_id INT,
    status_id INT,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    delivered_at TIMESTAMP NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (delivery_boy_id) REFERENCES users(id),
    FOREIGN KEY (status_id) REFERENCES delivery_status(id)
);
```

---

## 🚚 delivery_status

```sql
CREATE TABLE delivery_status (
    id INT PRIMARY KEY,
    name VARCHAR(50) -- assigned, picked, delivered
);
```

---

## ⭐ reviews

```sql
CREATE TABLE reviews (
    id INT PRIMARY KEY,
    user_id INT,
    restaurant_id INT,
    rating INT,
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(id)
);
```

````

---

# 🔥 Why This Design is Better

### ✅ Advantages
- No hardcoded values → fully dynamic
- Easy to add new statuses without DB change
- Cleaner API & validation
- Industry-level scalable structure

---

# ⚠️ Pro Tip (Important)

Insert master data first:

```sql
INSERT INTO roles (id, name) VALUES (1, 'customer'), (2, 'admin'), (3, 'delivery');
````

Same for:

* `order_status`
* `payment_status`
* `delivery_status`
* `payment_methods`

---
