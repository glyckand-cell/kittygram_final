FROM python:3.12
WORKDIR /app
RUN pip install gunicorn==25.3.0
COPY requirements/ ./requirements/
RUN pip install -r requirements/main.txt
COPY . .
CMD ["python", "manage.py", "runserver", "0:8000"]