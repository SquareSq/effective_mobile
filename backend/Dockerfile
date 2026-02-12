FROM python:3.12-alpine

WORKDIR /app

# Non-root user
RUN addgroup -S app && adduser -S app -G app

COPY app.py /app/app.py

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=2s --retries=3 CMD \
  python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/', timeout=1).read()"

USER app

CMD ["python", "/app/app.py"]