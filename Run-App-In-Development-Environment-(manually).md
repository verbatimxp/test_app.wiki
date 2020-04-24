## 1)Клонируем репо:
* git clone https://github.com/verbatimxp/test_app.git

## 2)Cоздаем виртуальное окружение (нужен python 3.6+):
*   python3 -m venv test_app
*   source test_app/bin/activate

## 3)Устанавливаем зависимости:
*  cd test_app/
*  pip install -r requirements.txt

## 4) Настраиваем postgres:
### * Создаем Роль:
 *   name:pushes_user
 *   password:pushes_test
### * Создаем базу: 
 *   name:pushes_db
 *   role:pushes_user

## 5)Инициализируем базу данных и создаем админа:
*   python manage.py migrate
*   python manage.py createsuperuser

## 6)Запускаем локальный сервер:
*   python manage.py runserver






