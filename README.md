# goit-pycore-hw-08 — Бот-помічник зі збереженням стану

Консольний бот-помічник на базі ООП-моделі адресної книги з підтримкою днів народження, нагадувань на найближчий тиждень і **збереженням стану на диск** через `pickle`.

## Опис

Проєкт розширює адресну книгу з попереднього ДЗ можливістю персистенції: на старті бот завантажує адресну книгу з файлу `addressbook.pkl`, а перед виходом (`close` / `exit`) серіалізує її назад. Завдяки цьому контакти, телефони та дні народження зберігаються між сеансами.

## Структура класів

| Клас | Призначення |
|------|-------------|
| `Field` | Базовий клас для всіх полів запису. Зберігає значення в атрибуті `value`. |
| `Name` | Ім'я контакту. Обов'язкове поле, не може бути порожнім. |
| `Phone` | Телефон. Валідація: рівно **10 цифр**, інакше `ValueError`. |
| `Birthday` | День народження. Формат вводу — `DD.MM.YYYY`, зберігається як `datetime.date`. |
| `Record` | Один контакт: `Name`, список `Phone` та опціональний `Birthday`. |
| `AddressBook` | Колекція записів на базі `collections.UserDict` з пошуком найближчих днів народження. |

Збереження стану реалізовано модульними функціями `save_data(book, filename)` і `load_data(filename)` поза класом — серіалізація через `pickle` (формат файлу — `addressbook.pkl`).

## API

### `Record`

- `add_phone(phone: str)` — додає телефон (з валідацією).
- `remove_phone(phone: str)` — видаляє телефон за рядковим значенням.
- `edit_phone(old: str, new: str)` — замінює телефон; кидає `ValueError`, якщо старого немає.
- `find_phone(phone: str) -> Phone | None` — повертає об'єкт `Phone` або `None`.
- `add_birthday(birthday: str)` — додає день народження у форматі `DD.MM.YYYY`.

### `AddressBook`

- `add_record(record: Record)` — додає запис у книгу (ключ — ім'я).
- `find(name: str) -> Record | None` — пошук запису за іменем.
- `delete(name: str)` — видаляє запис за іменем.
- `get_upcoming_birthdays(days: int = 7) -> list[dict]` — повертає список контактів, яких треба привітати протягом наступних `days` днів. Якщо день народження припадає на суботу чи неділю — дата привітання переноситься на понеділок.

### Персистенція

- `save_data(book: AddressBook, filename: str = "addressbook.pkl")` — серіалізує книгу у бінарний файл.
- `load_data(filename: str = "addressbook.pkl") -> AddressBook` — завантажує книгу з файлу; повертає порожню `AddressBook()`, якщо файл відсутній (`FileNotFoundError`).

## Команди бота

| Команда | Опис |
|---------|------|
| `hello` | Привітання від бота. |
| `add [ім'я] [телефон]` | Додати новий контакт або телефон до існуючого. |
| `change [ім'я] [старий] [новий]` | Замінити телефон контакту. |
| `phone [ім'я]` | Показати телефони контакту. |
| `all` | Показати всі контакти. |
| `add-birthday [ім'я] [DD.MM.YYYY]` | Додати день народження. |
| `show-birthday [ім'я]` | Показати день народження. |
| `birthdays` | Список привітань на найближчі 7 днів. |
| `close` / `exit` | Завершити роботу. |

## Обробка помилок

Усі команди обгорнуті в декоратор `@input_error`, який перетворює винятки на дружні повідомлення:

- `KeyError` → `Contact not found.`
- `ValueError` → текст помилки валідації (наприклад, `Phone number must consist of exactly 10 digits` або `Invalid date format. Use DD.MM.YYYY`).
- `IndexError` → `Enter the argument for the command.`

## Запуск

Вимагає Python 3.9+. Зовнішніх залежностей немає.

```bash
python3 main.py
```

## Приклад сесії

Перший запуск — файл `addressbook.pkl` ще не існує, починаємо з порожньої книги:

```
Welcome to the assistant bot!
Enter a command: add John 1234567890
Contact added.
Enter a command: add-birthday John 15.06.1990
Birthday added.
Enter a command: exit
Good bye!
```

Повторний запуск — стан відновлено з файлу:

```
Welcome to the assistant bot!
Enter a command: all
Contact name: John, phones: 1234567890, birthday: 15.06.1990
Enter a command: birthdays
John: 15.06.2026
Enter a command: exit
Good bye!
```

## Структура проєкту

```
goit-pycore-hw-08/
├── main.py            # класи адресної книги, save_data/load_data, бот
├── addressbook.pkl    # створюється автоматично при першому виході
└── README.md
```
