# Tamagotchi API Documentation

## Mock Server URL

https://e4f8c67c-03a7-4bb9-957e-91f4d3beddff.mock.pstmn.io

Публичный Mock Server Tamagotchi API Mock возвращает сохранённые Examples коллекции Tamagotchi API. Задержка ответа настроена на 300 мс. Аккаунт Postman для отправки запросов на этот адрес не требуется.

## Коллекция и окружение

- [Tamagotchi_API_Collection.json](../../postman/Tamagotchi_API_Collection.json): экспорт Collection v2.1 из Postman.
- [Tamagotchi_Mock_Environment.json](../../postman/Tamagotchi_Mock_Environment.json): экспорт окружения Tamagotchi Mock.
- Копии экспортов находятся также в этой папке, как предусмотрено заданием.
- В экспорт окружения внесён публичный base_url: Postman не включил его локальное значение в скачанный файл. auth_token оставлен пустым и заполняется тестом Login.

## Endpoints

| Папка | Метод и путь | Назначение |
| --- | --- | --- |
| Authentication | POST /auth/login?username=demo_owner_1 | Авторизация |
| Pets Management | GET /pets?user_id={{user_id}} | Получение питомцев владельца |
| Pets Management | POST /pets | Создание питомца |
| Pets Management | PATCH /pets/{{created_pet_id}} | Изменение имени питомца |
| Pets Management | DELETE /pets/{{created_pet_id}} | Удаление питомца |
| Action Types | GET /action-types?code={{action_code}} | Получение видов действий ухода |

Задачи из примера задания заменены питомцами, категории заменены справочником действий ухода. Используются поля модели БД: pet_id, user_id, name, color, satiety, hydration, happiness, energy, created_at. Окрасы: ginger, gray, white. Начальные значения четырёх шкал равны 50.

## Examples и тела запросов

### Login

Метод: `POST`. URL: `{{base_url}}/auth/login?username=demo_owner_1`.

Тело запроса:

```json
{
  "username": "demo_owner_1",
  "password": "mock-password"
}
```

#### Success - Login

URL примера: `{{base_url}}/auth/login?username=demo_owner_1`. Статус: **200 OK**.

Ответ:

```json
{
  "token": "tamagotchi-mock-token",
  "user_id": 1,
  "username": "demo_owner_1",
  "message": "Login successful"
}
```

#### Error - Invalid credentials

URL примера: `{{base_url}}/auth/login?username=unknown`. Статус: **401 Unauthorized**.

Тело запроса для ошибки:

```json
{
  "username": "unknown",
  "password": "wrong"
}
```

Ответ:

```json
{
  "error": "Invalid credentials",
  "code": "AUTH_ERROR"
}
```

### Get All Pets

Метод: `GET`. URL: `{{base_url}}/pets?user_id={{user_id}}`.

#### Success - With pets

URL примера: `{{base_url}}/pets?user_id=1`. Статус: **200 OK**.

Ответ:

```json
{
  "pets": [
    {
      "pet_id": 1,
      "user_id": 1,
      "name": "Мурка",
      "color": "ginger",
      "satiety": 50,
      "hydration": 50,
      "happiness": 50,
      "energy": 50,
      "created_at": "2026-12-08T12:00:00Z"
    }
  ]
}
```

#### Success - Empty list

URL примера: `{{base_url}}/pets?user_id=2`. Статус: **200 OK**.

Ответ:

```json
{
  "pets": []
}
```

### Create Pet

Метод: `POST`. URL: `{{base_url}}/pets`.

Тело запроса:

```json
{
  "user_id": 1,
  "name": "Барсик",
  "color": "gray"
}
```

#### Success - Pet created

URL примера: `{{base_url}}/pets`. Статус: **201 Created**.

Ответ:

```json
{
  "pet_id": 3,
  "pet": {
    "pet_id": 3,
    "user_id": 1,
    "name": "Барсик",
    "color": "gray",
    "satiety": 50,
    "hydration": 50,
    "happiness": 50,
    "energy": 50,
    "created_at": "2026-12-08T12:00:00Z"
  },
  "message": "Pet created"
}
```

#### Error - Pet validation

URL примера: `{{base_url}}/pets`. Статус: **400 Bad Request**.

Тело запроса для ошибки:

```json
{
  "user_id": 1,
  "name": "",
  "color": "gray"
}
```

Ответ:

```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "name": "Name must contain 1 to 20 characters"
  }
}
```

### Update Pet

Метод: `PATCH`. URL: `{{base_url}}/pets/{{created_pet_id}}`.

Тело запроса:

```json
{
  "name": "Барс"
}
```

#### Success - Pet updated

URL примера: `{{base_url}}/pets/3`. Статус: **200 OK**.

Ответ:

```json
{
  "pet": {
    "pet_id": 3,
    "user_id": 1,
    "name": "Барс",
    "color": "gray",
    "satiety": 50,
    "hydration": 50,
    "happiness": 50,
    "energy": 50,
    "created_at": "2026-12-08T12:00:00Z"
  },
  "message": "Pet updated"
}
```

