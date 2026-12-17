# Блогикум — часть 3

Django-проект с публикациями, категориями, изображениями, профилями и комментариями.
Неопубликованные и отложенные записи доступны автору, публичные ленты показывают
только опубликованные записи. Изменять и удалять контент может его автор.

## Запуск (Python 3.10)

Создайте и активируйте venv, затем выполните:

```bash
pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py createsuperuser
python blogicum/manage.py runserver
```

Категории и места создаются через /admin/. Регистрация: /auth/registration/.
Письма восстановления пароля сохраняются в blogicum/sent_emails/.
Проверки: `pytest`, `python blogicum/manage.py check`.
Шаблоны без изменений взяты из официального django_sprint4.
Актуальное название задания — Блогикум, часть 3. Подтверждение эквивалентности
старому CRUD Yatube не найдено.
