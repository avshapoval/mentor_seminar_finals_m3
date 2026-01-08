# Итоговое домашнее задание по дисциплине "Семинар наставника"

## Инфраструктура

Инфраструктура включает:
- **Trino Coordinator**
- **PostgreSQL**
- **MySQL**
- **MinIO**
- **Hive Metastore**
- **Apache Iceberg**

## Запуск

### Требования
- Docker
- Python 3.8+ с pip
- Минимум 4GB RAM для контейнеров
- Доступные порты: 3306, 5432, 8080, 9000, 9001, 9083

### Запуск инфраструктуры

**Важно**: Перед запуском нужно создать файл `.env` с конфигурацией (проект учебный, поэтому секреты в открытом виде ниже):

```bash
cat > .env << 'EOF'
# Конфигурация баз данных
POSTGRES_DB=demo_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

MYSQL_ROOT_PASSWORD=mysql
MYSQL_DATABASE=demo_db
MYSQL_USER=mysql
MYSQL_PASSWORD=mysql

# Конфигурация Trino
TRINO_HOST=trino
TRINO_PORT=8080
TRINO_USER=trino

# Конфигурация MinIO
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin

# Конфигурация Hive Metastore
METASTORE_DB=metastore
METASTORE_USER=hive
METASTORE_PASSWORD=hive
EOF
```

Затем можно запустить все сервисы:

```bash
# Запуск всех сервисов в фоновом режиме
docker-compose up -d

# Проверка статуса сервисов
docker-compose ps

# Просмотр логов всех сервисов
docker-compose logs

# Просмотр логов конкретного сервиса
docker-compose logs trino
```

Все сервисы перейдут в healthy (может занять 2-3 минуты).

### Установка Python-зависимостей

Установите необходимые пакеты локально:

```bash
pip install -r requirements.txt
```

### Точки доступа

- **Веб-интерфейс Trino**: http://localhost:8080
- **Консоль MinIO**: http://localhost:9001 (логин: `minioadmin`/`minioadmin`)

## Подробная конфигурация

### Конфигурация Trino

#### Конфигурация координатора (`trino-config/config.properties`)
```properties
coordinator=true
node-scheduler.include-coordinator=true
http-server.http.port=8080
discovery.uri=http://localhost:8080
query.max-memory=2GB
query.max-memory-per-node=1GB
query.max-total-memory-per-node=1GB
discovery-server.enabled=true
```

#### Свойства узла (`trino-config/node.properties`)
```properties
node.environment=production
node.id=ffffffff-ffff-ffff-ffff-ffffffffffff
node.data-dir=/data/trino
```

#### Конфигурация JVM (`trino-config/jvm.config`)
```
-server
-Xmx2G
-XX:InitialRAMPercentage=80
-XX:MaxRAMPercentage=80
-XX:G1HeapRegionSize=32M
-XX:+ExplicitGCInvokesConcurrent
-XX:+HeapDumpOnOutOfMemoryError
-XX:+UseG1GC
-XX:+UseGCOverheadLimit
-Djdk.attach.allowAttachSelf=true
-Djdk.nio.maxCachedBufferSize=2000000
```

### Конфигурации каталогов

#### Каталог PostgreSQL (`trino-config/catalog/postgresql.properties`)
```properties
connector.name=postgresql
connection-url=jdbc:postgresql://postgres:5432/demo_db
connection-user=postgres
connection-password=postgres
```

#### Каталог MySQL (`trino-config/catalog/mysql.properties`)
```properties
connector.name=mysql
connection-url=jdbc:mysql://mysql:3306/demo_db
connection-user=mysql
connection-password=mysql
```

#### Каталог Iceberg (`trino-config/catalog/iceberg.properties`)
```properties
connector.name=iceberg
iceberg.catalog.type=hive_metastore
hive.metastore.uri=thrift://hive-metastore:9083
iceberg.file-format=PARQUET
iceberg.compression-codec=SNAPPY
fs.native-s3.enabled=true
s3.endpoint=http://minio:9000
s3.path-style-access=true
s3.aws-access-key=minioadmin
s3.aws-secret-key=minioadmin
```

