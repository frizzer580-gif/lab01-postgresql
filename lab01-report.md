# Лабораторна робота 01: Робота з СУБД PostgreSQL та основи SQL

- **Студент:** Березовий Арсеній
- **Група:** ІПЗ-31
- **Середовище:** Supabase (PostgreSQL)
- **База даних:** `technomart`
- **Обраний рівень складності:** Рівень 1

## 1. Підготовка середовища та дослідження структури БД

1. Створено новий проєкт у хмарній СУБД **Supabase**.
2. Через **SQL Editor** виконано скрипт `technomart.sql` для розгортання навчальної бази даних.
3. У розділі **Table Editor** та **SQL Editor** перевірено структуру бази: таблиці `customers`, `products`, `orders`, `employees`, `categories`, `order_items`, `regions`, `suppliers` та представлення (views).

![Структура таблиць БД](screenshots/00_tables.png)

## 2. Виконання завдань (Рівень 1)

### Завдання 1. Отримати всі записи з таблиці клієнтів
```sql
SELECT *
FROM customers;
```
**Результат:** Отримано 15 записів клієнтів (ідентифікатори, компанії/контактні особи, адреси, міста, регіони).

![Завдання 1](screenshots/01_all_customers.png)

### Завдання 2. Вивести тільки назви товарів і їх ціни з таблиці товарів
```sql
SELECT product_name, unit_price
FROM products;
```
**Результат:** Виведено назви товарів та їхні ціни (`unit_price`).

![Завдання 2](screenshots/02_products_prices.png)

### Завдання 3. Показати контактні дані всіх співробітників
```sql
SELECT first_name, last_name, phone, email
FROM employees;
```
**Результат:** Отримано контактні дані співробітників компанії.

![Завдання 3](screenshots/03_employees_contacts.png)

### Завдання 4. Знайти всіх клієнтів з міста Київ
```sql
SELECT *
FROM customers
WHERE city = 'Київ';
```
**Результат:** Знайдено 4 клієнти з міста Київ.

![Завдання 4](screenshots/04_kyiv_customers.png)

### Завдання 5. Вивести товари, які коштують більше 25000 грн
```sql
SELECT product_name, unit_price
FROM products
WHERE unit_price > 25000;
```
**Результат:** Відібрано товари з ціною вище 25000 грн.

![Завдання 5](screenshots/05_expensive_products.png)

### Завдання 6. Замовлення з підтвердженою датою відвантаження (адаптація під схему `orders`)
> Примітка: у схемі таблиці `orders` навчальної бази відсутня колонка `status` (спроба `WHERE status = 'delivered'` повертає помилку `42703`), тому для перевірки виконаних/відвантажених замовлень використано фільтр `shipped_date IS NOT NULL`.

```sql
SELECT *
FROM orders
WHERE shipped_date IS NOT NULL;
```
**Результат:** Отримано 27 замовлень, які мають заповнену дату відвантаження.

![Завдання 6](screenshots/06_shipped_orders.png)

### Завдання 7. Знайти співробітників відділу продажів
> Примітка: у таблиці `employees` посада зберігається у стовпці `title` (не `job_title`).

```sql
SELECT first_name, last_name, title, phone, email
FROM employees
WHERE title ILIKE '%продаж%';
```
**Результат:** Знайдено 3 співробітників з посадою «Менеджер з продажу» (Коваленко, Мельник, Гриценко).

![Завдання 7](screenshots/07_sales_employees.png)

### Завдання 8. Відсортувати товари за зростанням ціни
```sql
SELECT product_name, unit_price
FROM products
ORDER BY unit_price ASC;
```
**Результат:** Товари впорядковано від найдешевших (від 699.00 грн) до дорожчих.

![Завдання 8](screenshots/08_products_price_asc.png)

### Завдання 9. Показати клієнтів в алфавітному порядку за іменем контактної особи
```sql
SELECT contact_name, city, phone
FROM customers
ORDER BY contact_name ASC;
```
**Результат:** Клієнтів відсортовано за `contact_name` у прямому алфавітному порядку.

![Завдання 9](screenshots/09_customers_alphabetical.png)

### Завдання 10. Вивести замовлення від найновіших до найстаріших
```sql
SELECT *
FROM orders
ORDER BY order_date DESC;
```
**Результат:** Отримано 31 замовлення, впорядкованих за спаданням `order_date`.

![Завдання 10](screenshots/10_orders_newest.png)

### Завдання 11. Показати перші 10 найдорожчих товарів
```sql
SELECT product_name, unit_price
FROM products
ORDER BY unit_price DESC
LIMIT 10;
```
**Результат:** Отримано топ-10 найдорожчих позицій (від 62999.00 до 29999.00 грн).

![Завдання 11](screenshots/11_top10_expensive.png)

### Завдання 12. Вивести 5 останніх замовлень (за датою)
```sql
SELECT *
FROM orders
ORDER BY order_date DESC
LIMIT 5;
```
**Результат:** Виведено 5 найновіших замовлень (ID 31–27).

![Завдання 12](screenshots/12_last5_orders.png)

### Завдання 13. Отримати перших 8 клієнтів в алфавітному порядку
```sql
SELECT contact_name, city, email
FROM customers
ORDER BY contact_name ASC
LIMIT 8;
```
**Результат:** Отримано перші 8 клієнтів за алфавітом з контактами та містом.

![Завдання 13](screenshots/13_first8_customers.png)

## 3. Відповіді на контрольні запитання

1. **Що таке SQL і декларативність:** SQL — декларативна мова запитів до реляційних БД; описує результат (`SELECT ... WHERE ...`), а не покроковий алгоритм як у C++/Python.
2. **Порядок виконання SELECT:** `FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT/OFFSET`. Псевдоніми з `SELECT` недоступні у `WHERE`.
3. **`=` vs `LIKE`:** `=` — точне порівняння; `LIKE` — пошук за шаблоном.
4. **Шаблони `%` та `_`:** `%` — 0 або більше символів, `_` — рівно 1 символ; можна комбінувати.
5. **Робота з `NULL`:** `= NULL` дає `UNKNOWN`, використовують `IS NULL` / `IS NOT NULL`.
6. **`AND` vs `OR` та пріоритет:** `AND` має вищий пріоритет за `OR`, тому `A OR B AND C` виконується як `A OR (B AND C)`; дужки змінюють групування.
7. **`BETWEEN`:** включає обидві межі; для виключення використовують `>` і `<`.
8. **`LIMIT` і `OFFSET`:** обмежують вибірку та пропускають `N` рядків; `OFFSET = (page - 1) * page_size`.
9. **`ORDER BY` з `LIMIT`:** без сортування порядок рядків не гарантується.
10. **`LIKE` vs `ILIKE`:** `LIKE` враховує регістр, `ILIKE` — ні.
11. **`NULL` у `ORDER BY`:** у PostgreSQL `NULL` вважаються більшими за інші значення; змінюється через `NULLS FIRST` / `NULLS LAST`.
12. **Складні умови з дужками:** без дужок пріоритет `AND` може змінити вибірку (наприклад, при відборі клієнтів за містом і типом).

## 4. Висновки

Під час лабораторної роботи розгорнуто базу `technomart` у Supabase, адаптовано запити під фактичну схему таблиць (`shipped_date`, `title`) та виконано всі завдання Рівня 1.