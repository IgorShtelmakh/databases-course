# Курсовий проєкт: інтернет-магазин на Django та MySQL

Побудуємо стандартну адміністративну панель працівника магазину: каталог товарів, клієнтів, адреси, замовлення та платежі. Навчимося переходити від схеми бази даних до робочого застосунку, а потім перевіряти його через браузер і SQL.

Увесь потрібний код наведено в цьому документі: створюйте файли за підзаголовками й переносьте вміст блоків коду повністю. Предметна область відповідає [прикладу на AdonisJS](instructions_nodejs.md), тому результати можна порівнювати.

Це практичне доповнення до [методичних вказівок курсового проєкту](cp_book.pdf), а не шаблон пояснювальної записки. Вимоги до оформлення узгодьте з керівником. Вітрина покупця, кошик, банківська оплата та інтеграція доставки до прикладу не входять.

**Результат роботи:** моделі в окремих файлах, MySQL, міграції, навчальні дані та стандартна Django Admin. Замовлення створюємо через `ModelAdmin`, а його позиції — через `TabularInline` на тій самій сторінці. Власні сервіси, HTML-сторінки, форми та view писати не потрібно.

## 1. Що саме ми створюємо

### 1.1. Фреймворк: готова основа застосунку

**Фреймворк** — основа для розробки застосунку, яка задає його структуру та надає готові механізми для типових задач. Вебфреймворк допомагає приймати запити браузера, знаходити потрібний обробник, перевіряти введені дані й повертати сторінку. Розробник описує свою предметну область: які є товари, клієнти та замовлення і як із ними працювати.

**Python** — мова, якою ми пишемо код. **Django** — вебфреймворк, написаний на Python. Він уже містить ORM, систему міграцій, форми, авторизацію та адміністративну панель. Тому для магазину не потрібно окремо створювати сторінку входу та HTML-форму для кожної таблиці.

