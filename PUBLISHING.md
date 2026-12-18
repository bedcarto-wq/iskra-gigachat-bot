# Публикация лендинга «Искры»

Статический сайт без сборки и внешних зависимостей: HTML-файлы можно
открыть локально или раздать через GitHub Pages, Netlify, Cloudflare Pages
или любой статический хостинг.

- Живая страница: **https://bedcarto-wq.github.io/iskra-gigachat-bot/**
- Публичный репозиторий: **https://github.com/bedcarto-wq/iskra-gigachat-bot**
- Бот: **https://t.me/ddhduehevgxuw_bot?start=src_landing**

## Что внутри

- `index.html` — адаптивный лендинг под аватарку бота: бирюзово-фиолетовая палитра.
- `gigachat-v-telegram.html` — SEO-статья о боте, моделях, тарифах и экономии токенов.
- `neyroset-v-telegram-besplatno.html` — SEO-гайд «Нейросеть в Telegram бесплатно»: старт без VPN, токены и лимиты.
- `privacy.html` — политика конфиденциальности: какие данные хранятся, кому передаются и как удалить историю.
- `pages.css` — общий стиль для статьи и политики; лендинг остаётся самостоятельным файлом.
- `README.md` — описание продукта для посетителей публичного репозитория.
- `PUBLISHING.md` — эта инструкция.
- Кнопки ведут в бота с меткой `src_landing`.
- Если открыть страницу с UTM-метками, они превращаются в deep-link:
  `?utm_source=vc&utm_campaign=december` → `?start=src_vc_december`.
  Допустимы латиница, цифры, `_` и `-`; метка обрезается до 32 символов.
- Блок «Поделиться»: Telegram, ВКонтакте, WhatsApp и копирование ссылки.
  Ссылка для друзей помечается `utm_source=share`, чтобы бот записал `src_share`.
- SEO: `title`, `description`, canonical, Open Graph, Twitter Card, JSON-LD
  (`SoftwareApplication`, `FAQPage`, `Article`, `BreadcrumbList`).
- `og.png` — карточка 1200×630 для соцсетей и мессенджеров.
- `robots.txt` и `sitemap.xml` — индексация и карта сайта.
- `llms.txt` — краткая карточка проекта для AI-поисковиков и агентов.
- `35ec4bc08df03cfefc3d4682fcc07eae.txt` — ключ IndexNow для Bing и Яндекс.
- Нет внешних шрифтов, скриптов и трекеров: только локальный CSS и небольшой
  встроенный скрипт для UTM и кнопки «Скопировать ссылку».

## Почему отдельный репозиторий

GitHub Pages на приватном `TGboy` недоступен на текущем тарифе: API отвечает
HTTP 422 «Your current plan does not support GitHub Pages for this repository».
Поэтому публикуется только папка `docs/` — в публичном репозитории
`bedcarto-wq/iskra-gigachat-bot`. Исходный код бота остаётся приватным.

GitHub Pages в публичном репозитории настроен так:

- Source: ветка `main`, папка `/`;
- Build type: legacy;
- адрес: `https://bedcarto-wq.github.io/iskra-gigachat-bot/`.

## Как обновить лендинг

1. Правьте `docs/index.html`, `docs/gigachat-v-telegram.html`,
   `docs/neyroset-v-telegram-besplatno.html`, `docs/privacy.html` и `docs/pages.css`
   в основном проекте `TGbot`.
2. Скопируйте содержимое `docs/` в клон публичного репозитория:

   ```powershell
   $dst = "C:\Users\<user>\AppData\Local\Temp\opencode\iskra-landing"
   Copy-Item docs\* $dst -Force
   cd $dst
   git add -A
   git commit -m "Update Iskra landing"
   git push
   ```

3. Через 1–2 минуты проверьте страницу и `robots.txt`:

   ```powershell
   Invoke-WebRequest https://bedcarto-wq.github.io/iskra-gigachat-bot/ -UseBasicParsing
   ```

4. Если менялись URL или дата, обновите `docs/sitemap.xml` и повторно
   отправьте адрес в IndexNow:

   ```powershell
   .venv\Scripts\python.exe C:\Users\<user>\AppData\Local\Temp\opencode\submit_indexnow.py
   ```

## Проверка перед публикацией

- Открыть страницу на телефоне: кнопки не должны обрезаться.
- Нажать каждую кнопку — Telegram должен открыть `@ddhduehevgxuw_bot`
  и передать `start=src_landing`.
- Проверить `?utm_source=test&utm_campaign=check`: в боте новый пользователь
  должен получить источник `test_check`, а в админке — попасть в топ источников.
- Проверить `https://bedcarto-wq.github.io/iskra-gigachat-bot/robots.txt`
  и `.../sitemap.xml`.
- Обновить ссылку в каталогах и подписях на фактический адрес страницы.
- Проверить Lighthouse: Accessibility, Best Practices и SEO должны быть 100.
  У статьи и политики обязателен ориентир `<main>`.

## Что менять при изменении тарифов

В `index.html` цены и лимиты встречаются в нескольких местах:

- `<meta name="description">`, Open Graph и JSON-LD;
- hero-блок;
- секция «Тарифы»;
- FAQ про токены и оплату;
- финальный CTA.

В `gigachat-v-telegram.html` и `neyroset-v-telegram-besplatno.html` те же цифры
повторяются в лиде, блоке «Коротко», таблицах моделей и тарифов, FAQ и JSON-LD.
В `privacy.html` проверьте разделы про платежи и хранение данных, если меняется
состав базы.

После правок обновите `PROMOTION.md`, `README.md` и описание в BotFather,
чтобы обещания в рекламе совпадали с ботом.
