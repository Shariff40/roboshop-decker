FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY *.py .
COPY requirements.txt .
CMD ["gunicorn", "--config", "gunicorn.conf.py", "payment:app", "--no-control-socket", "payment:app"]