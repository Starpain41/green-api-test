# GREEN-API Test Page

Простая HTML-страница для вызова методов GREEN-API: `getSettings`, `getStateInstance`, `sendMessage`, `sendFileByUrl`.

Тестовое задание на должность «Специалист технической поддержки 2 линии».

## Как пользоваться

1. Создайте инстанс в личном кабинете GREEN-API (тариф Developer) и подключите номер через QR-код.
2. Откройте страницу и введите `idInstance` и `ApiTokenInstance`.
3. Нажимайте кнопки методов. Ответ API отображается справа в поле только для чтения.
4. Для `sendMessage` и `sendFileByUrl` укажите номер получателя в международном формате без `+` (например, `77771234567`).

## Методы

| Кнопка | HTTP | Что делает |
|---|---|---|
| `getSettings` | GET | Возвращает настройки инстанса |
| `getStateInstance` | GET | Возвращает статус авторизации инстанса |
| `sendMessage` | POST | Отправляет текстовое сообщение |
| `sendFileByUrl` | POST | Отправляет файл по ссылке |

## Технические детали

- Чистые HTML/CSS/JS, без сборки и зависимостей: достаточно открыть `index.html`.
- Запросы идут напрямую из браузера на `https://{первые 4 цифры idInstance}.api.green-api.com/waInstance{idInstance}/{method}/{apiTokenInstance}`. Если этот адрес недоступен, используется общий `https://api.green-api.com`.
- `chatId` формируется автоматически: `{номер}@c.us`.
- Для `sendFileByUrl` имя файла берётся из конца ссылки.
- Токен не сохраняется и не отправляется никуда, кроме GREEN-API.

## Публикация

GitHub Pages: Settings → Pages → Branch `main` / root.
