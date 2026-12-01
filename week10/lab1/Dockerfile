# Stage 1: Builder - cài đặt dependencies vào virtual environment
FROM python:3.14-slim AS build
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Runtime - copy venv sang image sạch và chạy non-root
FROM python:3.14-slim
ENV PATH="/opt/venv/bin:$PATH"
COPY --from=build /opt/venv /opt/venv
WORKDIR /app
COPY . .

USER 65532:65532
EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]