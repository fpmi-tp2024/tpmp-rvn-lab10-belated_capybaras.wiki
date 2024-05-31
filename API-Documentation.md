
# API документация (API Documentation)

## Введение

API проекта "PetLink" предоставляет интерфейс для взаимодействия с данными о пользователях, приютах и собаках. В этой документации описаны все доступные API endpoints, примеры запросов и ответов, а также схемы данных и формат сообщений.

## Общие сведения

- **Базовый URL**: `https://example.com/api`
- **Формат сообщений**: Все запросы и ответы передаются в формате JSON.
- **Аутентификация**: Некоторые endpoints требуют аутентификацию. Используйте токены JWT для аутентификации.

## Endpoints

### 1. Пользователи (Users)

#### Регистрация пользователя
- **URL**: `/users/register`
- **Метод**: `POST`
- **Описание**: Регистрация нового пользователя.

**Пример запроса**:
```json
{
  "username": "exampleUser",
  "email": "user@example.com",
  "password": "examplePassword",
  "city": "New York",
  "description": "Pet lover",
  "photo": "base64encodedphoto"
}
```

**Пример ответа**:
```json
{
  "message": "User registered successfully",
  "user_id": 1
}
```

#### Вход пользователя
- **URL**: `/users/login`
- **Метод**: `POST`
- **Описание**: Вход существующего пользователя.

**Пример запроса**:
```json
{
  "email": "user@example.com",
  "password": "examplePassword"
}
```

**Пример ответа**:
```json
{
  "message": "User logged in successfully",
  "token": "jwt_token_here"
}
```

### 2. Приюты (Shelters)

#### Получение информации о приюте
- **URL**: `/shelters/{shelter_id}`
- **Метод**: `GET`
- **Описание**: Получение информации о конкретном приюте.

**Пример запроса**:
```http
GET /shelters/1
```

**Пример ответа**:
```json
{
  "id": 1,
  "name": "Happy Tails Shelter",
  "bill": "12345",
  "username": "happyTails",
  "email": "shelter@example.com",
  "description": "We care for homeless pets."
}
```

### 3. Собаки (Dogs)

#### Получение списка всех собак
- **URL**: `/dogs`
- **Метод**: `GET`
- **Описание**: Получение списка всех зарегистрированных собак.

**Пример запроса**:
```http
GET /dogs
```

**Пример ответа**:
```json
[
  {
    "id": 1,
    "name": "Buddy",
    "age": "2 years",
    "weight": "25kg",
    "photo": "base64encodedphoto",
    "description": "Friendly and playful",
    "shortDescription": "Playful",
    "shelter_email": "shelter@example.com"
  },
  {
    "id": 2,
    "name": "Bella",
    "age": "3 years",
    "weight": "20kg",
    "photo": "base64encodedphoto",
    "description": "Calm and loving",
    "shortDescription": "Calm",
    "shelter_email": "shelter@example.com"
  }
]
```

#### Добавление новой собаки
- **URL**: `/dogs`
- **Метод**: `POST`
- **Описание**: Добавление новой собаки.

**Пример запроса**:
```json
{
  "name": "Buddy",
  "age": "2 years",
  "weight": "25kg",
  "photo": "base64encodedphoto",
  "description": "Friendly and playful",
  "shortDescription": "Playful",
  "shelter_email": "shelter@example.com"
}
```

**Пример ответа**:
```json
{
  "message": "Dog added successfully",
  "dog_id": 1
}
```

#### Удаление собаки
- **URL**: `/dogs/{dog_id}`
- **Метод**: `DELETE`
- **Описание**: Удаление собаки по ее идентификатору.

**Пример запроса**:
```http
DELETE /dogs/1
```

**Пример ответа**:
```json
{
  "message": "Dog deleted successfully"
}
```

## Схемы данных

### Пользователь (User)
```json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "city": "string",
  "description": "string",
  "photo": "base64encodedstring"
}
```

### Приют (Shelter)
```json
{
  "id": "integer",
  "name": "string",
  "bill": "string",
  "username": "string",
  "email": "string",
  "description": "string"
}
```

### Собака (Dog)
```json
{
  "id": "integer",
  "name": "string",
  "age": "string",
  "weight": "string",
  "photo": "base64encodedstring",
  "description": "string",
  "shortDescription": "string",
  "shelter_email": "string"
}
```

## Примечания

- Все поля запросов и ответов должны быть закодированы в формате JSON.
- В случае ошибок сервер возвращает код состояния HTTP и сообщение об ошибке в формате JSON.

