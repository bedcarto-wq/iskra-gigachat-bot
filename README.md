# Искра — AI-ассистент на GigaChat в Telegram

[![Открыть бота](https://img.shields.io/badge/Telegram-Открыть%20Искру-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ddhduehevgxuw_bot?start=src_github_public)
[![Сайт](https://img.shields.io/badge/Сайт-iskra--gigachat--bot-6C5CE7?style=for-the-badge)](https://bedcarto-wq.github.io/iskra-gigachat-bot/)
[![GigaChat](https://img.shields.io/badge/GigaChat-3%20модели-37E6C5?style=for-the-badge)](https://bedcarto-wq.github.io/iskra-gigachat-bot/gigachat-v-telegram.html)

[![Искра — AI-ассистент на GigaChat](https://bedcarto-wq.github.io/iskra-gigachat-bot/og.png)](https://t.me/ddhduehevgxuw_bot?start=src_github_public)

**Искра** — персональный AI-ассистент в Telegram на GigaChat. Отвечает на
вопросы, помогает с текстом, кодом и учёбой, разбирает фотографии, помнит
последние 30 сообщений и сжимает длинный диалог в конспект.

- **Free** — 10 000 токенов в неделю бесплатно.
- **Max** — 250 000 токенов за 25 Stars на 7 дней.
- **Бонусы за друзей** — +5 000 пригласившему и +2 500 новому пользователю.

## Что умеет

- **Текст и фото.** Вопросы, объяснения, тексты, код и планы; на Pro и Max —
  разбор изображений, скриншотов, таблиц и документов.
- **Память диалога.** Последние 30 сообщений, можно ссылаться на предыдущие
  реплики.
- **Сжатие контекста.** `/compact` делает конспект и заменяет старую переписку,
  чтобы продолжать длинный диалог.
- **Три модели.** Lite для скорости и экономии, Pro для сложных задач,
  Max для максимального качества.
- **Лимиты и оплата.** `/limits` показывает остаток, `/buy` выставляет счёт
  в Telegram Stars.
- **Рефералы.** `/invite` даёт персональную ссылку и бонусные токены за друзей.

## Модели

| Модель | Для чего | Множитель | Фото |
|---|---|---|---|
| Lite | Быстрые вопросы и короткие тексты | 1,0 | Нет |
| Pro | Сложные задачи, тексты, код, изображения | 1,2 | Да |
| Max | Максимальное качество и сложные рассуждения | 1,5 | Да |

Множитель означает, что один и тот же запрос на Pro расходует в 1,2 раза
больше токенов, чем на Lite, а на Max — в 1,5 раза.

## Команды

| Команда | Что делает |
|---|---|
| `/start` | Запуск и краткая инструкция |
| `/profile` | Тариф, баланс, подписка и кнопки |
| `/limits` | Остаток токенов по моделям |
| `/buy` | Max за Telegram Stars |
| `/invite` | Реферальная ссылка и бонусы |
| `/lite`, `/pro`, `/max` | Выбор модели |
| `/compact` | Сжатие истории в конспект |
| `/clear` | Очистка истории и конспекта |
| `/notifications` | Настройка уведомлений |
| `/help` | Справка |

## Как начать

1. Откройте бота: **https://t.me/ddhduehevgxuw_bot?start=src_github_public**
2. Нажмите **Start** и выберите модель: `/lite`, `/pro` или `/max`.
3. Задайте вопрос текстом или отправьте фото на Pro/Max.
4. Проверьте остаток через `/limits`.

## Ссылки

- 🤖 [Открыть «Искру» в Telegram](https://t.me/ddhduehevgxuw_bot?start=src_github_public)
- 🌐 [Сайт проекта](https://bedcarto-wq.github.io/iskra-gigachat-bot/)
- 📖 [Статья: GigaChat в Telegram — что умеет «Искра» и сколько стоит](https://bedcarto-wq.github.io/iskra-gigachat-bot/gigachat-v-telegram.html)
- 📖 [Гайд: нейросеть в Telegram бесплатно — как начать без VPN](https://bedcarto-wq.github.io/iskra-gigachat-bot/neyroset-v-telegram-besplatno.html)
- 🔒 [Политика конфиденциальности](https://bedcarto-wq.github.io/iskra-gigachat-bot/privacy.html)
- 🗂 [TCatalog](https://t-catalog.com/bot/iskra-gigachat/)
- 🗂 [TG Catalog](https://catalogtelegram.ru/tech/iskra-ai-assistent-na-gigachat-2490)
- 📣 [awesome-telegram](https://github.com/kalanakt/awesome-telegram)

## Приватность

Последние 30 сообщений хранятся в оперативной памяти сервиса и нужны только
для контекста. `/clear` удаляет историю и конспект; после перезапуска сервиса
история также сбрасывается. Тариф, баланс, бонусы и платежи хранятся в базе.
Подробнее — в [политике конфиденциальности](https://bedcarto-wq.github.io/iskra-gigachat-bot/privacy.html).

## О проекте

«Искра» — независимый проект. Бот использует GigaChat API; GigaChat — продукт
Сбера, «Искра» не является официальным продуктом Сбера и не аффилирована с ним.

Исходный код бота находится в приватном репозитории. Здесь публикуются
лендинг, статья и политика конфиденциальности. Инструкция по публикации
сайта — в [PUBLISHING.md](PUBLISHING.md).