#### Error - Update not found

URL примера: `{{base_url}}/pets/999`. Статус: **404 Not Found**.

Тело запроса для ошибки:

```json
{
  "name": "Барс"
}
```

Ответ:

```json
{
  "error": "Pet not found",
  "code": "NOT_FOUND"
}
```

### Delete Pet

Метод: `DELETE`. URL: `{{base_url}}/pets/{{created_pet_id}}`.

#### Success - Pet deleted

URL примера: `{{base_url}}/pets/3`. Статус: **200 OK**.

Ответ:

```json
{
  "message": "Pet deleted"
}
```

#### Error - Delete not found

URL примера: `{{base_url}}/pets/999`. Статус: **404 Not Found**.

Ответ:

```json
{
  "error": "Pet not found",
  "code": "NOT_FOUND"
}
```

### Get Action Types

Метод: `GET`. URL: `{{base_url}}/action-types?code={{action_code}}`.

#### Success - Action types

URL примера: `{{base_url}}/action-types?code=all`. Статус: **200 OK**.

Ответ:

```json
{
  "action_types": [
    {
      "action_type_id": 1,
      "code": "feed",
      "name": "Кормление"
    },
    {
      "action_type_id": 2,
      "code": "water",
      "name": "Поение"
    },
    {
      "action_type_id": 3,
      "code": "play",
      "name": "Игра"
    }
  ]
}
```

#### Success - Feed type

URL примера: `{{base_url}}/action-types?code=feed`. Статус: **200 OK**.

Ответ:

```json
{
  "action_types": [
    {
      "action_type_id": 1,
      "code": "feed",
      "name": "Кормление"
    }
  ]
}
```

#### Error - Unknown action code

URL примера: `{{base_url}}/action-types?code=unknown`. Статус: **400 Bad Request**.

Ответ:

```json
{
  "error": "Unknown action code",
  "code": "VALIDATION_ERROR"
}
```

## Переменные окружения

| Переменная | Назначение |
| --- | --- |
| base_url | Публичный адрес Mock Server |
| auth_token | Токен из ответа Login |
| user_id | Идентификатор владельца, сохраняется после Login |
| pet_id | Идентификатор первого питомца из Get All Pets |
| created_pet_id | Идентификатор созданного питомца для PATCH и DELETE |
| action_code | all, feed или unknown для сценариев справочника |
| login_example, list_example, create_example, update_example, delete_example, types_example | Имя выбранного Example для соответствующего запроса |

## Запуск в Postman

1. Импортируйте коллекцию и окружение из postman/.
2. Выберите окружение Tamagotchi Mock.
3. Запустите всю коллекцию через Run. Порядок: Login, Get All Pets, Create Pet, Update Pet, Delete Pet, Get Action Types.
4. Проверьте результаты Post-response Scripts: в основном прогоне 18 проверок.
5. Для другого сценария установите соответствующую переменную *_example в точное имя Example из раздела выше. Измените query-параметры, путь и тело запроса по сохранённому примеру, затем нажмите Send.

Примеры переключения: login_example = Error - Invalid credentials с username=unknown; list_example = Success - Empty list с user_id=2; create_example = Error - Pet validation с пустым name; update_example и delete_example для ошибок Not found с путём /pets/999; types_example = Success - Feed type с action_code=feed. Для неизвестного кода задайте types_example = Error - Unknown action code и action_code=unknown. После проверки верните исходные значения окружения.

Заголовок x-mock-response-name выбирает конкретный сохранённый ответ. Это исключает неоднозначность при нескольких Examples для одного метода и пути. Сервер сопоставляет запрос с примером, а не выполняет бизнес-логику: изменение пароля, имени или тела само по себе не создаёт новый ответ. POST, PATCH и DELETE не меняют состояние последующих GET.

## Автоматические тесты

Scripts > Post-response проверяют ожидаемый статус выбранного примера, JSON и Content-Type, структуру успешного ответа или наличие error/code. Login сохраняет auth_token и user_id, Get All Pets сохраняет pet_id, Create Pet сохраняет created_pet_id. Перед Login удаляется старый auth_token.

У создания дополнительно проверяются начальные значения шкал, у списка диапазон 0-100, у обновления новое имя, у удаления сообщение, у справочника структура элементов и фильтр feed.

## Результаты проверки

Дата: 08.12.2026. Основной прогон в Postman: 6 запросов, 18 успешных проверок, 0 ошибок. Все 13 Examples дополнительно проверены Newman: 39 успешных проверок, 0 ошибок. Подробный результат: [test-results.json](test-results.json).

## Соответствие приложению

Поля питомца и шкалы соответствуют существующей модели. Авторизация и REST-запросы представлены в Mock Server согласно заданию. Реальное приложение продолжает работать с localStorage. Пароль mock-password и строка tamagotchi-mock-token являются данными примеров, а не действующими учётными данными.

## Справка Postman

[Сопоставление запросов с Examples](https://learning.postman.com/docs/design-apis/mock-apis/mock-servers/matching-algorithm/) объясняет выбор ответа через x-mock-response-name.