Наприклад, для каталогу ми описуємо поля моделі `Product` і реєструємо її в Admin. Django надає стандартні сторінки списку, додавання та редагування товарів. Такий шлях від моделі до інтерфейсу показано в [огляді Django](https://docs.djangoproject.com/en/5.2/intro/overview/).

### 1.2. СУБД, ORM і драйвер: хто за що відповідає

**СУБД** — система керування базами даних. У нас це **MySQL**: вона зберігає таблиці, виконує SQL, перевіряє обмеження та забезпечує транзакції. Дані не зберігаються у файлі Python-моделі.

**ORM (Object–Relational Mapping)** — об’єктно-реляційне відображення: інструмент, який пов’язує об’єкти програми з таблицями бази. Django ORM перетворює операції з моделями на SQL, а результати читання — на Python-об’єкти. На відміну від окремого пакета Lucid у прикладі Node.js, ORM уже входить до складу Django.

Наприклад, після створення таблиць можна виконати в Django shell:

```python
from store.models import Product

product = Product.objects.get(sku="ACC-001")
print(product.name)
```

`Product` — модель товару, `objects` надає методи роботи з її записами, а `get()` шукає один запис. Якщо товар із таким артикулом існує, отримаємо об’єкт і зможемо прочитати його назву через `product.name`. Якщо запису немає, Django підніме виняток `Product.DoesNotExist`.

**Драйвер БД** — пакет, який забезпечує з’єднання Python із конкретною СУБД. Тут це `mysqlclient`. Ланцюжок такий: код викликає ORM → Django через драйвер надсилає SQL → MySQL виконує запит → результат повертається в код.

ORM скорочує повторюваний код, але не замінює знання SQL. Розробник усе одно має розуміти ключі, зв’язки, JOIN, індекси й транзакції. Для перевірки запитів та структури таблиць ми працюватимемо з MySQL також напряму через DBeaver.

### 1.3. CRUD і стандартна адміністративна панель

**CRUD** — чотири основні операції над даними:


| Операція | Значення   | Приклад у магазині                             | Типовий SQL |
| ---------------- | ------------------ | -------------------------------------------------------------- | ------------------ |
| Create           | Створити   | Додати товар                                        | `INSERT`           |
| Read             | Прочитати | Відкрити список товарів                   | `SELECT`           |
| Update           | Змінити     | Виправити назву товару                     | `UPDATE`           |
| Delete           | Видалити   | Прибрати невикористану категорію | `DELETE`           |

**Django Admin** — готова внутрішня панель зі списками й формами. Вона підходить для працівника магазину. Для замовлення використаємо стандартну форму з вкладеними позиціями. Таке використання панелі відповідає [призначенню Django Admin](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/).

Наприклад, працівник заповнює форму товару й натискає «Зберегти». Браузер надсилає HTTP-запит, Django перевіряє форму, ORM формує операцію запису, а MySQL перевіряє обмеження і зберігає дані. Якщо SKU вже зайнятий, користувач має отримати помилку замість другого товару з тим самим артикулом.

**HTTP-запит** — звернення браузера до сервера, а **HTTP-відповідь** — результат обробки: наприклад, HTML-сторінка або перенаправлення. Для читання сторінки зазвичай використовується метод GET, для надсилання форми — POST. Ці обробники вже надає Django Admin.

```mermaid
flowchart LR
    U[Працівник у браузері] --> A[Django Admin]
    A --> O[Django ORM]
    O --> DB[(MySQL)]
    M[Міграції] --> DB
    D[DBeaver] --> DB
```


| Інструмент | Роль у прикладі                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| Python 3.12          | Виконує код застосунку                                                        |
| Django 5.2           | ORM, міграції, маршрути та адмінпанель                               |
| MySQL 8.4, InnoDB    | Дані, зовнішні ключі, обмеження, транзакції                   |
| mysqlclient          | Драйвер: з’єднує Python із MySQL                                                  |
| python-dotenv        | Читає локальні налаштування з`.env`                                     |
| DBeaver              | Дозволяє переглядати таблиці та виконувати SQL вручну |

**Пакет** — готовий набір Python-модулів, який можна встановити й використати у проєкті. **Залежність** — пакет, потрібний нашому застосунку; наприклад, Django або mysqlclient. Залежності фіксуємо у `requirements.txt`, щоб усі студенти працювали з однаковими версіями.

## 2. Підготовка середовища

Потрібні Python 3.12, MySQL 8.4, DBeaver і редактор. Достатньо розуміти змінні, функції, класи, списки, імпорти та винятки Python. Встановлення MySQL і DBeaver розглянуто в [основному практикумі](../README.md).

**CLI (Command-Line Interface)** — інтерфейс командного рядка. Команди нижче вводять у терміналі. `cd` змінює поточну папку, а шляхи до файлів відраховуються від неї. Команда `python manage.py ...` запускає службову дію Django для нашого проєкту: наприклад, створення користувача або застосування міграцій.

У терміналі перевірте:

```bash
python3 --version
mysql --version
```

У Windows використовуйте `py -3.12` замість `python3`. Якщо `mysql` не знайдено, SQL-команди можна виконати в DBeaver.

Створіть папку проєкту та віртуальне середовище:

```bash
mkdir store_django
cd store_django
python3 -m venv .venv
```

Далі працюйте з цієї папки: усі шляхи `config/...`, `store/...` та команди `python manage.py ...` задані відносно неї.

**Віртуальне середовище** `.venv` зберігає пакети саме цього проєкту. Його не додають у Git. Активуйте його:

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Якщо PowerShell не дозволяє активацію, замість зміни системної політики можна викликати `.venv\Scripts\python.exe` у кожній наступній команді замість `python`.

Створіть у папці проєкту файл `requirements.txt`:

```text
Django==5.2.*
mysqlclient>=2.2.1,<3
python-dotenv>=1,<2
```

Встановіть пакети:

```bash
python -m pip install -r requirements.txt
python -m django --version
```

`pip` — менеджер пакетів. Запис `python -m pip` запускає його саме для обраного Python. Очікується Django `5.2.x`.

Для `mysqlclient` іноді потрібні системні бібліотеки. На macOS за наявності Homebrew: `brew install mysql-client pkg-config`, потім `export PKG_CONFIG_PATH="$(brew --prefix mysql-client)/lib/pkgconfig"`. На Ubuntu/Debian: `sudo apt install python3-dev default-libmysqlclient-dev build-essential pkg-config`. Для Windows використовуйте 64-бітний Python 3.12 і доступний для нього wheel. Деталі — в [офіційній інструкції mysqlclient](https://github.com/PyMySQL/mysqlclient#install). Не встановлюйте випадковий інший драйвер лише для приховування помилки.

## 3. Проєкт, застосунок і структура файлів

```bash
python -m django startproject config .
python manage.py startapp store
```

**Проєкт** `config` містить загальні налаштування сайту. **Django-застосунок** `store` — окрема функціональна частина, у нас це магазин. `manage.py` — точка входу для службових команд. Крапка в кінці першої команди означає «створити проєкт у поточній папці».

Django згенерує `store/models.py`. Ми зберігатимемо кожну модель в окремому файлі, тому **видаліть `store/models.py`** і створіть замість нього папку `store/models/`. Не залишайте одночасно `models.py` та `models/`. Решту згенерованих файлів (`admin.py`, `views.py`, `tests.py`, `config/wsgi.py` тощо) не видаляйте.

Після виконання розділів 4–9 структура буде такою (позначено файли, які ви створюєте або змінюєте):

```text
store_django/
├── manage.py
├── requirements.txt          # розділ 2
├── .env                      # розділ 4.2, не додається в Git
├── .env.example              # розділ 4.2
├── .gitignore                # розділ 4.2
├── config/
│   ├── settings.py           # розділ 4.3 — замінити повністю
│   ├── urls.py               # розділ 4.4 — згенерований, перевірити
│   └── wsgi.py
└── store/
    ├── apps.py               # розділ 4.3
    ├── admin.py              # розділ 9 — замінити повністю
    ├── models/               # розділ 6 — одна модель, один файл
    │   ├── __init__.py
    │   ├── category.py
    │   ├── customer.py
    │   ├── address.py
    │   ├── product.py
    │   ├── order.py
    │   ├── order_item.py
    │   └── payment.py
    ├── management/           # розділ 8
    │   ├── __init__.py       # порожній
    │   └── commands/
    │       ├── __init__.py   # порожній
    │       └── seed_demo.py
    └── migrations/           # створюється командою makemigrations
```

`__init__.py` позначає папку як Python-пакет. У `management/` та `management/commands/` він порожній, а в `models/` — містить імпорти моделей. Поділ моделей на файли — прийнята тут домовленість для читабельності, а не універсальна вимога Django. Django підтримує таку [організацію моделей у пакеті](https://docs.djangoproject.com/en/5.2/topics/db/models/#organizing-models-in-a-package).

## 4. Окрема база та налаштування

### 4.1. Створення бази

Виконайте в DBeaver від адміністратора MySQL. Замініть навчальний пароль власним:

```sql
CREATE DATABASE store_django
    CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'store_django'@'localhost' IDENTIFIED BY 'replace-with-local-password';
GRANT ALL PRIVILEGES ON store_django.* TO 'store_django'@'localhost';
```

`utf8mb4` дозволяє зберігати український текст. Навчальний користувач може створювати таблиці у своїй базі, але не отримує глобальних адміністративних прав. MySQL окремо враховує ім’я користувача та хост. Для контейнера або віддаленого сервера налаштуйте дозволений хост під фактичне підключення.

Не використовуйте базу SQL-практикуму або AdonisJS. У Django є власні міграції та службові таблиці.

### 4.2. Файли `.env`, `.env.example` і `.gitignore`

Створіть поруч із `manage.py` файл `.env.example` — шаблон налаштувань без секретів. Він зберігається в Git:

```dotenv
DJANGO_SECRET_KEY=replace-with-generated-key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
DB_NAME=store_django
DB_USER=store_django
DB_PASSWORD=replace-with-local-password
DB_HOST=127.0.0.1
DB_PORT=3306
```

Скопіюйте його в `.env` — це ваші локальні налаштування. `.env` — звичайний текстовий файл, а не команда. Його не слід називати `.env.txt`.

Згенеруйте секретний ключ:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Вставте результат і свій пароль MySQL у `.env`, бажано в одинарних лапках:

```dotenv
DJANGO_SECRET_KEY='сюди-вставте-згенерований-ключ'
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
DB_NAME=store_django
DB_USER=store_django
DB_PASSWORD='ваш-пароль-MySQL'
DB_HOST=127.0.0.1
DB_PORT=3306
```

`SECRET_KEY` підписує службові дані Django. Це не пароль адміністратора й не пароль бази. Не генеруйте його заново при кожному запуску. Значення `DEBUG=True` призначене для локального навчання.

Створіть `.gitignore`, щоб секрети, середовище та кеш не потрапили в Git:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

Сам `.env` не шифрується; `.gitignore` не прибирає секрет, який уже було закомічено.

### 4.3. Налаштування Django — `config/settings.py`

Замініть увесь згенерований вміст `config/settings.py`:

```python
import os
from pathlib import Path

from django.core.exceptions import ImproperlyConfigured
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / ".env")

SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
if not SECRET_KEY or SECRET_KEY == "replace-with-generated-key":
    raise ImproperlyConfigured("Задайте DJANGO_SECRET_KEY у .env")
DEBUG = os.environ.get("DJANGO_DEBUG", "False").lower() == "true"
ALLOWED_HOSTS = os.environ.get("DJANGO_ALLOWED_HOSTS", "127.0.0.1,localhost").split(",")

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "store.apps.StoreConfig",
]
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
ROOT_URLCONF = "config.urls"
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ]
        },
    }
]
WSGI_APPLICATION = "config.wsgi.application"

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": os.environ.get("DB_NAME", "store_django"),
        "USER": os.environ.get("DB_USER", "store_django"),
        "PASSWORD": os.environ.get("DB_PASSWORD", ""),
        "HOST": os.environ.get("DB_HOST", "127.0.0.1"),
        "PORT": os.environ.get("DB_PORT", "3306"),
        "OPTIONS": {
            "charset": "utf8mb4",
            "init_command": "SET sql_mode='STRICT_TRANS_TABLES'",
        },
    }
}

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

LANGUAGE_CODE = "uk"
TIME_ZONE = "Europe/Kyiv"
USE_I18N = True
USE_TZ = True
STATIC_URL = "static/"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

Що тут важливо:

- `load_dotenv` читає `.env`, а `os.environ.get(...)` бере з нього значення. Секрети не записуються в код.
- У `INSTALLED_APPS` є `store.apps.StoreConfig`. Без цього Django не включить моделі магазину до проєкту.
- `DATABASES` описує підключення до MySQL. Строгий SQL-режим допомагає отримати помилку замість мовчазного обрізання некоректних даних. Для транзакцій таблиці повинні використовувати InnoDB. Обґрунтування — у [документації Django для MySQL](https://docs.djangoproject.com/en/5.2/ref/databases/#mysql-notes).
- `MIDDLEWARE` вмикає сесії, авторизацію та CSRF-захист, без яких адмінпанель не працює.
- `LANGUAGE_CODE="uk"` обирає українську мову панелі, а `TIME_ZONE="Europe/Kyiv"` — часовий пояс відображення.

Після зміни `.env` перезапустіть сервер.

У `store/apps.py` додайте рядок `verbose_name`, щоб розділ у панелі називався «Магазин»:

```python
from django.apps import AppConfig


class StoreConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "store"
    verbose_name = "Магазин"
```

### 4.4. Маршрути — `config/urls.py`

Згенерований файл уже підключає адмінпанель. Перевірте, що його вміст такий (коментарі можна видалити):

```python
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path("admin/", admin.site.urls),
]
```

Власні `store/urls.py`, view та HTML-шаблони не потрібні: усі сторінки надає Django Admin.

## 5. Проєктування предметної області

До написання моделей опишіть, хто користується системою і що він робить. У прикладі працівник підтримує каталог, реєструє клієнта, створює замовлення та переглядає його суму.


| Сутність / таблиця | Основні поля                                                           | Призначення               |
| --------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------ |
| Category /`categories`            | `id`, `name` UNIQUE                                                               | Категорії товарів    |
| Customer /`customers`             | `id`, `full_name`, `email` UNIQUE, `created_at`                                   | Покупці                       |
| Address /`addresses`              | `id`, `customer_id`, `city`, `street`, `postal_code`                              | Адреси клієнтів        |
| Product /`products`               | `id`, `category_id`, `sku` UNIQUE, `name`, `price`, `stock_quantity`, `is_active` | Каталог                       |
| Order /`orders`                   | `id`, `customer_id`, `shipping_address_id`, `status`, `created_at`                | Замовлення                 |
| OrderItem /`order_items`          | `id`, `order_id`, `product_id`, `quantity`, `unit_price`                          | Товари в замовленні |
| Payment /`payments`               | `id`, `order_id`, `amount`, `status`, `created_at`                                | Облік платежів          |

Зв’язки між сутностями:

```mermaid
erDiagram
    CUSTOMER ||--o{ ADDRESS : has
    CUSTOMER ||--o{ ORDER : places
    ADDRESS ||--o{ ORDER : receives
    CATEGORY ||--o{ PRODUCT : groups
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : appears_in
    ORDER ||--o{ PAYMENT : has
```

### Бізнес-правила і межі гарантій


| Правило                                                   | Де перевіряється                            |
| ---------------------------------------------------------------- | ---------------------------------------------------------- |
| SKU та email унікальні                                | `unique=True`: форма Admin і UNIQUE у MySQL         |
| Ціна та сума платежу додатні             | Валідатор форми та CHECK у MySQL          |
| Кількість позиції більша нуля          | Валідатор форми та CHECK у MySQL          |
| Товар не повторюється в замовленні | Inline-форма та UNIQUE у MySQL                     |
| Адреса належить клієнту                     | Лише`Order.clean()` у формі Admin                |
| Допустимі статуси                                | `TextChoices` у формі та CHECK у MySQL            |
| Видалення зв’язаних записів             | `PROTECT` у Django та звичайні FK у MySQL      |
| Замовлення без позицій                       | Дозволене як чернетка                   |
| Активність товару                                | Працівник перевіряє вручну         |
| Ціна продажу                                          | Працівник вводить`unit_price` вручну |

Панель дозволяє працівнику виправляти позиції та ціну продажу. Це навчальний CRUD, а не завершена система незмінного обліку продажів.

Для грошей використовуємо `DecimalField`, а в Python — `Decimal`, щоб уникнути похибок `float`. `stock_quantity` є інформаційним залишком: замовлення його не списує і не резервує.

Адреса тут є посиланням на довідник, а не незмінним знімком: редагування її вулиці змінить відображення старих замовлень. Для реального магазину потрібен знімок адреси доставки. Платежі обліковує працівник вручну; вони не змінюють статус замовлення автоматично.

### Нормалізація та відмінності від SQL-практикуму

Категорію винесено в окрему таблицю: назва не повторюється в кожному товарі. Позиції замовлення утворюють окрему таблицю для зв’язку багато-до-багатьох між замовленнями й товарами. У її рядку кількість та ціна залежать від конкретної позиції. `unit_price` — історична ціна продажу, тому вона має інший зміст, ніж поточне `Product.price`. Суму замовлення обчислюємо із позицій.

У всіх моделях Django автоматично створює `id` типу `BigAutoField`. Тому замість `product_id` як первинного ключа з SQL-практикуму використовуємо `products.id`. Зовнішнє поле `product` створює колонку `product_id`. Для `order_items` є окремий `id` і унікальна пара `(order_id, product_id)`.

На відміну від прикладу AdonisJS, ми не додаємо складений FK для власника адреси. Це свідоме спрощення: правило належності адреси перевіряє форма Django Admin через `Order.clean()`, але прямий SQL або `QuerySet.update()` можуть його обійти. Також порожні назви відхиляє форма, а не окремий SQL CHECK. Не приписуйте базі гарантії, яких у ній немає.

## 6. Моделі: кожна в окремому файлі

**Модель** — Python-клас, який описує дані сутності: поля, зв’язки та обмеження. У цьому прикладі кожній моделі відповідає окрема таблиця, а збереженому об’єкту моделі — рядок цієї таблиці.


| У Python                                  | У нашій базі MySQL                                              |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| Клас`Product`                          | Таблиця`products`                                                  |
| Поле`name`                             | Колонка`name`                                                      |
| Збережений об’єкт`product` | Один рядок товару                                          |
| `product.pk`                               | Значення первинного ключа`id`                      |
| Поле`category` типу `ForeignKey`   | Колонка`category_id` зі зв’язком на категорію |

**Поле** задає тип і властивості одного атрибута. **Зв’язок** описує, як одна сутність посилається на іншу. Наприклад, товар належить категорії, а категорія може мати багато товарів. **Обмеження цілісності** визначає допустимі дані: ціна додатна, артикул унікальний, категорія існує.

Саме оголошення класу або створення об’єкта `Product(...)` ще не додає рядок у MySQL. Для запису потрібна операція збереження. Так само зміна опису поля в Python не змінює автоматично структуру вже створеної таблиці — для цього потрібні міграції.

Створіть у `store/models/` сім файлів моделей і `__init__.py`. Повний вміст кожного файла наведено нижче.

### 6.1. Категорія — `store/models/category.py`

```python
from django.db import models


class Category(models.Model):
    name = models.CharField("Назва", max_length=100, unique=True)

    class Meta:
        db_table = "categories"
        verbose_name = "категорія"
        verbose_name_plural = "категорії"
        ordering = ["name"]

    def __str__(self):
        return self.name
```

`models.Model` надає класу можливості ORM. `CharField` — короткий текст, `max_length` — його максимальна довжина. `Meta` містить налаштування моделі. `db_table` задає SQL-назву замість стандартної `store_category`. `__str__` визначає зрозумілий підпис у списках вибору.

### 6.2. Клієнт — `store/models/customer.py`

```python
from django.db import models


class Customer(models.Model):
    full_name = models.CharField("ПІБ", max_length=150)
    email = models.EmailField("Email", unique=True)
    created_at = models.DateTimeField("Створено", auto_now_add=True)

    class Meta:
        db_table = "customers"
        verbose_name = "клієнт"
        verbose_name_plural = "клієнти"
        ordering = ["full_name"]

    def __str__(self):
        return self.full_name
```

`EmailField` перевіряє формат email під час валідації, а `unique=True` забороняє повтори. `auto_now_add=True` автоматично записує час створення клієнта.

### 6.3. Адреса — `store/models/address.py`

```python
from django.db import models


class Address(models.Model):
    customer = models.ForeignKey(
        "store.Customer",
        on_delete=models.PROTECT,
        related_name="addresses",
        verbose_name="Клієнт",
    )
    city = models.CharField("Місто", max_length=100)
    street = models.CharField("Вулиця та будинок", max_length=200)
    postal_code = models.CharField("Поштовий індекс", max_length=20)

    class Meta:
        db_table = "addresses"
        verbose_name = "адреса"
        verbose_name_plural = "адреси"

    def __str__(self):
        return f"{self.customer} — {self.city}, {self.street}"
```

Рядок `"store.Customer"` дозволяє послатися на модель без циклічних імпортів. `address.customer` повертає клієнта, `address.customer_id` — його ключ, а `customer.addresses.all()` — адреси клієнта. `PROTECT` забороняє ORM видаляти клієнта, на якого посилаються адреси. Це поведінка Django, а не генерація `ON DELETE PROTECT` у MySQL; SQL-видалення додатково обмежують звичайні FK.

### 6.4. Товар — `store/models/product.py`

```python
from decimal import Decimal

from django.core.validators import MinValueValidator
from django.db import models


class Product(models.Model):
    category = models.ForeignKey(
        "store.Category",
        on_delete=models.PROTECT,
        related_name="products",
        verbose_name="Категорія",
    )
    sku = models.CharField("Артикул", max_length=40, unique=True)
    name = models.CharField("Назва", max_length=200)
    price = models.DecimalField(
        "Ціна, грн",
        max_digits=12,
        decimal_places=2,
        validators=[MinValueValidator(Decimal("0.01"))],
    )
    stock_quantity = models.PositiveIntegerField("Залишок", default=0)
    is_active = models.BooleanField("Активний", default=True)

    class Meta:
        db_table = "products"
        verbose_name = "товар"
        verbose_name_plural = "товари"
        ordering = ["name"]
        constraints = [
            models.CheckConstraint(
                condition=models.Q(price__gt=0), name="product_price_positive"
            ),
        ]

    def __str__(self):
        return f"{self.name} ({self.sku})"
```

Для ціни передбачено до 12 цифр загалом, з яких 2 після крапки. Валідатор допомагає показати людині помилку, а `CheckConstraint` перевіряє додатну ціну на рівні БД. `Q` описує умову, `__gt` означає «більше». `PositiveIntegerField` допускає нуль, тому залишок може бути нульовим. `category.products.all()` повертає товари категорії.

### 6.5. Замовлення — `store/models/order.py`

```python
from django.core.exceptions import ValidationError
from django.db import models


class Order(models.Model):
    class Status(models.TextChoices):
        NEW = "new", "Нове"
        PAID = "paid", "Оплачене"
        SHIPPED = "shipped", "Відправлене"
        COMPLETED = "completed", "Завершене"
        CANCELLED = "cancelled", "Скасоване"

    customer = models.ForeignKey(
        "store.Customer",
        on_delete=models.PROTECT,
        related_name="orders",
        verbose_name="Клієнт",
    )
    shipping_address = models.ForeignKey(
        "store.Address",
        on_delete=models.PROTECT,
        related_name="orders",
        verbose_name="Адреса доставки",
    )
    status = models.CharField(
        "Статус", max_length=20, choices=Status.choices, default=Status.NEW
    )
    created_at = models.DateTimeField("Створено", auto_now_add=True)

    class Meta:
        db_table = "orders"
        verbose_name = "замовлення"
        verbose_name_plural = "замовлення"
        ordering = ["-created_at", "-pk"]
        indexes = [models.Index(fields=["created_at"], name="orders_created_idx")]
        constraints = [
            models.CheckConstraint(
                condition=models.Q(
                    status__in=["new", "paid", "shipped", "completed", "cancelled"]
                ),
                name="order_status_valid",
            )
        ]

    def clean(self):
        super().clean()
        if self.shipping_address_id and self.customer_id:
            from .address import Address

            if not Address.objects.filter(
                pk=self.shipping_address_id, customer_id=self.customer_id
            ).exists():
                raise ValidationError(
                    {"shipping_address": "Адреса не належить цьому клієнту."}
                )

    def __str__(self):
        return f"Замовлення №{self.pk}"
```

`TextChoices` задає значення статусів і підписи для форми; CHECK обмежує статуси також у БД. Метод `clean()` перевіряє, що адреса доставки належить обраному клієнту. Індекс `orders_created_idx` створюється за датою замовлення. Від’ємний знак у `ordering` задає сортування за спаданням.

### 6.6. Позиція замовлення — `store/models/order_item.py`

```python
from decimal import Decimal

from django.core.validators import MinValueValidator
from django.db import models


class OrderItem(models.Model):
    order = models.ForeignKey(
        "store.Order",
        on_delete=models.PROTECT,
        related_name="items",
        verbose_name="Замовлення",
    )
    product = models.ForeignKey(
        "store.Product",
        on_delete=models.PROTECT,
        related_name="order_items",
        verbose_name="Товар",
    )
    quantity = models.PositiveIntegerField(
        "Кількість", validators=[MinValueValidator(1)]
    )
    unit_price = models.DecimalField(
        "Ціна продажу, грн",
        max_digits=12,
        decimal_places=2,
        validators=[MinValueValidator(Decimal("0.01"))],
    )

    class Meta:
        db_table = "order_items"
        verbose_name = "позиція замовлення"
        verbose_name_plural = "позиції замовлень"
        constraints = [
            models.UniqueConstraint(
                fields=["order", "product"], name="order_product_unique"
            ),
            models.CheckConstraint(
                condition=models.Q(quantity__gt=0), name="item_quantity_positive"
            ),
            models.CheckConstraint(
                condition=models.Q(unit_price__gt=0), name="item_price_positive"
            ),
        ]

    def __str__(self):
        return f"{self.product} × {self.quantity}"
```

`UniqueConstraint` не дозволяє двічі додати той самий товар до одного замовлення. Для кількості потрібні і валідатор, і CHECK `quantity > 0`, оскільки `PositiveIntegerField` сам по собі допускає нуль. `unit_price` зберігає ціну продажу окремо від поточної ціни товару; в адмінпанелі її вводить працівник. `order.items.all()` повертає позиції замовлення.

### 6.7. Платіж — `store/models/payment.py`

```python
from decimal import Decimal

from django.core.validators import MinValueValidator
from django.db import models


class Payment(models.Model):
    class Status(models.TextChoices):
        PENDING = "pending", "Очікується"
        SUCCESSFUL = "successful", "Успішний"
        FAILED = "failed", "Невдалий"
        REFUNDED = "refunded", "Повернений"

    order = models.ForeignKey(
        "store.Order",
        on_delete=models.PROTECT,
        related_name="payments",
        verbose_name="Замовлення",
    )
    amount = models.DecimalField(
        "Сума, грн",
        max_digits=12,
        decimal_places=2,
        validators=[MinValueValidator(Decimal("0.01"))],
    )
    status = models.CharField(
        "Статус", max_length=20, choices=Status.choices, default=Status.PENDING
    )
    created_at = models.DateTimeField("Створено", auto_now_add=True)

    class Meta:
        db_table = "payments"
        verbose_name = "платіж"
        verbose_name_plural = "платежі"
        constraints = [
            models.CheckConstraint(
                condition=models.Q(amount__gt=0), name="payment_amount_positive"
            ),
            models.CheckConstraint(
                condition=models.Q(
                    status__in=["pending", "successful", "failed", "refunded"]
                ),
                name="payment_status_valid",
            ),
        ]

    def __str__(self):
        return f"Платіж №{self.pk}: {self.amount} грн"
```

Кожен платіж належить замовленню; `order.payments.all()` повертає всі його платежі. Валідатор та CHECK вимагають додатної суми, а окремий CHECK обмежує статуси. Збереження успішного платежу саме по собі не змінює статус замовлення.

### 6.8. Експорт моделей — `store/models/__init__.py`

```python
from .address import Address
from .category import Category
from .customer import Customer
from .order import Order
from .order_item import OrderItem
from .payment import Payment
from .product import Product

__all__ = [
    "Address",
    "Category",
    "Customer",
    "Order",
    "OrderItem",
    "Payment",
    "Product",
]
```

Ці імпорти дозволяють Django знайти класи й дають зручний запис `from store.models import Product`. Порожнього `__init__.py` для пакета моделей недостатньо.

**Важливо:** `save()` і `objects.create()` автоматично не викликають `full_clean()`. ModelForm адмінпанелі перевіряє свої поля та викликає `clean()`, а код, який зберігає модель напряму, — ні. Масове `update()` також обходить цю перевірку. Деталі — у [документації перевірки моделей](https://docs.djangoproject.com/en/5.2/ref/models/instances/#validating-objects).

## 7. Міграції: як моделі стають таблицями

**Схема бази даних** — структура таблиць: колонки, типи, ключі, зв’язки та обмеження. **Міграція** — збережений опис змін цієї структури. Наприклад, створити таблицю товарів, додати колонку опису або індекс дати.

У Django міграції — Python-файли в `store/migrations/`. `makemigrations` порівнює поточні моделі зі станом у попередніх міграціях і записує нові зміни; `migrate` застосовує їх до БД. Міграції зберігають у Git разом із моделями. Докладніше — [міграції Django](https://docs.djangoproject.com/en/5.2/topics/migrations/).


| Частина               | На яке питання відповідає            |
| ---------------------------- | ---------------------------------------------------------- |
| Модель                 | Якими мають бути дані зараз?        |
| Файл міграції    | Яку зміну потрібно виконати?       |
| База після`migrate` | Яка структура реально створена? |

Міграція не є резервною копією даних. Звичайне додавання товару через Admin не потребує нової міграції: змінюються рядки, а не структура таблиці.

Створіть і застосуйте першу міграцію:

```bash
python manage.py makemigrations store
python manage.py sqlmigrate store 0001
python manage.py migrate
python manage.py showmigrations
```

`makemigrations` створить файл `store/migrations/0001_initial.py`. `sqlmigrate` показує SQL без виконання. `migrate` також створить службові таблиці Django: користувачів, групи, сесії та історію міграцій. Тому в DBeaver буде більше семи таблиць — це очікувано. Позначка `[X]` у `showmigrations` означає застосовану міграцію.

У DBeaver оновіть список таблиць і перевірте:

```sql
SHOW CREATE TABLE products;
SHOW CREATE TABLE order_items;
SHOW INDEX FROM orders;
```

Знайдіть первинні й зовнішні ключі, UNIQUE, CHECK та індекс `orders_created_idx`. Міграції MySQL не слід вважати однією відкотуваною DDL-транзакцією: після помилки перевіряйте фактичну схему, а не просто повторюйте команди навмання.

## 8. Навчальні дані

Щоб не вводити каталог вручну, створимо власну команду Django. Створіть порожні файли `store/management/__init__.py` і `store/management/commands/__init__.py`, а потім `store/management/commands/seed_demo.py`:

```python
from decimal import Decimal

from django.core.management.base import BaseCommand
from django.db import transaction

from store.models import Address, Category, Customer, Product

# Категорія -> список (артикул, назва, ціна, залишок).
CATALOG = {
    "Аксесуари": [
        ("ACC-001", "Бездротова миша", "1299.00", 30),
        ("ACC-002", "USB-C адаптер", "899.00", 50),
        ("ACC-003", "Механічна клавіатура", "3299.00", 12),
    ],
    "Ноутбуки": [
        ("LAP-001", "Ноутбук Office 14", "24999.00", 8),
        ("LAP-002", "Ноутбук Pro 16", "45999.00", 0),
    ],
    "Монітори": [
        ("MON-001", "Монітор IPS 24", "5999.00", 20),
        ("MON-002", "Монітор Full HD 22", "4299.00", 0),
    ],
}
INACTIVE_SKUS = {"MON-002"}

# (email, ПІБ, місто, вулиця, індекс). Дані вигадані.
CUSTOMERS = [
    ("anna@example.com", "Анна Коваль", "Київ", "вул. Хрещатик, 10", "01001"),
    ("bohdan@example.com", "Богдан Мельник", "Львів", "вул. Зелена, 25", "79001"),
    ("olena@example.com", "Олена Шевченко", "Одеса", "вул. Садова, 8", "65001"),
]


class Command(BaseCommand):
    help = "Додати навчальні категорії, товари, клієнтів та адреси."

    @transaction.atomic
    def handle(self, *args, **options):
        for category_name, rows in CATALOG.items():
            category, _ = Category.objects.get_or_create(name=category_name)
            for sku, name, price, stock in rows:
                Product.objects.get_or_create(
                    sku=sku,
                    defaults={
                        "category": category,
                        "name": name,
                        "price": Decimal(price),
                        "stock_quantity": stock,
                        "is_active": sku not in INACTIVE_SKUS,
                    },
                )

        for email, full_name, city, street, postal_code in CUSTOMERS:
            customer, _ = Customer.objects.get_or_create(
                email=email, defaults={"full_name": full_name}
            )
            Address.objects.get_or_create(
                customer=customer, city=city, street=street, postal_code=postal_code
            )

        self.stdout.write(self.style.SUCCESS(
            f"Готово: товарів {Product.objects.count()}, "
            f"клієнтів {Customer.objects.count()}, адрес {Address.objects.count()}."
        ))
```

Django знаходить команду за назвою файла, тому запуск виглядає так:

```bash
python manage.py seed_demo
```

На порожній базі команда додає 3 категорії, 7 товарів (один неактивний, два з нульовим залишком), 3 клієнтів і 3 адреси. Email використовують домен `example.com`. Замовлень команда не створює — їх ви додасте через адмінпанель.

`get_or_create()` шукає запис за переданими полями й створює його лише тоді, коли не знайшов. Тому повторний запуск не створює копій і не скидає відредаговані ціни. `defaults` використовуються лише під час створення. `@transaction.atomic` означає: якщо в середині команди станеться помилка, жоден запис цього запуску не залишиться в базі.

Для першого замовлення знадобляться клієнтка Анна Коваль, її київська адреса та товари:


| Артикул | Товар                    | Ціна, грн | Залишок |
| -------------- | ----------------------------- | ---------------: | -------------: |
| ACC-001        | Бездротова миша |          1299,00 |             30 |
| ACC-002        | USB-C адаптер          |           899,00 |             50 |

Не прив’язуйте власні SQL-запити до припущення, що Анна завжди має `id=1`: шукайте її за email, а товар — за SKU.

## 9. Адмінпанель і вхід працівника

Замініть увесь вміст згенерованого `store/admin.py`:

```python
from django.contrib import admin

from store.models import Address, Category, Customer, Order, OrderItem, Payment, Product


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ("id", "name")
    search_fields = ("name",)


@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ("id", "sku", "name", "category", "price", "stock_quantity", "is_active")
    list_filter = ("category", "is_active")
    search_fields = ("name", "sku")
    list_select_related = ("category",)


@admin.register(Customer)
class CustomerAdmin(admin.ModelAdmin):
    list_display = ("id", "full_name", "email", "created_at")
    search_fields = ("full_name", "email")


@admin.register(Address)
class AddressAdmin(admin.ModelAdmin):
    list_display = ("id", "customer", "city", "street", "postal_code")
    search_fields = ("city", "street", "customer__full_name")
    list_select_related = ("customer",)

    def get_readonly_fields(self, request, obj=None):
        # Створену адресу не можна передати іншому клієнту.
        return ("customer",) if obj else ()


class OrderItemInline(admin.TabularInline):
    model = OrderItem
    fields = ("product", "quantity", "unit_price")
    extra = 1


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ("id", "customer", "status", "created_at")
    list_filter = ("status",)
    search_fields = ("customer__full_name", "customer__email")
    list_select_related = ("customer",)
    readonly_fields = ("created_at",)
    inlines = (OrderItemInline,)


@admin.register(Payment)
class PaymentAdmin(admin.ModelAdmin):
    list_display = ("id", "order", "amount", "status", "created_at")
    list_filter = ("status",)
    search_fields = ("order__customer__full_name",)
    list_select_related = ("order",)
```

`@admin.register(Model)` додає модель до панелі, а клас `ModelAdmin` налаштовує її сторінки:

- `list_display` — колонки у списку записів;
- `search_fields` — поля для рядка пошуку; запис `customer__full_name` означає «поле `full_name` зв’язаного клієнта»;
- `list_filter` — бічні фільтри;
- `list_select_related` — підвантажує зв’язані об’єкти одним запитом із JOIN, щоб уникнути окремого SQL-запиту для кожного рядка;
- `readonly_fields` і `get_readonly_fields()` — поля, які показуються, але не редагуються.

`TabularInline` показує позиції прямо на сторінці замовлення. `extra=1` додає один порожній рядок; стандартна кнопка дозволяє додати ще. Працівник обирає товар, кількість і вручну вводить ціну продажу. Позиції не реєструємо окремим розділом: вони існують лише в контексті замовлення.

Django Admin перевіряє основну форму та форми позицій, а запис через стандартну сторінку виконується в транзакції: якщо одна позиція невалідна, не збережеться й саме замовлення.

Створіть свій обліковий запис:

```bash
python manage.py createsuperuser
```

Django запитає ім’я, email і пароль. Пароль під час введення не відображається — це нормально. Він зберігається як хеш; у коді немає спільного навчального пароля.

Для першої перевірки використовуйте superuser. Для звичайного працівника потрібні `is_staff=True` і відповідні дозволи моделей: перегляд, додавання, редагування та видалення. Для вкладених позицій потрібні також дозволи `OrderItem`. Ознака `is_staff` сама по собі не надає цих дозволів.

## 10. Запуск проєкту та робота з адмінпанеллю

### 10.1. Запуск

Команди виконуйте в папці з `manage.py`, з активованим віртуальним середовищем. MySQL має працювати, міграції з розділу 7 — бути застосованими, навчальні дані з розділу 8 — завантаженими, а superuser із розділу 9 — створеним.

```bash
python manage.py check
python manage.py runserver
```

Відкрийте `http://127.0.0.1:8000/admin/` і увійдіть обліковим записом із `createsuperuser`. `runserver` — локальний сервер розробки. Для зупинки натисніть Ctrl+C.

### 10.2. Як користуватися адмінпанеллю

На головній сторінці в розділі «Магазин» відкрийте потрібний підрозділ: категорії, товари, клієнти, адреси, замовлення або платежі. Натисніть «Додати», заповніть поля та збережіть запис. Для редагування відкрийте запис зі списку, змініть потрібні значення й натисніть «Зберегти». Якщо форма показує помилку, виправте зазначене поле та повторіть збереження.

Якщо створюєте власні дані, дотримуйтеся порядку зв’язків: спочатку категорія й товар, потім клієнт і його адреса, далі замовлення з позиціями та платіж. У списку товарів можна шукати за назвою або SKU та фільтрувати за категорією й активністю. У розділі платежів оберіть замовлення, введіть суму й статус; це запис про платіж у навчальній базі, а не проведення банківської оплати.

Для видалення відкрийте запис і натисніть «Видалити», потім перегляньте сторінку підтвердження. Якщо запис захищений зв’язками, наприклад категорія має товари, панель не дозволить його видалити.

### 10.3. Перше замовлення через Django Admin

1. Перевірте товари та адресу Анни в адмінпанелі.
2. У розділі «Замовлення» натисніть «Додати».
3. Оберіть Анну, її адресу та статус «Нове».
4. У таблиці позицій додайте дві миші з ціною одиниці `1299.00`.
5. Стандартною кнопкою додайте ще рядок: один адаптер за `899.00`.
6. Натисніть «Зберегти». Відкрийте замовлення повторно й перевірте позиції.
7. У розділі «Платежі» додайте успішний платіж на `3497.00` для цього замовлення.

Контрольна сума:

```text
2 × 1299,00 + 1 × 899,00 = 3497,00 грн
```

Перевірте її SQL-запитом із розділу 12.3. Зміна ціни в каталозі сама собою не змінює `unit_price` старої позиції, але панель дозволяє працівнику відредагувати цю позицію вручну.

**На цьому реалізація адмінпанелі завершена.** Далі — зміна схеми, перевірка результату та підготовка до здачі.

## 11. Як змінювати схему після запуску

Припустімо, товарам потрібен опис. У `store/models/product.py` додайте поле:

```python
description = models.TextField("Опис", blank=True, default="")
```

`blank=True` дозволяє порожнє поле у формі. Для тексту тут використовуємо порожній рядок, а не два способи позначити відсутність даних (`NULL` і `""`).

```bash
python manage.py makemigrations store --name add_product_description
python manage.py sqlmigrate store 0002
python manage.py migrate
```

Номер `0002` правильний, якщо це перша зміна після початкової міграції; інакше використайте фактичний номер. Поле опису — **вправа**: щоб побачити його в списку товарів, додайте `"description"` також до `search_fields` у `ProductAdmin`.

Не редагуйте стару застосовану міграцію, щоб приховати нову зміну: створіть наступну. Додавайте до Git і модель, і новий файл міграції. Повернення до попередньої міграції може видалити дані нового поля; спочатку перевіряйте `migrate --plan` і працюйте з навчальною копією бази.

## 12. Перевірка результату

### 12.1. Конфігурація і міграції

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
```

Перша команда перевіряє конфігурацію Django, друга — чи немає змін моделей без міграцій. Вони не замінюють ручних сценаріїв нижче.

### 12.2. Ручні сценарії


| Дія                                                               | Очікуваний результат                                       |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Створити категорію та товар                  | Записи видно у браузері та DBeaver                      |
| Повторити SKU                                               | Помилка унікальності                                       |
| Задати ціну`-1`                                            | Форма відхиляє; прямий SQL також порушує CHECK |
| Вказати кількість`0` у позиції               | Помилка, замовлення не створене                    |
| Обрати для Анни адресу Богдана             | Помилка`Order.clean()` у формі замовлення              |
| Повторити товар у двох рядках               | Помилка унікальності у вкладених формах    |
| Залишити всі позиції порожніми            | Панель дозволяє чернетку без позицій          |
| Видалити категорію з товаром                | Відмова через захищений зв’язок                   |
| Змінити ціну товару після замовлення | Сума старого замовлення незмінна                 |

Для кожного сценарію зафіксуйте початкові дані, дію, очікуваний і фактичний результат. Відрізняйте перевірку форми від перевірки самої MySQL.

### 12.3. Контроль через SQL

```sql
-- Сума кожного замовлення.
SELECT o.id, SUM(oi.quantity * oi.unit_price) AS total
FROM orders AS o
JOIN order_items AS oi ON oi.order_id = o.id
GROUP BY o.id;

-- Має бути 0 після збереження через Admin.
SELECT COUNT(*) AS wrong_address_owner
FROM orders AS o
JOIN addresses AS a ON a.id = o.shipping_address_id
WHERE o.customer_id <> a.customer_id;

-- Кількість чернеток без позицій.
SELECT COUNT(*) AS empty_orders
FROM orders AS o
WHERE NOT EXISTS (
    SELECT 1 FROM order_items AS oi WHERE oi.order_id = o.id
);
```

Сума замовлення — це вартість товарів, а не фактична оплата. Платежі можуть бути частковими або невдалими. Якщо приєднати `payments` до того самого JOIN без попереднього агрегування, сума позицій помилково помножиться на кількість платежів. Для порівняння з оплатою спочатку окремо підсумуйте позиції та успішні платежі.

Для перевірки CHECK у навчальній базі виконайте команди **окремо**, щоб після помилки точно надіслати `ROLLBACK`:

```sql
START TRANSACTION;
UPDATE products SET price = -1 WHERE sku = 'ACC-001';
-- Очікуємо помилку CHECK. Після неї виконайте наступний рядок вручну:
ROLLBACK;
```

### 12.4. Одна вибірка через ORM і SQL

Запустіть `python manage.py shell`. Наступні рядки вводьте в Python-консоль, не в DBeaver:

```python
from store.models import Product

products = Product.objects.filter(is_active=True, price__gt=1000).order_by("-price")
print(products.query)
list(products.values("id", "name", "price"))
```

`filter` задає умову, `price__gt` означає `price >`, а мінус у `order_by` — сортування за спаданням. QuerySet — опис вибірки; запит виконується, коли потрібні результати, наприклад під час `list(...)`. `print(products.query)` показує згенерований SQL для навчання. Для виходу з консолі введіть `exit()`.

Еквівалентна вибірка в DBeaver:

```sql
SELECT id, name, price
FROM products
WHERE is_active = TRUE AND price > 1000
ORDER BY price DESC;
```

### 12.5. Індекс і план виконання

У моделі `Order` задано індекс за `created_at`. Перевірте:

```sql
SHOW INDEX FROM orders;
EXPLAIN ANALYZE
SELECT id, status, created_at
FROM orders
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
```

Оберіть діапазон, у якому є ваші записи. Індекс корисний не для кожного запиту: на кількох рядках MySQL може обрати повне сканування. Порівнюйте плани на достатній кількості даних, враховуйте частку відібраних рядків.

## 13. Типові проблеми


| Симптом                                          | Що перевірити                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `No module named django`                                | Активність`.venv`, результат `python -m pip show Django`                                        |
| Не встановлюється`mysqlclient`          | Системні заголовки,`pkg-config`, компілятор або wheel для обраного Python |
| `Access denied`                                         | Користувач, пароль, хост MySQL і права саме для цього підключення |
| `Can't connect`                                         | Чи запущено MySQL, правильність порту та адреси                                 |
| Помилка`DJANGO_SECRET_KEY`                       | `.env` поряд із `manage.py`, ключ замінено на згенерований                        |
| `No changes detected`, але таблиць немає | Імпорти в`models/__init__.py`, `INSTALLED_APPS`, виконання `migrate`                              |
| Конфлікт`models.py` і `models/`                | Видаліть згенерований`store/models.py`                                                         |
| `Unknown command: 'seed_demo'`                          | Файли`__init__.py` у `management/` та `management/commands/`                                               |
| Модель не видно в Admin                   | Реєстрація в`store/admin.py`, дозволи користувача                                     |
| `Table doesn't exist`                                   | Правильна база у`.env`, результат `showmigrations`                                          |
| HTTP 403 після входу                          | `is_staff` і дозволи моделей                                                                        |
| Порт 8000 зайнятий                          | `python manage.py runserver 8001` і адреса з новим портом                                       |

Не виправляйте помилку міграції видаленням усіх міграцій або таблиць навмання. Спочатку прочитайте повідомлення, перевірте базу підключення та історію `showmigrations`.
