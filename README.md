# goit-pycore-hw-06 — Адресна книга

Консольна реалізація адресної книги з ООП-структурою для домашнього завдання.

## Опис

Проєкт реалізує базову модель адресної книги з валідацією даних та CRUD-операціями над контактами і телефонами. У наступному ДЗ ця логіка буде розширена до повноцінного бота-помічника.

## Структура класів

| Клас | Призначення |
|------|-------------|
| `Field` | Базовий клас для всіх полів запису. Зберігає значення в атрибуті `value`. |
| `Name` | Ім'я контакту. Обов'язкове поле, не може бути порожнім. |
| `Phone` | Телефон. Валідація: рівно **10 цифр**, інакше `ValueError`. |
| `Record` | Один контакт: один `Name` + список об'єктів `Phone`. |
| `AddressBook` | Колекція записів на базі `collections.UserDict`. |

## API

### `Record`

- `add_phone(phone: str)` — додає телефон (з валідацією).
- `remove_phone(phone: str)` — видаляє телефон за рядковим значенням.
- `edit_phone(old: str, new: str)` — замінює телефон; кидає `ValueError`, якщо старого немає.
- `find_phone(phone: str) -> Phone | None` — повертає об'єкт `Phone` або `None`.

### `AddressBook`

- `add_record(record: Record)` — додає запис у книгу (ключ — ім'я).
- `find(name: str) -> Record | None` — пошук запису за іменем.
- `delete(name: str)` — видаляє запис за іменем.

## Запуск

Вимагає Python 3.9+. Зовнішніх залежностей немає.

```bash
python3 main.py
```

## Очікуваний вивід

```
Contact name: John, phones: 1234567890; 5555555555
Contact name: Jane, phones: 9876543210
Contact name: John, phones: 1112223333; 5555555555
John: 5555555555
```

## Приклад використання

```python
from main import AddressBook, Record

book = AddressBook()

john = Record("John")
john.add_phone("1234567890")
john.add_phone("5555555555")
book.add_record(john)

book.find("John").edit_phone("1234567890", "1112223333")
print(book.find("John"))
# Contact name: John, phones: 1112223333; 5555555555

book.delete("John")
```

## Структура проєкту

```
goit-pycore-hw-06/
├── main.py      # реалізація класів + демо-сценарій
└── README.md
```
