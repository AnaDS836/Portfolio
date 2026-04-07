# PostgreSQL 18 — короткий гайд зі встановлення та налаштування

## 1) Встановлення
1. Завантаж PostgreSQL з офіційного сайту.
2. Під час інсталяції зафіксуй у нотатках:
   - версію (наприклад, 18.x),
   - порт (типово `5432`),
   - користувача адміністратора (`postgres`),
   - пароль `postgres`,
   - шлях до data directory.
3. Дочекайся завершення інсталяції.

## 2) Перевірка після інсталяції
1. Перевір, що служба PostgreSQL запущена.
2. У терміналі виконай:
   ```bash
   psql --version
   pg_isready -h localhost -p 5432
   ```
3. Перевір вхід:
   ```bash
   psql -h localhost -p 5432 -U postgres -d postgres
   ```

## 3) Налаштування в pgAdmin 4
1. Відкрий pgAdmin.
2. `Servers` → ПКМ → `Register` → `Server...`
3. Вкладка **General**:
   - Name: `Local PostgreSQL 18`
4. Вкладка **Connection**:
   - Host: `localhost`
   - Port: `5432`
   - Maintenance DB: `postgres`
   - Username: `postgres`
   - Password: твій пароль
5. Натисни **Save**.

## 4) Якщо інтерфейс «не як у відео»
1. Закрий вкладку Query Tool (якщо відкрита).
2. Увімкни ліву панель: `View` → `Panels` → `Browser`.
3. За потреби зроби `Reset Layout`.
4. Розгорни дерево: `Servers` → твій сервер → `Databases`.

## 5) Швидкий тест
У Query Tool виконай:
```sql
CREATE DATABASE test_db;
\c test_db
CREATE TABLE ping(id int);
INSERT INTO ping VALUES (1);
SELECT * FROM ping;
SELECT version();
```

## 6) Типові проблеми і рішення
- **Connection refused** → служба не запущена / не той порт.
- **password authentication failed** → неправильний пароль або користувач.
- **no pg_hba.conf entry** → треба виправити правила доступу в `pg_hba.conf`.

## 7) Універсальний чекліст на майбутнє
1. Встановити PostgreSQL.
2. Перевірити, що служба запущена.
3. Перевірити `pg_isready`.
4. Перевірити вхід через `psql`.
5. Додати сервер у pgAdmin.
6. Створити тестову БД і виконати тестовий SQL.
7. Зберегти параметри доступу у парольний менеджер.
