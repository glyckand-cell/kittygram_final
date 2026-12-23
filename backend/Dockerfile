FROM python:3.12

WORKDIR /app

COPY requirements/ ./requirements/
RUN pip install -r requirements/main.txt --no-cache-dir

COPY . .

CMD ["python", "manage.py", "runserver", "0:8000"]