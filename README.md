# Николай Ярославцев

**Русский** · [English](README.en.md)

Senior Full-Stack Developer, упор на фронтенд. 7+ лет в коммерческой разработке: SaaS, финтех, enterprise.
React, Next.js, TypeScript на фронте; Node.js/NestJS, PostgreSQL, Redis,Python FastAPI, WebSocket, Docker на бэке.

Больше всего люблю задачи, где UI упирается в сложный бэкенд: реалтайм и конкурентные правки, идемпотентные платежи, офлайн-очереди, большие объёмы данных. Архитектурные решения записываю (ADR, README с разбором компромиссов), тесты гоняю в CI, а не только локально.

Коммерческий код закрыт NDA, поэтому здесь лежат pet-проекты и тестовые задания.

Telegram: [@aquariumlifee](https://t.me/aquariumlifee) · [LinkedIn](https://www.linkedin.com/in/nikolay-yaroslavtsev-a6248a241/)

## Главный проект

### [CareerOS](https://github.com/NikolayYaroslavcev/career-os)

Карьерный AI-воркспейс, сделан в одиночку. Собирает вакансии с джоб-бордов и ATS, дедуплицирует, матчит с резюме через AI и показывает ранжированные рекомендации в дашборде и Telegram.

- 28 источников вакансий (HH.ru, Greenhouse, Lever, Ashby, Workday, LinkedIn, Telegram-каналы и другие), у каждого свой fetcher, маппер, нормализатор и набор тестов за общим интерфейсом `Provider`
- AI-матчинг через пять взаимозаменяемых провайдеров (OpenAI, Anthropic, Groq, Gemini, OpenRouter) с цепочками фолбэков
- API, воркер и дашборд не вызывают друг друга напрямую, а общаются через Postgres и очереди BullMQ, поэтому синхронизация и AI-анализ не блокируют UI
- 39 ADR и 363+ тестов (unit, integration, contract, e2e), которые Turborepo прогоняет по каждому пакету

`TypeScript` `Fastify` `Next.js` `BullMQ` `PostgreSQL` `Redis` `Turborepo` `Docker`

## Инженерные задачи

Тестовые задания и pet-проекты, в которых самое интересное спрятано под UI. В каждом README есть разбор решений.

**[Collaborative Todo List](https://github.com/NikolayYaroslavcev/collaborative-todo-list)**: реалтайм-список задач для нескольких пользователей.
Конфликт правок решает один атомарный `UPDATE ... WHERE version = ?`, а не клиентские таймстемпы. Порядок задач хранится в fractional-index строках, параллельные перестановки сериализует advisory lock в Postgres, и это работает при любом числе инстансов бэкенда. Офлайн-очередь на клиенте, идемпотентность по `operationId` с записью в БД, presence, права проверяются на сервере на каждом REST- и WS-входе.
`NestJS` `Prisma` `PostgreSQL` `Socket.IO` `Next.js` `dnd-kit`

**[Стройконтроль](https://github.com/NikolayYaroslavcev/construction-task-crm)** · [демо](https://construction-task-crm.netlify.app) (тестовые доступы в README): мини-CRM для строек. Постановщик ставит задачи по объектам, исполнители берут их в работу и сдают на проверку, каждое действие попадает в историю.
Права проверяет база, а не интерфейс: RLS на всех таблицах, статус меняется только SQL-функцией, которая проверяет допустимость перехода, блокирует строку и в той же транзакции пишет историю. Историю не может изменить никто, роль не хранится в метаданных, которые клиент пишет сам, учётные записи создаёт Edge Function. Отдельный интеграционный тест отправляет запрещённые запросы прямо в живой API.
`React 19` `Supabase` `PostgreSQL` `TanStack Query` `Zod` `Tailwind CSS 4`

**[Million Items Manager](https://github.com/NikolayYaroslavcev/million-items-manager)** · [демо](https://million-items-manager.onrender.com): два списка поверх миллиона элементов с фильтром, подгрузкой порциями и drag-and-drop сортировкой.
Состояние живёт на сервере и общее для всех открытых вкладок, изменения расходятся по SSE. В CI проходят lint, typecheck, unit и integration, тесты на полном наборе в миллион элементов, Playwright против production-сборки, минутная нагрузка на 200 соединений и smoke Docker-образа с проверкой корректной остановки.
`Express` `React` `Vite` `zod` `Vitest` `Playwright` `pnpm workspaces`

**[Telegram Desktop Client](https://github.com/NikolayYaroslavcev/telegram-desktop-client)**: независимый десктопный клиент Telegram на TDLib.
Вход по телефону с 2FA, личные чаты, ответы с цитатой, вложения, реалтайм-обновления, восстановление после обрыва сети. Сообщения кэшируются в SQLite, а удалённые остаются видны с пометкой «удалено».
`Electron` `React` `TypeScript` `TDLib` `SQLite`

**[ChaChat Funnel](https://github.com/NikolayYaroslavcev/chachat-funnel)**: воронка квиз → email → пейволл → оплата → установка для AI-чата.
Основная работа ушла в корректность: идентификация пользователя, атрибуция, аналитика событий и платежи, которые не дублируются при повторных и конкурентных запросах. Тесты идут на настоящем Postgres, без моков БД.
`Next.js 16` `React 19` `PostgreSQL` `Prisma` `Docker Compose` `Vitest`

**[Durak Multiplayer](https://github.com/NikolayYaroslavcev/durak-multiplayer)**: каркас мультиплеерной игровой платформы (лобби → матчмейкинг → комната → игра) с «Дураком» на двоих.
Правила вынесены в пакет `game-core` из чистых детерминированных функций без зависимостей от React, Phaser или NestJS. Ходы валидирует сервер, клиент видит только свою часть состояния, после переподключения сессия восстанавливается.
`NestJS` `Socket.IO` `Next.js` `Phaser` `pnpm monorepo`

**[Task Manager](https://github.com/NikolayYaroslavcev/act-comp)**: многопользовательский менеджер задач с Kanban, зависимостями между задачами, таймерами с учётом рабочего календаря, откатом версий и экспортом в CSV/PDF/Excel.
Слои entities / features / widgets: бизнес-логика вынесена в чистые функции, API-роуты тонкие (auth → фича с проверкой прав → JSON). 2000+ тестов.
`Next.js 16` `Redux Toolkit` `RTK Query` `Zod` `shadcn/ui`

**[foundation](https://github.com/NikolayYaroslavcev/foundation)**: вебхуки платёжного провайдера превращаются в подписки, и повторные или дублирующиеся доставки ничего не ломают.
Платёж и подписка пишутся в одной транзакции через `INSERT ... ON CONFLICT`, так что ситуация «платёж записан, подписка не продлена» невозможна по построению.
`Python` `FastAPI` `async SQLAlchemy 2` `Alembic` `PostgreSQL`

**[MedChat](https://github.com/NikolayYaroslavcev/MedChat)**: дашборд медицинской поддержки.
WebSocket-чат с оптимистичной отправкой, гарантией порядка сообщений, офлайн-очередью и автопереподключением написан вручную, без клиентских библиотек. Список встреч префетчится на сервере и гидрируется на клиенте.
`Next.js` `TanStack Query` `WebSocket` `Tailwind CSS 4`

**[Пульс интеграций](https://github.com/NikolayYaroslavcev/integration-monitor)**: сервис, который показывает, сколько вебхуков от CRM и других систем прошло, где ошибки и что сломалось в каждом случае.
Строгая валидация на zod (лишнее поле вроде `staus` даёт ошибку, а не событие без статуса), единый формат ошибок и коды 400/409/413/415. Новые события расходятся по всем вкладкам через SSE, при обрыве список подтягивается опросом. Фильтры и открытое событие живут в URL, список переключается между таблицей и карточками через container queries. 25 тестов API и 19 браузерных на десктопе и телефоне, запуск в Docker.
`Express 5` `zod` `React 19` `Vite` `SSE` `Vitest` `Playwright` `Docker`

**[Currency Exchange Widget](https://github.com/NikolayYaroslavcev/raison)**: форма обмена валют с курсом из API.
Слой данных на Effect-TS: устаревший запрос курса не отсекается флагом `ignore`, а прерывается вместе со своим Fiber. Сумма описана branded-типом, состояние запроса discriminated union, а транспортные и validation-ошибки сводятся к одному типизированному `RateFetchError`.
`React 19` `Effect-TS` `TypeScript` `Vitest`

## Продуктовый фронтенд

**[Subscription Usage Widget](https://github.com/NikolayYaroslavcev/intera)** · [демо](https://nikolayyaroslavcev.github.io/intera/): виджет расхода лимитов телеком-подписок для дашборд-платформы.
Одна карточка в четырёх размерах сетки, от полной ширины до четверти, с container queries, светлой и тёмной темой и состояниями loading, refreshing, stale, error и empty. Нетипизированные params читаются защитно, расчёт вынесен в чистую функцию без React. 153 теста, демо деплоится из CI после typecheck и тестов.
`React 19` `TypeScript` `Vite` `Vitest`

**[снэпбилд](https://github.com/NikolayYaroslavcev/snap)** · [демо](https://nikolayyaroslavcev.github.io/snap/): лендинг snapbuild.ru, пересобранный на Next.js. Все 11 исходных секций плюс пять новых (тарифы, отзывы, кейсы, интеграции, форма обратной связи), встроенных в общий поток страницы.
`Next.js 16` `React 19` `Tailwind CSS` `Vitest`

**[VRental](https://github.com/NikolayYaroslavcev/vr-rental)** · [демо](https://nikolayyaroslavcev.github.io/vr-rental/): сайт моего бывшего проката VR-шлемов и Telegram-бот для заявок. Статический экспорт Next.js, SEO с JSON-LD, каталог из 80+ игр. Бот на голом `fetch` и long polling, без зависимостей.
`Next.js 16` `Tailwind CSS 4` `Framer Motion`

**[Сборка КП](https://github.com/NikolayYaroslavcev/kp-builder-prototype)** · [демо](https://nikolayyaroslavcev.github.io/kp-builder-prototype/): внутренний инструмент менеджера, собирает коммерческое предложение по сделке из Битрикс24 из товаров каталога PIM.
Подсказки по артикулу, вставка списка из письма клиента с проверкой строк, пересчёт НДС и скидок на лету. На каждый случай своя проверка: товар снят с продажи, цена устарела или изменилась после добавления в черновик, скидка выше лимита менеджера, PIM не отвечает. Имитация API PIM лежит в одном модуле, и при подключении настоящего API меняется только он. Работает без сборки и зависимостей.
`JavaScript` `ES-модули` `Bitrix24 API`

**[Mze Estate](https://github.com/NikolayYaroslavcev/batumi-realty-demo)** · [демо](https://nikolayyaroslavcev.github.io/batumi-realty-demo/): каталог новостроек Батуми с фильтрами, карточкой квартиры, калькулятором рассрочки и заявкой менеджеру.
Состояние фильтров хранится в URL, поэтому подборкой можно поделиться ссылкой. RU/EN, четыре валюты, карта района на OpenStreetMap, шторка фильтров на телефоне. Слой данных повторяет контракт будущего `GET /api/listings`, а в README расписано, как демо становится продакшеном.
`Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4`

**[Reply Tool](https://github.com/NikolayYaroslavcev/reply-tool-prototype)** · [демо](https://nikolayyaroslavcev.github.io/reply-tool-prototype/): форма подбора ответа на сообщение, в которой каждое состояние описано явно.
Состояние задано discriminated union и reducer. Повторная отправка отменяет прошлый запрос через `AbortController`, опоздавший ответ отбрасывается по id, на 429 кнопка ждёт `Retry-After` с обратным отсчётом. Сценарии сервера (ошибка сети, таймаут, лимит) переключаются прямо на странице.
`React 19` `TypeScript` `Vite` `Vitest`

**[AI Overlay](https://github.com/NikolayYaroslavcev/ai-overlay-test)**: десктопный оверлей-чат поверх всех окон, AI-ответы приходят стримом по WebSocket.
`Tauri 2` `Rust` `Vue 3` `Pinia`

## Игры на PixiJS

**[Pirate's Fortune / pixi-slot-sdk](https://github.com/NikolayYaroslavcev/pixi-slot-sdk)** · [играть](https://nikolayyaroslavcev.github.io/pixi-slot-sdk/): видеослот 5×4 и SDK для слотов, на котором он собран.
В SDK лежит всё общее: загрузка, раскладка под альбомную и портретную ориентацию, барабаны, автомат раунда, показ выигрышей. Игре остаются символы, математика и свои механики вроде «Хватки» осьминога. Зависимость идёт только от игры к SDK, обратный импорт ESLint не пропустит. Сервер (пока mock с seeded RNG) считает раунд целиком и присылает список шагов, а клиент их проигрывает. RTP проверяю симулятором на 200 000 раундов без браузера. Новая игра поднимается из шаблона одной командой.
`PixiJS 8` `TypeScript` `@pixi/sound` `Vite` `Vitest` `npm workspaces`

**[Chicken Crossing](https://github.com/NikolayYaroslavcev/chicken-crossing-pixi)** · [играть](https://nikolayyaroslavcev.github.io/chicken-crossing-pixi/): пошаговая crash-игра в духе Chicken Road.
Движок написан на чистом TypeScript: он решает исход раунда по seeded RNG и ничего не знает о рендере, за чем следит правило ESLint. Сцена на PixiJS только анимирует то, что уже решил движок, а store связывает их через узкий интерфейс. Mock-движок реализует тот же `GameEngine`, что и будущий серверный.
`PixiJS 8` `GSAP` `React 19` `Zustand` `Vitest` `Playwright`

## Инструменты

**[Battery Tray](https://github.com/NikolayYaroslavcev/battery-tray)** · [скачать](https://github.com/NikolayYaroslavcev/battery-tray/releases/latest): заряд беспроводных наушников, мышей, клавиатур и геймпадов на панели задач Windows рядом с часами.
Написал, потому что Razer Synapse 4 не видит мою гарнитуру Barracuda X 2.4. Программа разбирает HID report descriptor каждого донгла и сама выбирает протокол: Razer, Logitech HID++ 2.0, DualShock 4, Bluetooth-устройства через Windows. Ставится без прав администратора, обновляется из GitHub Releases с проверкой SHA-256, exe собирает GitHub Actions из коммита с тегом.
`Python` `HID` `PyInstaller` `GitHub Actions`

Остальное лежит во вкладке [Repositories](https://github.com/NikolayYaroslavcev?tab=repositories).

## Стек

**Frontend:** React, Next.js, TypeScript, Redux Toolkit / RTK Query, TanStack Query, Zustand, Vue 3, PixiJS, Tailwind CSS, Electron, Tauri

**Backend:** Node.js, NestJS, Fastify, Express, FastAPI, PostgreSQL, Supabase, Prisma, Redis, BullMQ, GraphQL, REST, WebSocket / Socket.IO

**Качество и инфраструктура:** Vitest, Jest, Playwright, GitHub Actions, Docker, Turborepo, pnpm workspaces
