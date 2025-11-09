# Express.js + MongoDB Atlas - Веб-додаток з хмарною базою даних

## 🎯 Опис проекту

Це повнофункціональний веб-додаток на Express.js, який демонструє інтеграцію з **MongoDB Atlas** - хмарною службою MongoDB. Проект показує, як створити сучасний веб-додаток з підключенням до NoSQL бази даних в хмарі, що забезпечує масштабованість та надійність.

### 🌟 Основна мета
Демонстрація повної інтеграції Express.js з MongoDB Atlas для створення веб-додатка, який:
- Зберігає дані в хмарній базі даних
- Відображає динамічний контент з бази даних
- Підтримує операції читання в реальному часі
- Використовує два різні шаблонізатори (PUG та EJS)

## 🏗️ Архітектура проекту

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Express.js    │◄──►│  MongoDB Atlas   │◄──►│   Web Browser   │
│     Server      │    │  (Cloud Database)│    │    (Client)     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
        ▲                         ▲                     ▲
        │                         │                     │
   ┌────┴──────┐            ┌─────┴─────┐          ┌────┴────┐
   │Controllers│            │Collections│          │Templates│
   │& Services │            │users/posts│          │PUG & EJS│
   └───────────┘            └───────────┘          └─────────┘
```

## 🗄️ Інтеграція MongoDB Atlas

### 📊 Структура бази даних

**База даних:** `express_app`

**Колекції:**

1. **users** - Інформація про користувачів
```javascript
{
  "_id": ObjectId("..."),
  "name": "Олександр Петров",
  "email": "oleksandr@example.com",
  "age": 25,
  "city": "Київ"
}
```

2. **posts** - Статті та пости
```javascript
{
  "_id": ObjectId("..."),
  "title": "Вступ до Node.js",
  "content": "Детальний опис статті...",
  "author": "Олександр Петров",
  "publishDate": "2024-01-15",
  "category": "Веб-розробка",
  "tags": ["Node.js", "JavaScript", "Backend"]
}
```

### 🔗 Підключення до MongoDB Atlas

#### 1. **Конфігурація підключення** (`src/config/database.mjs`)

```javascript
import { MongoClient } from 'mongodb'

const uri = 'mongodb+srv://Admin:Admin@bahdawka.ycbigvs.mongodb.net/?appName=Bahdawka'
const dbName = 'express_app'

export async function connectToDatabase() {
  client = new MongoClient(uri)
  await client.connect()
  db = client.db(dbName)
  console.log('✅ Успішно підключено до MongoDB Atlas!')
}
```

**Особливості підключення:**
- Використовується офіційний MongoDB Node.js Driver
- URI містить всі параметри автентифікації
- Підключення відбувається асинхронно з обробкою помилок
- Зберігається глобальне з'єднання для повторного використання

#### 2. **Сервіс для роботи з даними** (`src/services/dbService.mjs`)

```javascript
// Операції з користувачами
export async function getAllUsers() {
  const db = await getDb()
  return await db.collection('users').find({}).toArray()
}

export async function getUserById(id) {
  const db = await getDb()
  return await db.collection('users').findOne({ _id: new ObjectId(id) })
}

// Операції з постами
export async function getAllPosts() {
  const db = await getDb()
  return await db.collection('posts').find({}).toArray()
}

