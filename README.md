# Trino Analytics Homework

This project provides a complete Docker-based infrastructure for analytics homework using Trino, PostgreSQL, MySQL, and Apache Iceberg storage. The solution demonstrates federated queries, data aggregation, visualization, and long-term data storage using modern analytics tools.

## Architecture

The infrastructure includes:
- **Trino Coordinator**: Distributed SQL query engine for federated queries
- **PostgreSQL**: Source database with customers and orders data
- **MySQL**: Source database with payments data
- **MinIO**: S3-compatible object storage backend for Iceberg
- **Hive Metastore**: Metadata service for Iceberg tables
- **Apache Iceberg**: Modern table format for analytics workloads

## Quick Start

### Prerequisites
- Docker and Docker Compose installed (Docker Desktop recommended)
- Python 3.8+ with pip
- At least 4GB RAM available for containers
- Available ports: 3306, 5432, 8080, 9000, 9001, 9083

### Starting the Infrastructure

**Important**: Before starting, create the `.env` file with configuration:

```bash
# For Linux/Mac
cp .env.example .env

# Or create manually
cat > .env << 'EOF'
# Database Configuration
POSTGRES_DB=demo_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

MYSQL_ROOT_PASSWORD=mysql
MYSQL_DATABASE=demo_db
MYSQL_USER=mysql
MYSQL_PASSWORD=mysql

# Trino Configuration
TRINO_HOST=trino
TRINO_PORT=8080
TRINO_USER=trino

# MinIO Configuration
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin

# Hive Metastore Configuration
METASTORE_DB=metastore
METASTORE_USER=hive
METASTORE_PASSWORD=hive
EOF
```

Then start all services:

```bash
# Start all services in detached mode
docker-compose up -d

# Check service status
docker-compose ps

# View logs for all services
docker-compose logs

# View logs for specific service
docker-compose logs trino
```

Wait for all services to be healthy (can take 2-3 minutes).

### Installing Python Dependencies

Install the required packages locally:

```bash
pip install -r requirements.txt
```

### Running Jupyter Notebooks

Start Jupyter locally:

```bash
# Option 1: Jupyter Notebook
jupyter notebook

# Option 2: Jupyter Lab (recommended)
jupyter lab
```

### Access Points

- **Trino Web UI**: http://localhost:8080
- **MinIO Console**: http://localhost:9001 (credentials: `minioadmin`/`minioadmin`)

## Detailed Configuration

### Environment Variables (.env)

The project uses environment variables for configuration:

```bash
# PostgreSQL Configuration
POSTGRES_DB=demo_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# MySQL Configuration
MYSQL_ROOT_PASSWORD=mysql
MYSQL_DATABASE=demo_db
MYSQL_USER=mysql
MYSQL_PASSWORD=mysql

# MinIO Configuration
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin

# Hive Metastore Configuration
METASTORE_DB=metastore
METASTORE_USER=hive
METASTORE_PASSWORD=hive
```

### Trino Configuration

#### Coordinator Configuration (`trino-config/config.properties`)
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

#### Node Properties (`trino-config/node.properties`)
```properties
node.environment=production
node.id=ffffffff-ffff-ffff-ffff-ffffffffffff
node.data-dir=/data/trino
```

#### JVM Configuration (`trino-config/jvm.config`)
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

### Catalog Configurations

#### PostgreSQL Catalog (`trino-config/catalog/postgresql.properties`)
```properties
connector.name=postgresql
connection-url=jdbc:postgresql://postgres:5432/demo_db
connection-user=postgres
connection-password=postgres
```

#### MySQL Catalog (`trino-config/catalog/mysql.properties`)
```properties
connector.name=mysql
connection-url=jdbc:mysql://mysql:3306/demo_db
connection-user=mysql
connection-password=mysql
```

#### Iceberg Catalog (`trino-config/catalog/iceberg.properties`)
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

## Services Configuration

### Database Connections

**PostgreSQL:**
- Host: `postgres` (internal) / `localhost:5432` (external)
- Database: `demo_db`
- User: `postgres`
- Password: `postgres`
- Tables: `trn_customers`, `trn_orders`

**MySQL:**
- Host: `mysql` (internal) / `localhost:3306` (external)
- Database: `demo_db`
- User: `mysql`
- Password: `mysql`
- Tables: `trn_payments`

**MinIO:**
- Console: http://localhost:9001
- API: http://localhost:9000
- Access Key: `minioadmin`
- Secret Key: `minioadmin`
- Bucket: `iceberg` (auto-created)

### Trino Catalogs

- `postgresql`: PostgreSQL database connection
- `mysql`: MySQL database connection
- `iceberg`: Iceberg tables with MinIO storage backend
- `system`: Trino system information

