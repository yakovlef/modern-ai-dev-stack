<!--
КАК ИСПОЛЬЗОВАТЬ ЭТОТ ФАЙЛ:

КОГДА ОБНОВЛЯТЬ:
1. Architecture Decisions — когда выбираешь между альтернативами
2. Configuration — когда добавляются переменные/порты/константы
3. Integration Points — когда меняются связи между компонентами
4. Performance — после оптимизации с замерами до/после
5. API Reference — при добавлении сложного/нестандартного API
6. Known Issues — сразу как наступил на грабли и решил
7. Work Log — в конце сессии/дня кратко что сделано
8. File Structure — при реорганизации проекта

ВАЖНО: После сжатия контекста Claude Code должен перечитать этот файл.
Файл — источник правды о проекте между сессиями.
-->

# [Project Name] - Implementation Context

Этот файл документирует архитектурные решения, конфигурации и контекст разработки.

---

## Table of Contents

1. [Architecture Decisions](#architecture-decisions)
2. [Configuration](#configuration)
3. [Integration Points](#integration-points)
4. [Performance](#performance)
5. [API Reference](#api-reference)
6. [Known Issues & Solutions](#known-issues--solutions)
7. [Work Log](#work-log)
8. [File Structure](#file-structure)

---

## Architecture Decisions

Документируй выбор между альтернативами. Формат:

| Вопрос | Альтернативы | Выбор | Причина |
|--------|--------------|-------|---------|
| База данных | MySQL, PostgreSQL, SQLite | PostgreSQL | JSONB, extensions, production-ready |
| Очередь | RabbitMQ, Redis, Kafka | Redis | Уже используется для кэша, простота |

### [Название решения]

**Контекст:** [Почему возник вопрос]

**Альтернативы:**
1. [Вариант A] — плюсы/минусы
2. [Вариант B] — плюсы/минусы

**Решение:** [Что выбрали]

**Последствия:** [Что это значит для проекта]

---

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `REDIS_URL` | No | localhost:6379 | Redis connection |

### Ports

| Component | Port | Protocol | Notes |
|-----------|------|----------|-------|
| api | 8080 | HTTP | Behind nginx |
| postgres | 5432 | TCP | localhost only |

### Constants

| Name | Value | Notes |
|------|-------|-------|
| MAX_BATCH_SIZE | 100 | API limit |
| TOKEN_TTL | 3600 | seconds |

---

## Integration Points

Диаграммы связей между компонентами. Обновляй при изменении архитектуры.

### [Flow Name]

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Client  │────▶│   API   │────▶│   DB    │
└─────────┘     └────┬────┘     └─────────┘
                     │
                     ▼
               ┌─────────┐
               │  Redis  │
               └─────────┘
```

**Описание:** [Что происходит в этом flow]

---

## Performance

### Current Benchmarks

| Operation | Time | Conditions | Date |
|-----------|------|------------|------|
| API cold start | 2.3s | Docker, M1 | 2025-01-20 |
| DB query (list) | 45ms | 1000 records | 2025-01-20 |

### Optimization History

#### [Название оптимизации]

**Проблема:** [Что было медленно]

**Решение:** [Что сделали]

**Результат:** [До/После с цифрами]

---

## API Reference

Документируй только нестандартные/сложные части API.

### [Endpoint/Function Name]

```
POST /api/v1/process
```

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| data | object | Yes | Input data |

**Response:** `200 OK`
```json
{"result": "..."}
```

**Notes:** [Особенности, edge cases]

---

## Known Issues & Solutions

### Решённые проблемы

| Проблема | Симптомы | Причина | Решение |
|----------|----------|---------|---------|
| Memory leak | RAM растёт | Unclosed connections | Added connection pool |

### Известные ограничения

| Ограничение | Workaround | Статус |
|-------------|------------|--------|
| Max file 10MB | Chunk upload | Backlog |

### Debugging Tips

```bash
# Полезные команды для отладки
docker logs -f app 2>&1 | grep ERROR
```

---

## Work Log

### YYYY-MM-DD

- [x] Что сделано
- [x] Какие решения приняты
- [ ] Что осталось (если есть)

**Commits:** `abc123` - краткое описание

---

## File Structure

```
project/
├── cmd/           # Entry points
├── internal/      # Private code
│   ├── domain/    # Business logic
│   └── infra/     # Infrastructure
├── api/           # API definitions
└── scripts/       # Tooling
```

**Conventions:**
- `*_test.go` файлы рядом с тестируемым кодом
- Каждый домен в отдельной папке (user/, order/, auth/)
- Handlers только HTTP, бизнес-логика в service
- Миграции с префиксом `YYYYMMDD_` (например `20250120_add_users.sql`)
