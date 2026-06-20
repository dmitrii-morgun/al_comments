# Программа проверки оценок студента

Консольное приложение на Python для ввода баллов по трём предметам, определения текстовых оценок, расчёта суммы и среднего балла, а также вывода решения о переводе на следующий курс.

## Ключевые возможности

- ввод баллов по математике, физике и химии с клавиатуры;
- автоматическое определение текстовой оценки по шкале «Отлично» / «Хорошо» / «Удовлетворительно» / «Неудовлетворительно»;
- подсчёт общего и среднего балла по всем предметам;
- итоговое решение: перевод на следующий курс или рекомендация дополнительных занятий.

---

## Оглавление

- [Ключевые возможности](#ключевые-возможности)
- [Инструменты и технологии](#инструменты-и-технологии)
- [Требования к системе и браузерам](#требования-к-системе-и-браузерам)
- [Установка и запуск](#установка-и-запуск)
- [Структура проекта](#структура-проекта)
- [Описание файлов и функций](#описание-файлов-и-функций)
- [Лицензия и автор](#лицензия-и-автор)

---

## Инструменты и технологии

| Инструмент / технология | Назначение | Документация |
| --- | --- | --- |
| Python 3 | язык программирования и среда выполнения | [Python — официальная документация](https://docs.python.org/3/) |
| Встроенные функции `input()`, `print()`, `int()` | ввод, вывод и преобразование данных | [console.log()](https://developer.mozilla.org/en-US/docs/Web/API/console/log), [parseInt()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt) |
| Списки (`list`) | хранение баллов по предметам | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) |
| Условные операторы (`if` / `elif` / `else`) | определение оценки и итогового статуса | [if...else](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else) |
| Цикл `for` | перебор элементов при суммировании | [for](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for) |
| Терминал / командная строка | запуск и взаимодействие с программой | [Using the Web developer console](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Tools_and_setup/What_are_browser_developer_tools) |

---

## Требования к системе и браузерам

### Системные требования

- **ОС:** Windows 10+, macOS 12+, или Linux (любой дистрибутив с поддержкой Python 3).
- **Python:** версия **3.8** или выше.
- **Память:** не менее 128 МБ свободной оперативной памяти.
- **Диск:** около 1 МБ для исходного кода и интерпретатора Python.

### Браузеры

Приложение является **консольным** и **не использует браузер**. Веб-браузер для установки, запуска или работы программы **не требуется**.

Если вы просматриваете этот README в браузере, поддерживаются актуальные версии:

- [Google Chrome](https://www.google.com/chrome/)
- [Mozilla Firefox](https://www.mozilla.org/firefox/)
- [Microsoft Edge](https://www.microsoft.com/edge)
- [Safari](https://www.apple.com/safari/)

---

## Установка и запуск

### Шаг 1. Проверка Python

Убедитесь, что Python установлен:

```bash
python --version
```

или на macOS / Linux:

```bash
python3 --version
```

Если команда не найдена, установите Python с [python.org](https://www.python.org/downloads/).

### Шаг 2. Переход в каталог проекта

```bash
cd al_comments
```

### Шаг 3. Запуск программы

```bash
python third_task


### Шаг 4. Ввод данных

После запуска программа запросит баллы по каждому предмету. Введите целые числа и нажмите **Enter** после каждого значения.

Пример сессии:

```
Программа для проверки оценок
Введите баллы студента:
Математика: 85
Физика: 92
Химия: 78
Результаты:
Математика: Хорошо
Физика: Отлично
Химия: Удовлетворительно
Общий балл: 255
Средний балл: 85.0
Студент переведён на следующий курс
```

---

## Структура проекта

```
al_comments/
├── first_task          # первая учебная задача (Python, оценки с inline-комментариями)
├── second_task         # вторая учебная задача (JavaScript, корзина товаров)
├── third_task          # основной файл: программа проверки оценок студента
└── README.md           # документация проекта
```

### Описание директорий и файлов

- **[`first_task`](first_task)** — вариант программы проверки оценок с inline-комментариями на Python.
- **[`second_task`](second_task)** — учебный скрипт на JavaScript для работы с корзиной товаров и скидками.
- **[`third_task`](third_task)** — основной исполняемый файл проекта; содержит логику ввода баллов, расчёта оценок и принятия решения о переводе.
- **[`README.md`](README.md)** — текущий файл документации с описанием возможностей, установки и API функций.

---

## Описание файлов и функций

Основная логика сосредоточена в файле [`third_task`](third_task).

### `check_grade(score)`

Принимает числовой балл и возвращает текстовую оценку по шкале:

| Балл | Оценка |
| --- | --- |
| ≥ 90 | Отлично |
| ≥ 80 | Хорошо |
| ≥ 70 | Удовлетворительно |
| < 70 | Неудовлетворительно |

Реализована через цепочку условий, аналогичную конструкции [`if...else`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else) в JavaScript.

### `calculate_sum(numbers)`

Принимает список чисел и возвращает их сумму. Использует цикл [`for`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for) для последовательного перебора элементов — по тому же принципу, что и обход массива [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) в веб-разработке.

### Основной блок программы

1. Запрашивает баллы через [`input()`](https://docs.python.org/3/library/functions.html#input) — по смыслу близко к интерактивному вводу в консоли браузера, описанному в разделе [Using the Web developer console](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Tools_and_setup/What_are_browser_developer_tools).
2. Преобразует ввод в целые числа через [`int()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt).
3. Выводит результаты через [`print()`](https://developer.mozilla.org/en-US/docs/Web/API/console/log).
4. Формирует список [`scores`](third_task) из трёх предметов и вычисляет [`average`](third_task).
5. Сравнивает средний балл с порогом **80** и выводит итоговое решение — логика ветвления описана в документации MDN: [Conditional statements](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/conditionals).

> **Примечание.** Функции [`Intersection Observer`](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) и свойство [`scroll-behavior`](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-behavior) в данном проекте **не используются**, так как приложение работает в консоли, а не в браузере. Они приведены как примеры MDN-ссылок для веб-проектов с аналогичной структурой README.

---

## Лицензия и автор

### Лицензия

Проект распространяется под лицензией **MIT**. Вы можете свободно использовать, изменять и распространять код при условии сохранения уведомления об авторских правах.

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Автор

- **Автор:** Morgun Dmitrii
- **Репозиторий:** [`al_comments/`](.)
- **Основной файл:** [`third_task`](third_task)
