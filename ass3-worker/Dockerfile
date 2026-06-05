FROM python:3-slim

WORKDIR /app

RUN pip install pika redis

COPY worker.py .

ENV PYTHONUNBUFFERED=1

ENTRYPOINT [ "python", "./worker.py" ]