## Конфигурация сервисов

### Каталоги Trino

- `postgresql`: Подключение к базе данных PostgreSQL
- `mysql`: Подключение к базе данных MySQL
- `iceberg`: Таблицы Iceberg с бэкендом MinIO
- `system`: Системная информация Trino

### Схемы и таблицы

**Таблицы PostgreSQL:**

`trn_customers`:
```sql
CREATE TABLE trn_customers (
    customer_id BIGINT PRIMARY KEY,
    customer_name VARCHAR(255),
    email VARCHAR(255),
    created_at TIMESTAMP
);
```

`trn_orders`:
```sql
CREATE TABLE trn_orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT,
    order_ts TIMESTAMP,
    total_amount DECIMAL(10,2)
);
```

**Таблицы MySQL:**

`trn_payments`:
```sql
CREATE TABLE trn_payments (
    payment_id BIGINT PRIMARY KEY,
    order_id BIGINT,
    amount DECIMAL(10,2),
    paid_at TIMESTAMP(3),
    payment_method VARCHAR(50)
);
```

## Python-модули

### `trino_connection.py`
Утилиты подключения к Trino:
- `create_trino_connection()`: Установка подключения к Trino
- `test_catalog_connectivity()`: Тестирование всех подключений каталогов
- `execute_sql_query()`: Выполнение SQL и возврат DataFrame
- `get_catalog_tables()`: Список таблиц в каталогах
- `test_data_access()`: Проверка доступа к данным во всех каталогах

### `data_aggregation.py`
Функции агрегации и обработки данных:
- `aggregate_daily_orders()`: Ежедневные агрегации заказов из PostgreSQL
- `aggregate_daily_payments()`: Ежедневные агрегации платежей из MySQL
- `merge_dataframes_with_fillna()`: Слияние DataFrame с обработкой пропущенных значений
- `calculate_payment_coverage()`: Расчет метрик покрытия платежей
- `create_final_analytics_dataframe()`: Полный аналитический конвейер

### `visualization.py`
Функции профессиональной визуализации:
- `create_time_series_revenue_chart()`: Графики временных рядов выручки
- `create_payment_coverage_histogram()`: Гистограммы распределения покрытия
- `create_combined_analytics_dashboard()`: Комплексные дашборды
- `save_all_charts()`: Сохранение графиков в файлы

### `iceberg_storage.py`
Функции хранения Apache Iceberg:
- `create_iceberg_schema()`: Создание схем Iceberg
- `create_iceberg_table_from_dataframe()`: Создание таблиц из DataFrame
- `insert_dataframe_to_iceberg()`: Вставка данных в таблицы Iceberg
- `query_iceberg_table()`: Запросы к таблицам Iceberg
- `verify_data_persistence()`: Проверка целостности данных
- `save_analytics_to_iceberg()`: Полный рабочий процесс сохранения

## Ноутбуки

### `trino_analytics_homework.ipynb`
Основной ноутбук домашнего задания с тремя уровнями:

### Уровень 1: Подключения и исследование каталогов
- Установка подключения к Trino из Python
- Тестирование подключения ко всем каталогам (PostgreSQL, MySQL, Iceberg)
- Исследование доступных схем и таблиц
- Демонстрация межкаталоговых федеративных запросов
- Проверка доступа к данным во всех источниках

### Уровень 2: Агрегация данных и анализ
- Выполнение ежедневных агрегаций данных заказов из PostgreSQL
- Выполнение ежедневных агрегаций данных платежей из MySQL
- Слияние данных из нескольких источников с помощью pandas с правильной обработкой пропущенных значений
- Расчет метрик покрытия платежей и бизнес-KPI
- Генерация комплексных аналитических сводок

### Уровень 3: Визуализация и хранение
- Создание профессиональных визуализаций временных рядов трендов выручки
- Генерация диаграмм распределения для анализа покрытия платежей
- Построение комплексных аналитических дашбордов
- Сохранение аналитических результатов в таблицы Apache Iceberg для долгосрочного хранения
- Проверка сохранности и целостности данных