### Sample Data Schema

**PostgreSQL Tables:**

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

**MySQL Tables:**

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

## Python Modules

The project includes several Python modules for different aspects of the analytics workflow:

### `trino_connection.py`
Connection utilities for Trino:
- `create_trino_connection()`: Establish Trino connection
- `test_catalog_connectivity()`: Test all catalog connections
- `execute_sql_query()`: Execute SQL and return DataFrame
- `get_catalog_tables()`: List tables in catalogs
- `test_data_access()`: Verify data access across catalogs

### `data_aggregation.py`
Data aggregation and processing functions:
- `aggregate_daily_orders()`: Daily order aggregations from PostgreSQL
- `aggregate_daily_payments()`: Daily payment aggregations from MySQL
- `merge_dataframes_with_fillna()`: Merge DataFrames with missing value handling
- `calculate_payment_coverage()`: Calculate payment coverage metrics
- `create_final_analytics_dataframe()`: Complete analytics pipeline

### `visualization.py`
Professional visualization functions:
- `create_time_series_revenue_chart()`: Revenue time-series charts
- `create_payment_coverage_histogram()`: Coverage distribution histograms
- `create_combined_analytics_dashboard()`: Comprehensive dashboards
- `save_all_charts()`: Save charts to files

### `iceberg_storage.py`
Apache Iceberg storage functions:
- `create_iceberg_schema()`: Create Iceberg schemas
- `create_iceberg_table_from_dataframe()`: Create tables from DataFrames
- `insert_dataframe_to_iceberg()`: Insert data into Iceberg tables
- `query_iceberg_table()`: Query Iceberg tables
- `verify_data_persistence()`: Verify data integrity
- `save_analytics_to_iceberg()`: Complete save workflow

## Notebooks

### `trino_analytics_homework.ipynb`
Main homework notebook with three levels:

**Level 1: Connections and Catalog Exploration**
- Establish Trino connections
- Test catalog connectivity
- Explore table structures
- Demonstrate cross-catalog queries

**Level 2: Data Aggregation and DataFrame Creation**
- Aggregate daily orders and payments
- Merge data with missing value handling
- Calculate payment coverage metrics
- Generate analytics summaries

**Level 3: Visualization and Iceberg Storage**
- Create professional visualizations
- Build comprehensive dashboards
- Save results to Iceberg tables
- Verify data persistence

### Test Notebooks
- `test_connection.ipynb`: Connection testing
- `test_aggregation.ipynb`: Data aggregation testing
- `test_visualization.ipynb`: Visualization testing
- `test_iceberg.ipynb`: Iceberg storage testing

## Comprehensive Troubleshooting Guide

### Common Issues and Solutions

#### 1. Services Not Starting

**Problem**: Docker services fail to start or remain unhealthy

**Solutions**:
```bash
# Check Docker is running
docker --version
docker-compose --version

# Check available ports
netstat -tulpn | grep -E ':(3306|5432|8080|9000|9001|9083)'

# Check Docker resources
docker system df
docker system prune  # Clean up if needed

# Restart Docker Desktop (if using)
# Or restart Docker daemon on Linux
sudo systemctl restart docker
```

**Port Conflicts**:
```bash
# Find processes using required ports
lsof -i :8080  # Trino
lsof -i :5432  # PostgreSQL
lsof -i :3306  # MySQL
lsof -i :9000  # MinIO API
lsof -i :9001  # MinIO Console
lsof -i :9083  # Hive Metastore

# Kill conflicting processes
sudo kill -9 <PID>
```

#### 2. Memory Issues

**Problem**: Services crash due to insufficient memory

**Solutions**:
```bash
# Check Docker memory allocation
docker stats

# Increase Docker Desktop memory limit to 4GB+
# Or adjust Trino memory settings in trino-config/config.properties:
query.max-memory=1GB
query.max-memory-per-node=512MB
query.max-total-memory-per-node=512MB

# Reduce JVM heap in trino-config/jvm.config:
-Xmx1G
```

#### 3. Connection Issues

**Problem**: Cannot connect to Trino or databases

**Solutions**:
```bash
# Wait for all services to be healthy
docker-compose ps

# Check service logs
docker-compose logs trino
docker-compose logs postgres
docker-compose logs mysql

# Test connections manually
docker exec -it trino-coordinator trino --server localhost:8080 --catalog system --schema information_schema

# Test database connections
docker exec -it trino-postgres psql -U postgres -d demo_db
docker exec -it trino-mysql mysql -u mysql -p demo_db
```

#### 4. Trino Catalog Issues

