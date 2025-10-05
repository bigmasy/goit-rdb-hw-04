# Завдання з базою даних

## 1. Створення бази даних LibraryManagement та таблиць

```
CREATE SCHEMA `LibraryManagement`;
USE `LibraryManagement`;
CREATE TABLE authors(author_id INT AUTO_INCREMENT PRIMARY KEY, author_name VARCHAR(255));
CREATE TABLE genres(genre_id INT AUTO_INCREMENT PRIMARY KEY, genre_name VARCHAR(255));
CREATE TABLE books(book_id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(255), publication_year YEAR, author_id INT, genre_id INT,FOREIGN KEY (genre_id) REFERENCES genres(genre_id), FOREIGN KEY (author_id) REFERENCES authors(author_id));
CREATE TABLE users(user_id INT AUTO_INCREMENT PRIMARY KEY, username VARCHAR(255), email VARCHAR(255));
CREATE TABLE borrowed_books(borrow_id INT AUTO_INCREMENT PRIMARY KEY, book_id INT, user_id INT, borrow_date DATE, return_date DATE, FOREIGN KEY (book_id) REFERENCES books(book_id), FOREIGN KEY (user_id) REFERENCES users(user_id));
```

## 2. Заповнення таблиць тестовими даними

```
USE `LibraryManagement`;
INSERT INTO authors (author_name) VALUES ('Олександр Вербицький'), ('Марія Поліщук');
INSERT INTO genres (genre_name) VALUES ('Детектив'), ('Фантастика');
INSERT INTO books (title, publication_year, author_id, genre_id) VALUES ('Тінь на березі', 2005, 1, 1), ('Крізь зоряний пил', 2018, 2, 2);
INSERT INTO users (username, email) VALUES ('andriy_koval', 'andriy.koval@example.com'), ('svitlana_melnyk', 'svitlana.melnyk@example.com');
INSERT INTO borrowed_books (book_id, user_id, borrow_date, return_date) VALUES (1, 1, '2025-09-25', '2025-10-02'), (2, 2, '2025-09-30', NULL);
```

## 3. Об'єднання таблиць у базі mydb

```
USE mydb;
SELECT * FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id;
```

## 4. Виконайте запити, перелічені нижче:

### 4.1 Визначте, скільки рядків ви отримали (за допомогою оператора COUNT).

```
SELECT
COUNT(*) AS total_rows
FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id;
```

total_rows=518

### 4.2 Змініть декілька операторів INNER на LEFT чи RIGHT. Визначте, що відбувається з кількістю рядків. Чому? Напишіть відповідь у текстовому файлі.

```
SELECT
    COUNT(*) AS total_rows
FROM order_details AS od
LEFT JOIN orders AS o ON od.order_id = o.id
LEFT JOIN customers AS c ON o.customer_id = c.id
RIGHT JOIN employees AS e ON o.employee_id = e.employee_id
LEFT JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
RIGHT JOIN categories AS cat ON p.category_id = cat.id
LEFT JOIN suppliers AS sup ON p.supplier_id = sup.id;
```

Кількість рядків не змінилася після зміни INNER JOIN на LEFT або RIGHT JOIN,
оскільки всі рядки у таблицях мали відповідні співпадіння. NULL значення у колонках не з’являлося,
тому результат залишився таким самим.

### 4.3 На основі запита з пункта 3 виконайте наступне: оберіть тільки ті рядки, де employee_id > 3 та ≤ 10.

```
SELECT * FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id
WHERE o.employee_id > 3 AND o.employee_id <= 10;
```

### 4.4 Згрупуйте за іменем категорії, порахуйте кількість рядків у групі, середню кількість товару (кількість товару знаходиться в order_details.quantity)

```
SELECT cat.name category_name, COUNT(cat.name) category_row_quantity, AVG(od.quantity) avg_product_quantity
FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id
WHERE o.employee_id > 3 AND o.employee_id <= 10
GROUP BY category_name
```

### 4.5 Відфільтруйте рядки, де середня кількість товару більша за 21.

```
SELECT cat.name category_name, COUNT(cat.name) category_row_quantity, AVG(od.quantity) avg_product_quantity
FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id
WHERE o.employee_id > 3 AND o.employee_id <= 10
GROUP BY category_name
HAVING avg_product_quantity > 21;
```

### 4.6 Відсортуйте рядки за спаданням кількості рядків.

```
SELECT cat.name category_name, COUNT(cat.name) category_row_quantity, AVG(od.quantity) avg_product_quantity
FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id
WHERE o.employee_id > 3 AND o.employee_id <= 10
GROUP BY category_name
HAVING avg_product_quantity > 21
ORDER BY category_row_quantity DESC
```

### 4.7 Виведіть на екран (оберіть) чотири рядки з пропущеним першим рядком

```
SELECT cat.name category_name, COUNT(cat.name) category_row_quantity, AVG(od.quantity) avg_product_quantity
FROM order_details AS od
INNER JOIN orders AS o ON od.order_id = o.id
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN employees AS e ON o.employee_id = e.employee_id
INNER JOIN shippers AS s ON o.shipper_id = s.id
INNER JOIN products AS p ON od.product_id = p.id
INNER JOIN categories AS cat ON p.category_id = cat.id
INNER JOIN suppliers AS sup ON p.supplier_id = sup.id
WHERE o.employee_id > 3 AND o.employee_id <= 10
GROUP BY category_name
HAVING avg_product_quantity > 21
ORDER BY category_row_quantity DESC
LIMIT 4
OFFSET 1;
```
