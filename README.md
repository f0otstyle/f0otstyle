# 👋 Привет, я Tahir Safarov

Python-бэкенд-разработчик. Интересуюсь бэкендом и автоматизацией.
Сейчас углубляюсь в конкурентность и распределённые паттерны —
идемпотентность, CAS-переходы состояния, геопоиск.

## 🛠️ Технологии
- Python, FastAPI, Django
- PostgreSQL, Docker, Pytest, Redis, RabbitMQ
-  Git

## 🚀 Проекты
- **[python-backend-lab](https://github.com/f0otstyle/python-backend-lab)** — песочница экспериментов.
   Конкурентность, async, Redis-паттерны (локи, rate limiting на ZSET), RabbitMQ.
   Решения обкатываются здесь, затем переезжают в taxi-api. 
- **[python-backend-taxi-api](https://github.com/f0otstyle/python-backend-taxi-api)** -диспетчерская такси на FastAPI.
   - Слоистая архитектура (router → service → repository), SQLAlchemy 2.0 async
   - Идемпотентные заказы: Redis-лок с токеном + Lua-release, UNIQUE-констрейнт как арбитр
   - Статусная машина заказа на CAS-переходах: повторный start/finish → 409, чужой заказ → 403
   - Поиск ближайших водителей: Redis GEO + фильтр по статусу + атомарный claim
   - Docker Compose, pytest, GitHub Actions

## 📫 Контакты
- Telegram: @f0otstyle