**Problem**: Catalogs not available or queries fail

**Solutions**:
```bash
# Check catalog configurations
ls -la trino-config/catalog/

# Verify catalog connectivity from Trino CLI
docker exec -it trino-coordinator trino --server localhost:8080
SHOW CATALOGS;
SHOW SCHEMAS FROM postgresql;
SHOW TABLES FROM postgresql.public;

# Check Hive Metastore connectivity
docker exec -it trino-hive-metastore netstat -tulpn | grep 9083
```

#### 5. Python/Jupyter Issues

**Problem**: Python packages not found or import errors

**Solutions**:
```bash
# Verify Python environment
python --version
pip --version

# Install requirements
pip install -r requirements.txt

# Check installed packages
pip list | grep -E '(trino|pandas|matplotlib)'

# Fix import path issues in notebooks
import sys
sys.path.append('/path/to/notebooks')
```

#### 6. Data Issues

**Problem**: No data in tables or incorrect data

**Solutions**:
```bash
# Check if initialization scripts ran
docker-compose logs postgres | grep "database system is ready"
docker-compose logs mysql | grep "ready for connections"

# Manually run initialization scripts
docker exec -it trino-postgres psql -U postgres -d demo_db -f /docker-entrypoint-initdb.d/01-create-tables.sql

# Verify data exists
docker exec -it trino-coordinator trino --server localhost:8080
SELECT COUNT(*) FROM postgresql.public.trn_customers;
SELECT COUNT(*) FROM mysql.demo_db.trn_payments;
```

#### 7. Iceberg/MinIO Issues

**Problem**: Cannot create Iceberg tables or access MinIO

**Solutions**:
```bash
# Check MinIO status
curl http://localhost:9000/minio/health/live

# Access MinIO console
# Go to http://localhost:9001
# Login: minioadmin / minioadmin

# Check Hive Metastore
docker exec -it trino-hive-metastore netstat -tulpn | grep 9083

# Test Iceberg catalog
docker exec -it trino-coordinator trino --server localhost:8080
SHOW SCHEMAS FROM iceberg;
CREATE SCHEMA IF NOT EXISTS iceberg.test;
```

#### 8. Performance Issues

**Problem**: Queries are slow or time out

**Solutions**:
```bash
# Monitor resource usage
docker stats

# Check Trino query performance
# Access Trino Web UI at http://localhost:8080
# Review query plans and execution times

# Optimize Trino configuration
# Increase parallelism in config.properties:
task.concurrency=4
task.max-worker-threads=8

# Add more memory if available:
query.max-memory=4GB
```

### Service-Specific Troubleshooting

#### PostgreSQL
```bash
# Check PostgreSQL logs
docker-compose logs postgres

# Connect to PostgreSQL
docker exec -it trino-postgres psql -U postgres -d demo_db

# Check table sizes
SELECT schemaname,tablename,attname,n_distinct,correlation FROM pg_stats;
```

#### MySQL
```bash
# Check MySQL logs
docker-compose logs mysql

# Connect to MySQL
docker exec -it trino-mysql mysql -u mysql -p demo_db

# Check table status
SHOW TABLE STATUS;
```

#### Trino
```bash
# Check Trino logs
docker-compose logs trino

# Access Trino CLI
docker exec -it trino-coordinator trino --server localhost:8080

# Check system information
SELECT * FROM system.runtime.nodes;
SELECT * FROM system.metadata.catalogs;
```

#### MinIO
```bash
# Check MinIO logs
docker-compose logs minio

# List buckets via CLI (if mc is installed)
mc ls minio/

# Check bucket policies
mc policy get minio/iceberg
```

### Recovery Procedures

#### Complete Reset
```bash
# Stop all services
docker-compose down

# Remove all volumes (WARNING: This deletes all data)
docker-compose down -v

# Remove all containers and images
docker system prune -a

# Restart from scratch
docker-compose up -d
```

#### Partial Reset
```bash
# Reset specific service
docker-compose stop trino
docker-compose rm trino
docker-compose up -d trino

# Reset databases only
docker-compose stop postgres mysql
docker volume rm trino-analytics-homework_postgres_data trino-analytics-homework_mysql_data
docker-compose up -d postgres mysql
```

### Monitoring and Logging

#### Health Checks
```bash
# Check all service health
docker-compose ps

# Individual service health
docker inspect trino-coordinator | grep Health
docker inspect trino-postgres | grep Health
```

#### Log Analysis
```bash
# Follow logs in real-time
docker-compose logs -f

# Search logs for errors
docker-compose logs | grep -i error
docker-compose logs | grep -i exception

# Export logs for analysis
docker-compose logs > system.log 2>&1
```