export async function getPostById(id) {
  const db = await getDb()
  return await db.collection('posts').findOne({ _id: new ObjectId(id) })
}
```

**Функціональність сервісу:**
- Абстракція для роботи з базою даних
- Валідація MongoDB ObjectId
- Централізоване управління запитами
- Обробка помилок підключення

### 🚀 Ініціалізація при запуску сервера

В основному файлі `src/app.mjs` відбувається:

```javascript
async function startServer() {
  try {
    // 1. Підключення до MongoDB Atlas
    await connectToDatabase()
    
    // 2. Створення тестових даних (тільки якщо база пуста)
    await createSampleUsers()
    await createSamplePosts()
    
    // 3. Запуск Express сервера
    app.listen(PORT, () => {
      console.log(`Server is running on port ${PORT}`)
    })
  } catch (error) {
    console.error('Не вдалося запустити сервер:', error)
    process.exit(1)
  }
}
```

## 🌐 Маршрути з інтеграцією MongoDB

### 👥 Користувачі (PUG шаблонізатор)

| Маршрут | Метод | Опис | MongoDB операція |
|---------|-------|------|------------------|
| `/users` | GET | Список всіх користувачів | `db.collection('users').find({})` |
| `/users/:id` | GET | Деталі користувача | `db.collection('users').findOne({_id})` |

### 📰 Статті (EJS шаблонізатор)

| Маршрут | Метод | Опис | MongoDB операція |
|---------|-------|------|------------------|
| `/articles` | GET | Список всіх статей | `db.collection('posts').find({})` |
| `/articles/:id` | GET | Деталі статті | `db.collection('posts').findOne({_id})` |

## 🔧 Технічні особливості

### 🛡️ Валідація даних

Joi валідатори адаптовані для MongoDB ObjectId:

```javascript
// src/middleware/userValidator.mjs
const validateUserIdParam = celebrate({
  [Segments.PARAMS]: Joi.object({
    userId: Joi.string().required().length(24).hex() // MongoDB ObjectId формат
  })
})
```

### 🔄 Реальний час оновлення

- **Без кешування**: Дані завантажуються з MongoDB при кожному запиті
- **Миттєві оновлення**: Зміни в MongoDB Compass відразу відображаються на сайті
- **Хмарне зберігання**: Дані зберігаються в MongoDB Atlas, а не локально

## 📦 Встановлення та налаштування

### 1. **Клонування проекту**

```bash
git clone <repository-url>
cd express-mongodb
```

### 2. **Встановлення залежностей**

```bash
npm install
```

**Ключові залежності для MongoDB:**
- `mongodb@^7.0.0` - Офіційний MongoDB Node.js Driver
- `dotenv@^17.2.3` - Для управління змінними середовища

### 3. **Налаштування MongoDB Atlas**

#### А. Створення кластеру в MongoDB Atlas:
1. Зареєструйтеся на [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Створіть новий кластер
3. Додайте користувача бази даних
4. Налаштуйте Network Access (IP Whitelist)
5. Отримайте connection string

#### Б. Налаштування проекту:
URI підключення вже налаштований в проекті:
```javascript
const uri = 'mongodb+srv://Admin:Admin@bahdawka.ycbigvs.mongodb.net/?appName=Bahdawka'
```

### 4. **Запуск проекту**

```bash
# Запуск в продакшн режимі
npm start

# Запуск в розробницькому режимі з автоперезавантаженням
npm run dev
```

### 5. **Перевірка роботи**

Після запуску в консолі повинні з'явитися повідомлення:
```
Підключаємося до MongoDB Atlas...
✅ Успішно підключено до MongoDB Atlas!
Створено тестових користувачів
Створено тестові пости
Server is running on port 3000
```

Відкрийте браузер:
- **Головна сторінка**: http://localhost:3000
- **Користувачі**: http://localhost:3000/users
- **Статті**: http://localhost:3000/articles

## 🎯 Результат інтеграції

### ✅ Що працює:

1. **Автоматичне підключення** до MongoDB Atlas при запуску
2. **Створення тестових даних** якщо база даних пуста
3. **Відображення динамічного контенту** з хмарної бази даних
4. **Миттєве оновлення** при змінах в MongoDB Compass
5. **Валідація MongoDB ObjectId** в маршрутах
6. **Обробка помилок** підключення та запитів

### 📊 Статистика:
- **База даних**: MongoDB Atlas (хмарна)
- **Колекції**: 2 (users, posts)
- **Тестових записів**: 7 (4 користувачі + 3 статті)
- **Шаблонізатори**: PUG (користувачі) + EJS (статті)

## 🔍 Моніторинг та налагодження

### Логи підключення:
```bash
# При успішному підключенні
✅ Успішно підключено до MongoDB Atlas!

# При помилці підключення  
❌ Помилка підключення до MongoDB: <деталі помилки>
```

### Перевірка в MongoDB Compass:
1. Підключіться з тим самим URI
2. Перейдіть до бази даних `express_app`
3. Перегляньте колекції `users` та `posts`
4. Внесіть зміни та оновіть сторінку в браузері

## 🚀 Переваги архітектури

1. **Масштабованість**: MongoDB Atlas автоматично масштабується
2. **Надійність**: Хмарне зберігання з резервним копіюванням
3. **Швидкодія**: Оптимізовані запити до бази даних
4. **Гнучкість**: NoSQL структура для різноманітних даних
5. **Безпека**: Автентифікація та шифрування даних