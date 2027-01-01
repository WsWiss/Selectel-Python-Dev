---
tags:
  - selectel
  - note
  - section/08
source_path: "00 Управление/Смежные темы/Сети и Python/01 Как отличить HTTP-ошибку от сетевой.md"
---

# Как отличить HTTP-ошибку от сетевой

[[08 Проекты и карьера/Смежные темы/00 Карта связей|Карта связей]] · Сети и Python

После запуска [[02 Разработка и бэкенд/FastAPI/01 Запуск/01 Первый сервис|Первый сервис]] сохрани код в check.py и выполни python3 check.py. Модуль urllib входит в Python.

```python
from urllib.request import urlopen
from urllib.error import HTTPError, URLError

for path in ("/health", "/missing"):
    try:
        with urlopen("http://127.0.0.1:8000" + path, timeout=2) as response:
            print(path, response.status, response.read().decode())
    except HTTPError as exc:
        print(path, "HTTP", exc.code)
    except (URLError, TimeoutError) as exc:
        print(path, "Нет ответа HTTP", exc)
```

Первый путь вернёт 200 и JSON. Второй даст HTTP 404. При остановленном сервере оба запроса обычно получат отказ в соединении. Тайм-аут ограничивает ожидание отдельных сетевых операций.

**Почему важен порядок?** HTTPError наследуется от URLError. Если перехватить URLError первым, обработчик скроет разницу между ответом 404 и отсутствием соединения.

**Практика.** Поменяй путь на /healthz. Предскажи результат для работающего и выключенного сервиса.

[[02 Разработка и бэкенд/02 Python/Контекст|Python]] · [[08 Проекты и карьера/Смежные темы/Linux и сети/01 Как найти процесс по порту|Как найти процесс по порту]]


[[00 Старт|Главная]] · [[08 Проекты и карьера/00 Карта|Карта категории]]
