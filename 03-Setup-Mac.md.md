# 03. Подготовка Mac и первый запуск Python

Разработка проекта велась на **MacBook Air M5 с 24 ГБ памяти** (необходимо учитывать особенности реализации при транспортировки проекта на другие носители). Модель подключается через Ollama, настройка Docker выполняется после проверки обычного запуска приложения.

В примерах рабочая папка называется `oil-gas-analyst`. 

## Рабочая папка

Открыть Terminal:

```bash
mkdir -p "$HOME/Documents/oil-gas-analyst"
cd "$HOME/Documents/oil-gas-analyst"
mkdir -p petro data/reports data/prices tests docs/wiki
pwd
```

Дальнейшие команды выполняются из корня проекта.


## Python и отдельное окружение

Проверить наличие Homebrew:

```bash
brew --version
```

Если команда не найдена, установить Homebrew по [официальной инструкции](https://brew.sh/) и выполнить предложенную настройку PATH. После этого открыть новое окно терминала и перейти в папку проекта.

```bash
brew install python@3.12
"$(brew --prefix python@3.12)/bin/python3.12" --version
"$(brew --prefix python@3.12)/bin/python3.12" -m venv .venv
.venv/bin/python --version
```

## Первый файл

При сборке с нуля создать пустой `petro/__init__.py`, затем пробный файл `petro/hello.py`:

```python
def greet(name: str) -> str:
    return f"Привет, {name}! Python для нефтегазового аналитика запущен."


if __name__ == "__main__":
    print(greet("Пользователь"))
```

Запуск из терминала:

```bash
.venv/bin/python -m petro.hello
```

## Зависимости и настройки

После подготовки полного `requirements.txt` установить зависимости:

```bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
```

Для воспроизведения прототипа используется его файл зависимостей: в нём закреплены версии и конкретная ревизия Ouroboros. 
Локальные настройки хранятся в `.env`. Если файл отсутствует, создать его из `.env.example`:

```bash
if [ ! -f .env ]; then
    cp .env.example .env
fi
```

Для нативной Ollama на этом же Mac в `.env` понадобятся следующие значения:

```dotenv
LLM_BASE_URL=http://127.0.0.1:11434/v1
LLM_MODEL=qwen2.5:3b
LLM_API_KEY=local
HTTP_TIMEOUT=120
TAVILY_API_KEY=
```

Подключение модели описано на [странице Qwen](06-Qwen.md). В исходном `.env.example` прототипа может быть указан облачный адрес - для локального запуска его нужно заменить. Пустой ключ Tavily оставляет доступными котировки FRED и ограниченный поиск по RSS.

В `.gitignore` следует включить `.venv/`, `.env`, `.cache/`, `__pycache__/`, `.pytest_cache/`, `*.pyc` и `wiki-export/`. Файл `.env.example` с пустыми секретными значениями сохраняется в репозитории.

## Проверка окружения

Окружение считается подготовленным, если Python запускается, редактор использует `.venv`, а терминал находится в корне проекта. Версия Python и результат первого запуска фиксируются в журнале. Команды, зависящие от ещё не созданных файлов, выполняются после их добавления.

