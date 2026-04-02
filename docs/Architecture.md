# Архитектура GlowLang

> Устройство интерпретатора и структура проекта

---

## Навигация

- [Документация](Documentation.md) — синтаксис, типы, функции, импорты
- [Модули](Modules.md) — встроенные модули (`system`)
- [Архитектура (эта страница)](Architecture.md) — структура проекта и устройство интерпретатора

---

## Содержание

- [Как работает интерпретатор](#как-работает-интерпретатор)
- [Этапы выполнения кода](#этапы-выполнения-кода)
  - [1. Лексер (Lexer)](#1-лексер-lexer)
  - [2. Парсер (Parser)](#2-парсер-parser)
  - [3. Интерпретатор (Interpreter)](#3-интерпретатор-interpreter)
- [Структура проекта](#структура-проекта)
- [Описание каталогов](#описание-каталогов)
  - [src/main/](#srcmain)
  - [src/nodes/](#srcnodes)
  - [src/values/](#srcvalues)
  - [src/error/](#srcerror)
  - [src/run/](#srcrun)
  - [src/stdlib/](#srcstdlib)
  - [src/var/](#srcvar)
- [Поток данных](#поток-данных)

---

## Как работает интерпретатор

GlowLang — интерпретируемый язык. Код не компилируется в машинный код или байткод, а обрабатывается напрямую в три этапа:

```mermaid
flowchart LR
    A[Исходный код] --> B[Лексер] --> C[Токены] --> D[Парсер] --> E[AST] --> F[Интерпретатор] --> G[Результат]
```

---

## Этапы выполнения кода

### 1. Лексер (Lexer)

**Файл:** `src/main/lexer.py`

Лексер разбивает исходный текст на **токены** — минимальные значимые единицы языка.

Пример: строка `var x = 10 + 5` превращается в:

```
[KEYWORD:var] [IDENTIFIER:x] [EQ] [INT:10] [PLUS] [INT:5] [EOF]
```

Типы токенов определены в `src/var/token.py`:
- `TT_INT`, `TT_FLOAT` — числа
- `TT_STRING` — строки
- `TT_IDENTIFIER` — имена переменных и функций
- `TT_KEYWORD` — ключевые слова (`var`, `func`, `if`, `for`, ...)
- `TT_PLUS`, `TT_MINUS`, `TT_MUL`, `TT_DIV`, `TT_POW` — арифметика
- `TT_EQ`, `TT_EE`, `TT_NE`, `TT_LT`, `TT_GT`, `TT_LTE`, `TT_GTE` — сравнения
- `TT_LPAREN`, `TT_RPAREN`, `TT_LSQUARE`, `TT_RSQUARE` — скобки
- `TT_COMMA`, `TT_COLON`, `TT_ARROW`, `TT_DOT`, `TT_AT` — разделители
- `TT_NEWLINE`, `TT_E0F` — управляющие

Ключевые слова (`src/var/keyword.py`):
```
var, and, or, not, if, elif, else, for, to, step,
while, func, end, return, continue, break, import, as
```

### 2. Парсер (Parser)

**Файл:** `src/main/parser/parser.py`

Парсер строит **абстрактное синтаксическое дерево (AST)** из последовательности токенов. Используется метод рекурсивного спуска.

Иерархия приоритетов (от низшего к высшему):

| Уровень | Метод | Что парсит |
|---------|-------|------------|
| 1 | `expr()` | `var x = ...`, логические `and`/`or` |
| 2 | `comp_expr()` | Сравнения `==`, `!=`, `<`, `>`, `<=`, `>=`, `not` |
| 3 | `arith_expr()` | `+`, `-` |
| 4 | `term()` | `*`, `/` |
| 5 | `factor()` | Унарные `+`, `-` |
| 6 | `power()` | `^` |
| 7 | `call()` | Вызовы функций `f()`, доступ через точку `m.x` |
| 8 | `atom()` | Числа, строки, идентификаторы, `(...)`, `[...]`, `if`, `for`, `while`, `func` |

AST-узлы определены в `src/nodes/`:

| Узел | Описание |
|------|----------|
| `NumberNode` | Числовой литерал |
| `StringNode` | Строковый литерал |
| `ListNode` | Список `[...]` |
| `BinOpNode` | Бинарная операция `a + b` |
| `UnaryOpNode` | Унарная операция `-x` |
| `VarAccessNode` | Чтение переменной |
| `VarAssignNode` | Присвоение переменной |
| `IfNode` | Условие `if/elif/else` |
| `ForNode` | Цикл `for` |
| `WhileNode` | Цикл `while` |
| `FuncDefNode` | Объявление функции |
| `CallNode` | Вызов функции |
| `ReturnNode` | `return` |
| `BreakNode` | `break` |
| `ContinueNode` | `continue` |
| `ImportNode` | `@import "..." as ...` |
| `ModuleAccessNode` | Доступ через точку `module.member` |

### 3. Интерпретатор (Interpreter)

**Файл:** `src/main/interpret.py`

Интерпретатор обходит AST и выполняет каждый узел. Для каждого типа узла есть метод `visit_*`:

- `visit_NumberNode` → создает объект `Number`
- `visit_BinOpNode` → вычисляет левую и правую части, применяет операцию
- `visit_CallNode` → вызывает функцию с аргументами
- `visit_ImportNode` → загружает модуль (встроенный или из файла)
- и т.д.

Значения в runtime представлены классами из `src/values/`:

| Класс | Описание |
|-------|----------|
| `Number` | Числа (int и float) |
| `String` | Строки |
| `List` | Списки |
| `Function` | Пользовательские функции |
| `BuiltInFunction` | Встроенные функции (`print`, `input`, ...) |
| `Module` | Модуль (импортированный файл или встроенный) |

---

## Структура проекта

```
GlowLang/
├── shell.py                    # Точка входа — интерактивная консоль
├── shell.bat                   # Ярлык для запуска через bat
├── example.gl                  # Пример: факториал
│
├── src/
│   ├── main/
│   │   ├── lexer.py            # Лексический анализатор
│   │   ├── interpret.py        # Интерпретатор (обход AST)
│   │   ├── symboltable.py      # Таблица символов (переменные)
│   │   └── parser/
│   │       ├── parser.py       # Синтаксический анализатор
│   │       └── result.py       # Результат парсинга (ParseResult)
│   │
│   ├── nodes/                  # AST-узлы
│   │   ├── types/              #   литералы: number, string, list
│   │   ├── ops/                #   операции: binop, unaryop
│   │   ├── variables/          #   переменные: access, assign
│   │   ├── condition/          #   условия: if
│   │   ├── loops/              #   циклы: for, while
│   │   ├── function/           #   функции: funcdef, call
│   │   ├── jump/               #   переходы: return, break, continue
│   │   └── imports/            #   импорты: importN, moduleaccess
│   │
│   ├── values/                 # Runtime-значения
│   │   ├── value.py            # Базовый класс Value
│   │   ├── types/              #   number, string, list, module
│   │   └── function/           #   base, function, buildin
│   │
│   ├── error/                  # Система ошибок
│   │   ├── error.py            # Базовый класс Error
│   │   └── message/            #   типы ошибок: illegalchar, invalidsyntax, rt, expectedchar
│   │
│   ├── run/                    # Запуск и окружение
│   │   ├── run.py              # Функция run() — главный pipeline
│   │   ├── runtime.py          # RTResult — результат выполнения
│   │   └── context.py          # Context — контекст выполнения
│   │
│   ├── stdlib/                 # Стандартная библиотека
│   │   ├── system.py           # Модуль system
│   │   ├── files.py            # Модуль files
│   │   ├── paths.py            # Модуль paths
│   │   ├── time.py             # Модуль time
│   │   └── math.py             # Модуль math
│   │
│   ├── var/                    # Константы и определения
│   │   ├── token.py            # Определения типов токенов
│   │   ├── keyword.py          # Ключевые слова и расширения файлов
│   │   └── constant.py         # Наборы символов (DIGITS, LETTERS)
│   │
│   ├── tokens.py               # Класс Token
│   ├── position.py             # Класс Position (позиция в коде)
│   └── arrow.py                # Утилита для стрелки ошибок
│
├── docs/                       # Документация
│   ├── Documentation.md        # Полная документация языка
│   ├── Modules.md              # Справочник модулей
│   └── Architecture.md         # Архитектура (этот файл)
│
└── vscode-extension/           # Расширение для VS Code
    ├── package.json            # Манифест расширения
    ├── extension.js            # Диагностика ошибок
    ├── language-configuration.json
    ├── syntaxes/               # Подсветка синтаксиса
    └── icons/                  # Иконки файлов
```

---

## Описание каталогов

### src/main/

Ядро интерпретатора. Содержит три главных компонента: лексер, парсер и интерпретатор. Таблица символов (`symboltable.py`) — словарь для хранения и поиска переменных с поддержкой вложенных областей видимости (через `parent`).

### src/nodes/

Классы AST-узлов. Каждый узел хранит позицию в исходном коде (`pos_start`, `pos_end`) для сообщений об ошибках. Узлы сгруппированы по назначению: типы данных, операции, переменные, условия, циклы, функции, переходы, импорты.

### src/values/

Runtime-представления значений. Базовый класс `Value` определяет интерфейс для арифметических и логических операций. Каждый тип (`Number`, `String`, `List`, `Module`) реализует свою логику. Функции (`Function`, `BuiltInFunction`) тоже являются значениями и могут быть присвоены переменным.

### src/error/

Система ошибок. Базовый класс `Error` формирует сообщение с указанием файла, строки и стрелкой на проблемное место. Типы ошибок:
- `IllegalCharError` — неизвестный символ в лексере
- `ExpectedCharError` — ожидался определенный символ
- `InvalidSyntaxError` — синтаксическая ошибка в парсере
- `RTError` — ошибка во время выполнения (деление на ноль, необъявленная переменная, ...)

### src/run/

Управление запуском. `run.py` связывает все этапы: лексер → парсер → интерпретатор. Создает глобальную таблицу символов с константами и встроенными функциями. `RTResult` отслеживает результат выполнения и ошибки, а также сигналы `return`, `break`, `continue`.

### src/stdlib/

Стандартная библиотека. Встроенные модули, которые подключаются через `@import`. Каждый модуль создаёт объект `Module` с собственной таблицей символов и набором функций.

| Модуль | Описание |
|--------|----------|
| `system` | Взаимодействие с ОС: команды, переменные окружения, платформа, завершение |
| `files` | Файловая система: mkdir, rm, rmdir, cp, mv, list |
| `paths` | Работа с путями: join, abs, exists, ext, name |
| `time` | Время: now, format, parse, sleep, timezone |
| `math` | Математика: константы (pi, e, inf), функции, случайные числа |

### src/var/

Определения и константы: типы токенов, ключевые слова, наборы допустимых символов (`DIGITS`, `LETTERS`, `LETTERS_DIGITS`).

---

## Поток данных

```mermaid
flowchart TD
    A["shell.py / run()"] --> B["Lexer(filename, source_code)\n→ tokens[], error"]
    B --> C["Parser(tokens)\n→ AST, error"]
    C --> D["Interpreter.visit(AST, context)"]
    D --> D1["Создает/читает значения\n(Number, String, List, ...)"]
    D --> D2["Вызывает функции\n(Function.execute / BuiltInFunction.execute)"]
    D --> D3["Загружает модули\n(visit_ImportNode → Lexer+Parser+Interpreter)"]
    D1 & D2 & D3 --> E["RTResult\n(значение или ошибка)"]
```

При импорте модуля (`@import`) интерпретатор сначала проверяет встроенные модули (словарь `BUILTIN_MODULES`), затем ищет файл на диске. Для файлового модуля весь pipeline (лексер → парсер → интерпретатор) запускается заново с отдельным контекстом. Результирующая таблица символов модуля оборачивается в объект `Module`.