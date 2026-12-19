# 👋 Привет, я Tahir Safarov

Я Python-бэкенд-разработчик. Пишу асинхронные API на FastAPI и разбираюсь в том, как микросервисы обрабатывают одновременные запросы и повторную доставку событий.

## 🛠️ Стек

- **Бэкенд** — Python, asyncio, FastAPI, Django
- **Хранение данных** — PostgreSQL, SQLAlchemy 2.0 (async), Alembic, Redis
- **Обмен сообщениями** — Apache Kafka, RabbitMQ
- **Тестирование и инфраструктура** — pytest, Docker Compose, GitHub Actions

## 🚕 [Taxi API](https://github.com/f0otstyle/python-backend-taxi-api)

Развиваю бэкенд сервиса такси от создания заказа до оплаты поездки. Разделил монолит на шесть микросервисов, у каждого своя база PostgreSQL.

- Ищу ближайших свободных водителей с помощью Redis GEO.
- Использую Transactional Outbox, чтобы сохранять изменения в базе и события для публикации в одной транзакции.
- В [сквозных тестах](https://github.com/f0otstyle/python-backend-taxi-api/blob/main/tests/microservices/test_trip_e2e.py) проверяю, что из двух водителей заказ получает только один, а деньги за поездку списываются один раз.

## 🧪 [Python Backend Lab](https://github.com/f0otstyle/python-backend-lab)

Здесь я сравниваю потоки, процессы и asyncio, экспериментирую с блокировками и ограничением частоты запросов в Redis, изучаю доставку сообщений в RabbitMQ. Веду конспекты по SQL, индексам и транзакциям.

## 📫 Контакты

Telegram — [@f0otstyle]
