## 🔹 Цель проекта

В рамках этого проекта необходимо реализовать простейшую базу данных студентов и развернуть API, которое позволяет:
* ✅ Добавлять студентов в базу
* ✅ Получать список студентов по факультету
* ✅ Получать список уникальных курсов
* ✅ Рассчитывать средний балл по факультету

Мы будем использовать **SQLite** — это встроенная база данных, которая не требует установки.

**Конечный результат:**
У нас будет API, которое можно протестировать в браузере по адресу **http://127.0.0.1:8000/docs**.

## **1. Устанавливаем библиотеки**

📌 Что нам нужно?
Мы используем 4 ключевые библиотеки:
1. FastAPI — создаёт API на Python (📖 [Документация](https://fastapi.tiangolo.com/ru/)), ([Документация2](https://metanit.com/python/fastapi/1.1.php))
1. SQLAlchemy — управляет базой данных (📖 [Документация](https://docs.sqlalchemy.org/en/20/)), ([Документация2](https://django.fun/docs/sqlalchemy/2.0/#))
1. SQLite — встроенная база данных Python (📖 [Документация](https://metanit.com/sql/sqlite/))
1. Uvicorn — запускает сервер FastAPI (📖 [Документация](https://www.uvicorn.org/))
1. pandas — это библиотека для работы с таблицами и данными в Python.
Она удобна для чтения, обработки и анализа данных из CSV, Excel и других источников.

Устанавливаем их командой:
```sh
pip install fastapi sqlalchemy uvicorn pandas
```
## 2. Создаём базу данных

База данных — это хранилище информации. Мы создадим таблицу students, куда будем записывать:
* Имя и фамилия студента
* Факультет
* Курс
* Оценку

💡 Для управления базой данных мы используем SQLAlchemy.

### **2.1 Подключаем SQLite (database.py)**

Создаём файл database.py и пишем код для подключения к базе данных:

```Python
from sqlalchemy import create_engine # Cоздаёт подключение к базе данных
from sqlalchemy.orm import sessionmaker, declarative_base

DATABASE_URL = "sqlite:///students.db"  # Файл базы данных
engine = create_engine(DATABASE_URL, echo=True)  # Подключение

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine) #Управляет подключением (открывает/закрывает сессии) 

Base = declarative_base()  # Базовый класс для моделей данных, позволяет создавать модели данных.
```

## 3. **Создаём таблицу “Студенты”**

**Модель данных** — это структура, которая описывает, как будет выглядеть таблица в базе.

3.1 Создаём models.py (таблица students)

```Python
from sqlalchemy import Column, Integer, String
from database import Base  # Импортируем Base из database.py

class Student(Base):
    __tablename__ = "students"  # Название таблицы в базе

    id = Column(Integer, primary_key=True, index=True)  # Уникальный ID студента (уникальный ключ)
    last_name = Column(String, index=True)  # Фамилия (текст)
    first_name = Column(String, index=True)  # Имя (текст)
    faculty = Column(String, index=True)  # Факультет (текст)
    course = Column(String, index=True)  # Курс (текст)
    grade = Column(Integer)  # Оценка
```

💡 Теперь у нас есть таблица, но она пустая. Заполним её!

## **4. Загружаем данные из CSV в базу**

CSV - это файл, где данные хранятся в виде таблицы, например:
```bach
Фамилия,Имя,Факультет,Курс,Оценка
Иванов,Иван,ФПМИ,Матанализ,85
Петров,Петр,АВТФ,Теор.Механика,78
```

**4.1 Создаём main.py (запись данных в базу)**

📌 Что мы делаем на этом шаге?
* Создаём таблицу students в базе SQLite (если её ещё нет).
* Читаем данные из файла students.csv.
* Подключаемся к базе данных.
* Добавляем данные в базу, используя SQLAlchemy.
* Закрываем подключение, чтобы не держать базу открытой.

```Python
from pathlib import Path  # Работа с файловой системой
import pandas as pd  # Библиотека для работы с таблицами (CSV)
from database import engine, Base, SessionLocal  # Подключение к базе данных
from crud import StudentCRUD  # Импортируем CRUD-класс для работы с БД

# 1. Создаём таблицы в базе, если они ещё не существуют
Base.metadata.create_all(bind=engine)

# 2. Определяем путь к файлу CSV (он должен быть в папке "data/")
BASE_DIR = Path(__file__).resolve().parent  # Папка, где находится main.py
file_path = BASE_DIR / "data" / "students.csv"  # Полный путь к файлу CSV

def load_students_from_csv(file_path):
    """Функция загружает студентов из CSV-файла в базу данных"""

    # 3. Проверяем, существует ли файл
    if not file_path.exists():
        print(f"Ошибка: файл {file_path} не найден!")
        return

    # 4. Читаем CSV-файл с помощью pandas
    df = pd.read_csv(file_path)  # Загружаем данные в виде таблицы (DataFrame)

    # 5. Подключаемся к базе данных
    db = SessionLocal()  # Создаём сессию для работы с БД
    crud = StudentCRUD(db)  # Создаём объект CRUD для добавления данных

    # 6. Перебираем каждую строку в CSV-файле и добавляем её в базу
    for _, row in df.iterrows():  # `row` — это одна строка из таблицы CSV
        crud.add_student(
            last_name=row["Фамилия"],   # Фамилия студента
            first_name=row["Имя"],      # Имя студента
            faculty=row["Факультет"],   # Факультет
            course=row["Курс"],         # Курс студента
            grade=row["Оценка"]         # Оценка
        )

    #7. Закрываем подключение к базе
    db.close()
    print("Данные успешно загружены в базу!")

# 8. Загружаем студентов в базу при запуске программы
load_students_from_csv(file_path)
```

Для проверки, что данные загрузились используем команду:
```sh
sqlite3 students.db  # Открываем базу
SELECT * FROM students;  # Выводим все записи
```

## **5. Создаём класс StudentCRUD для работы с базой (crud.py)**
**CRUD** – это основные операции, которые можно выполнять с данными в базе:
* Create (Создание) – add_student()
* Read (Чтение) – get_students_by_faculty(), get_unique_courses(), get_avg_grade_by_faculty()

Класс StudentCRUD отвечает за взаимодействие между Python-кодом и базой данных.

```Python
from sqlalchemy.orm import Session  # Подключаем сессию SQLAlchemy
from models import Student  # Импортируем модель данных Student

class StudentCRUD:
    """Класс для работы с таблицей студентов в базе данных"""

    def __init__(self, db: Session):
        """Принимает объект сессии базы данных"""
        self.db = db

    def add_student(self, last_name, first_name, faculty, course, grade):
        """Добавляет нового студента в базу"""
        student = Student(
            last_name=last_name,
            first_name=first_name,
            faculty=faculty,
            course=course,
            grade=grade
        )
        self.db.add(student)  # Добавляем студента в базу
        self.db.commit()  # Подтверждаем изменения

    def get_students_by_faculty(self, faculty):
        """Возвращает список студентов по указанному факультету"""
        return self.db.query(Student).filter(Student.faculty == faculty).all()

    def get_unique_courses(self):
        """Возвращает список уникальных курсов"""
        return self.db.query(Student.course).distinct().all()

    def get_avg_grade_by_faculty(self, faculty):
        """Вычисляет средний балл студентов по факультету"""
        from sqlalchemy import func
        return self.db.query(func.avg(Student.grade)).filter(Student.faculty == faculty).scalar()
```
**Конструктор класса**
```Python
def __init__(self, db: Session):
    """Принимает объект сессии базы данных"""
    self.db = db
```
* Принимает подключение к базе данных (Session)
* Позволяет использовать это подключение во всех методах класса

**Метод add_student() – Добавление студента**
```Python
def add_student(self, last_name, first_name, faculty, course, grade):
    """Добавляет нового студента в базу"""
    student = Student(
        last_name=last_name,
        first_name=first_name,
        faculty=faculty,
        course=course,
        grade=grade
    )
    self.db.add(student)  # Добавляем студента в базу
    self.db.commit()  # Подтверждаем изменения
```
* Создаёт объект студента
* Добавляет его в базу (add())
* Сохраняет изменения (commit())

**📌 Пример использования (Добавление студента в базу):**
```Python
crud = StudentCRUD(db)
crud.add_student("Иванов", "Иван", "ФПМИ", "Матанализ", 85)
```

**Метод get_students_by_faculty() – Получение студентов по факультету**
```Python
def get_students_by_faculty(self, faculty):
    """Возвращает список студентов по указанному факультету"""
    return self.db.query(Student).filter(Student.faculty == faculty).all()
```
Выполняет SQL-запрос:
```SQL
SELECT * FROM students WHERE faculty = 'ФПМИ';
```
Возвращает список студентов с указанного факультета.

📌 Пример использования:
```Python
students = crud.get_students_by_faculty("ФПМИ")
```
Вернёт список студентов, обучающихся на ФПМИ.

**Метод get_unique_courses() – Получение списка уникальных курсов**
```Python
def get_unique_courses(self):
    """Возвращает список уникальных курсов"""
    return self.db.query(Student.course).distinct().all()
```
Выполняет SQL-запрос:
```
SELECT DISTINCT course FROM students;
```
Возвращает список всех курсов, на которых учатся студенты

📌 Пример использования:
```Python
courses = crud.get_unique_courses()
```
Вернёт, например:
```JSON
["Матанализ", "Теор.Механика", "Информатика"]
```

**Метод get_avg_grade_by_faculty() – Средний балл по факультету**
```Python
def get_avg_grade_by_faculty(self, faculty):
    """Вычисляет средний балл студентов по факультету"""
    from sqlalchemy import func
    return self.db.query(func.avg(Student.grade)).filter(Student.faculty == faculty).scalar() # Использует func.avg() для вычисления среднего балла
```
Выполняет SQL-запрос:
```SQL
SELECT AVG(grade) FROM students WHERE faculty = 'ФПМИ';
```
Возвращает одно число (средний балл)

📌 Пример использования:
```Python
avg_grade = crud.get_avg_grade_by_faculty("ФПМИ")
```
Вернёт, например: 82.5

## **6. Создаём API с FastAPI**
**API** — это способ взаимодействия с базой через интернет.
В данном примере создадим API, чтобы получать данные по ссылкам.

Создаём api.py 
Этот код создаёт веб-API с помощью FastAPI. API позволяет получать список студентов по факультету из базы данных SQLite, а именно:
1. Создаём FastAPI-приложение (FastAPI())
1. Настраиваем подключение к базе данных (SessionLocal)
1. Создаём GET-запрос (@app.get), который позволяет запрашивать список студентов по факультету
1. Используем SQLAlchemy (Session) для работы с БД
1. Возвращаем JSON-ответ, содержащий студентов

```python
from fastapi import FastAPI, Depends  # FastAPI для создания API (используется для создания веб-сервиса)
from sqlalchemy.orm import Session  # SQLAlchemy для работы с БД
from database import SessionLocal  # Подключение к базе данных
from crud import StudentCRUD  # Класс для работы со студентами (чтобы получать данные о студентах)

app = FastAPI()  # 📌 Создаём объект FastAPI (наше веб-приложение)

def get_db():
    db = SessionLocal()  # Открываем подключение к базе данных
    try:
        yield db  # Передаём сессию базы данных в API
    finally:
        db.close()  # Закрываем соединение после завершения запроса
```

**Что делает Функция get_db()?**
Эта функция используется для **управление подключением к БД**, а именно:
* Открывает сессию БД перед выполнением запроса
* Закрывает сессию БД после завершения запроса
* yield db передаёт подключение в API-функции

**Зачем это нужно?**
**Без yield db каждое API-вызов создавал бы новое подключение**
**Этот способ гарантирует, что соединение не зависнет в памяти**

Добовляем обработчик запроса /students/{faculty}
```Python
@app.get("/students/{faculty}")
def get_students(faculty: str, db: Session = Depends(get_db)):
    crud = StudentCRUD(db)  # Создаём объект для работы с БД
    students = crud.get_students_by_faculty(faculty)  # Получаем студентов по факультету

    return [
        {"last_name": s.last_name, "first_name": s.first_name, "course": s.course}
        for s in students
    ]  # Формируем JSON-ответ
```

* **@app.get("/students/{faculty}")** – создаёт GET-запрос по адресу /students/{faculty}
* **faculty: str** – параметр, который передаётся в URL (пример: /students/ФПМИ)

**db: Session = Depends(get_db)**
* Подключает базу данных к API-функции
* Depends(get_db) автоматически создаёт подключение к базе и закрывает его после запроса
* **StudentCRUD(db).get_students_by_faculty(faculty)** – получает список студентов, записанных в базе

В итоге API возвращает SON-список студентов с полями:
```JSON
[
    {"last_name": "Иванов", "first_name": "Иван", "course": "Матанализ"},
    {"last_name": "Сидорова", "first_name": "Мария", "course": "Теор.Механика"}
]
```

Для запуска API используйте команду
```sh
uvicorn api:app --reload
```

После чего его работу можно проверить в браузере http://127.0.0.1:8000/docs