## Performance Tuning

### Trino Optimization
- Adjust memory settings based on available RAM
- Tune parallelism for your workload
- Use appropriate data types in queries
- Consider partitioning for large datasets

### Database Optimization
- Ensure proper indexing on join columns
- Monitor connection pool usage
- Consider read replicas for heavy read workloads

### System Resources
- Monitor CPU and memory usage
- Ensure sufficient disk space for data and logs
- Consider SSD storage for better I/O performance

## Stopping the Infrastructure

```bash
# Stop services (keeps data)
docker-compose down

# Stop and remove all data volumes
docker-compose down -v

# Stop and remove everything including images
docker-compose down -v --rmi all
```

## File Structure

```
.
├── docker-compose.yml          # Main orchestration file
├── .env                        # Environment variables
├── requirements.txt            # Python dependencies
├── README.md                   # This documentation
├── trino-config/              # Trino configuration
│   ├── config.properties      # Coordinator configuration
│   ├── node.properties        # Node configuration
│   ├── jvm.config            # JVM settings
│   └── catalog/              # Catalog configurations
│       ├── postgresql.properties
│       ├── mysql.properties
│       └── iceberg.properties
├── init-scripts/             # Database initialization
│   ├── postgres/
│   │   └── 01-create-tables.sql
│   └── mysql/
│       └── 01-create-tables.sql
└── notebooks/                # Analytics workspace
    ├── trino_connection.py   # Connection utilities
    ├── data_aggregation.py   # Data processing functions
    ├── visualization.py      # Visualization functions
    ├── iceberg_storage.py    # Iceberg storage functions
    ├── trino_analytics_homework.ipynb  # Main homework notebook
    ├── test_connection.ipynb # Connection testing
    ├── test_aggregation.ipynb # Aggregation testing
    ├── test_visualization.ipynb # Visualization testing
    └── test_iceberg.ipynb    # Iceberg testing
```

## Homework Tasks

The project demonstrates a complete analytics workflow with three progressive levels:

### Level 1: Connections and Catalog Exploration
- Establish connection to Trino from Python
- Test connectivity to all catalogs (PostgreSQL, MySQL, Iceberg)
- Explore available schemas and tables
- Demonstrate cross-catalog federated queries
- Verify data access across all sources

### Level 2: Data Aggregation and Analysis
- Perform daily aggregations on orders data from PostgreSQL
- Perform daily aggregations on payments data from MySQL
- Merge data from multiple sources using pandas with proper missing value handling
- Calculate payment coverage metrics and business KPIs
- Generate comprehensive analytics summaries

### Level 3: Visualization and Storage
- Create professional time-series visualizations of revenue trends
- Generate distribution charts for payment coverage analysis
- Build comprehensive analytics dashboards
- Save analytical results to Apache Iceberg tables for long-term storage
- Verify data persistence and integrity

## Development Guidelines

### Code Style Requirements
- Use only functions, no classes in Python code
- Include Sphinx-style docstrings for all functions
- No inline comments in code (use docstrings and markdown cells)
- Use markdown cells for explanations in notebooks
- Follow clean code practices and PEP 8 style guide

### Function Documentation Example
```python
def aggregate_daily_orders(connection: trino.dbapi.Connection) -> pd.DataFrame:
    """
    Aggregate daily orders data from PostgreSQL.
    
    Args:
        connection: Active Trino connection
        
    Returns:
        DataFrame with daily order aggregations containing:
        - dt: Date of orders
        - revenue: Total revenue for the day
        - orders_cnt: Number of orders for the day
        
    Raises:
        RuntimeError: If aggregation query fails
    """
```

### Data Processing Guidelines
- Always use proper error handling and logging
- Implement data validation and type checking
- Use pandas for data manipulation and analysis
- Handle missing values explicitly with fillna operations
- Create reusable, modular functions

## Additional Resources

### Useful Commands
```bash
# Monitor resource usage
docker stats

# View specific service logs
docker-compose logs -f trino

# Execute commands in containers
docker exec -it trino-coordinator bash
docker exec -it trino-postgres psql -U postgres -d demo_db

# Backup data
docker exec trino-postgres pg_dump -U postgres demo_db > backup.sql

# Check network connectivity
docker network ls
docker network inspect trino-analytics-homework_trino-network
```

### Learning Resources
- [Trino Documentation](https://trino.io/docs/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)

## Support and Contributing

For issues or questions:
1. Check the troubleshooting guide above
2. Review service logs for error messages
3. Ensure all prerequisites are met
4. Verify port availability and resource allocation

## License

This project is for educational purposes as part of the Trino Analytics Homework assignment.