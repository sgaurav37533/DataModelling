# Data Modeling Learning Project

A comprehensive project exploring fundamental data modeling concepts, architecture patterns, and best practices for building scalable data warehouses and analytics solutions.

## 📚 Topics Covered

### 1. OLAP vs OLTP

Understanding the fundamental differences between transactional and analytical database systems:

**OLTP (Online Transaction Processing)**
- Designed for transactional operations (INSERT, UPDATE, DELETE)
- Optimized for write-heavy workloads
- Normalized data structures to minimize redundancy
- Supports high concurrency with many users
- Focus on data integrity and ACID properties
- Examples: Order processing, banking transactions, CRM systems
- Typical response time: milliseconds

**OLAP (Online Analytical Processing)**
- Designed for complex analytical queries and reporting
- Optimized for read-heavy workloads
- Denormalized data structures for query performance
- Aggregated and historical data
- Focus on query performance and insights
- Examples: Business intelligence, data warehouses, reporting systems
- Typical response time: seconds to minutes

**Key Differences:**

| Aspect | OLTP | OLAP |
|--------|------|------|
| Purpose | Day-to-day operations | Analysis and reporting |
| Data | Current, detailed | Historical, aggregated |
| Queries | Simple, frequent | Complex, ad-hoc |
| Design | Normalized (3NF) | Denormalized (Star/Snowflake) |
| Users | Many | Few (analysts, data scientists) |
| Database Size | GB to TB | TB to PB |

---

### 2. Medallion Architecture

A data organization pattern that progressively refines data through distinct layers:

**Bronze Layer (Raw Data)**
- Landing zone for raw, unprocessed data
- Exact copy of source systems
- Maintains data lineage and auditability
- Minimal transformations (append-only)
- Includes metadata (ingestion timestamp, source system)

**Silver Layer (Cleaned/Conformed Data)**
- Cleaned and validated data
- Schema enforcement and data quality checks
- Business logic applied
- Deduplication and standardization
- Ready for general analytics use
- May include some aggregations

**Gold Layer (Business-Level Aggregates)**
- Business-level aggregates and curated datasets
- Optimized for specific use cases
- Feature tables for ML
- Reports and dashboards
- Highly performant for end-users
- Often in Star or Snowflake schema

**Benefits:**
- Clear data lineage and traceability
- Incremental complexity
- Multiple teams can work on different layers
- Easy to rebuild downstream from upstream
- Supports both batch and streaming

---

### 3. ETL Transformations

**ETL (Extract, Transform, Load)** - The process of moving and transforming data from source systems to target systems.

**Extract**
- Pull data from various source systems (databases, APIs, files)
- Full load vs incremental load
- Change Data Capture (CDC) for real-time data

**Transform**
- Data cleansing (handling nulls, duplicates, outliers)
- Data standardization (formats, units, naming conventions)
- Data enrichment (joins, lookups, calculations)
- Business logic application
- Aggregations and summarizations
- Data type conversions

**Load**
- Insert data into target system (data warehouse, data lake)
- Full refresh vs incremental updates
- Partitioning strategies
- Performance optimization

**ETL vs ELT:**
- **ETL**: Transform before loading (traditional approach)
- **ELT**: Load then transform (modern cloud approach)
- ELT leverages the power of modern data warehouses for transformation

---

### 4. Star vs Snowflake Schema

Two primary dimensional modeling techniques for data warehouses:

#### Star Schema

**Structure:**
- Central fact table connected to dimension tables
- Denormalized dimension tables
- Simple, flat structure

**Advantages:**
- Simpler queries (fewer joins)
- Better query performance
- Easier to understand and navigate
- Faster aggregations
- Better for BI tools

**Disadvantages:**
- Data redundancy in dimension tables
- Larger storage requirements
- Update anomalies

**Example:**
```
        DimProduct
             |
DimCustomer - FactSales - DimTime
             |
        DimLocation
```

#### Snowflake Schema

**Structure:**
- Central fact table connected to normalized dimension tables
- Dimension tables broken into sub-dimensions
- More complex, hierarchical structure

**Advantages:**
- Reduced data redundancy
- Easier to maintain dimension tables
- Smaller storage footprint
- Better data integrity

**Disadvantages:**
- More complex queries (more joins)
- Slower query performance
- More difficult for end-users to understand

**Example:**
```
    DimProductCategory
            |
       DimProduct
            |
       FactSales
            |
        DimCity
            |
       DimState
            |
       DimCountry
```

**When to Use:**
- **Star Schema**: When query performance is critical, BI tools, simpler data models
- **Snowflake Schema**: When storage is limited, complex hierarchies, frequently changing dimensions

---

### 5. Slowly Changing Dimensions (SCD)

Techniques for handling changes to dimension data over time:

#### SCD Type 1 - Overwrite

**Approach:** Simply overwrite the old value with the new value

**Characteristics:**
- No history maintained
- Simplest to implement
- Smallest storage footprint

**Use Case:** When historical values don't matter (e.g., correcting data entry errors, updating email addresses)

**Example:**
```sql
-- Before
CustomerID | Name        | City
1          | John Smith  | Boston

-- After update
CustomerID | Name        | City
1          | John Smith  | New York
```

**Pros:**
- Simple and easy to maintain
- No additional storage needed
- Easy to understand

**Cons:**
- Historical data is lost
- Cannot track changes over time
- Cannot perform historical analysis

---

#### SCD Type 2 - Add New Row

**Approach:** Create a new row for each change, maintaining full history

**Characteristics:**
- Complete history preserved
- Multiple rows per business key
- Requires surrogate keys
- Needs effective date columns

**Use Case:** When historical tracking is critical (e.g., price changes, customer address history, product classification changes)

**Example:**
```sql
-- Before
SurrogateKey | CustomerID | Name        | City      | EffectiveDate | EndDate    | IsCurrent
1            | 100        | John Smith  | Boston    | 2023-01-01    | 2024-06-30 | 0

-- After customer moves to New York
SurrogateKey | CustomerID | Name        | City      | EffectiveDate | EndDate    | IsCurrent
1            | 100        | John Smith  | Boston    | 2023-01-01    | 2024-06-30 | 0
2            | 100        | John Smith  | New York  | 2024-07-01    | 9999-12-31 | 1
```

**Implementation Patterns:**
- **Effective/End Dates**: Track validity period
- **Current Flag**: Quickly identify current record
- **Version Number**: Track sequence of changes
- **Surrogate Key**: Unique identifier for each version

**Pros:**
- Complete audit trail
- Point-in-time analysis possible
- Can track all historical changes
- Supports temporal queries

**Cons:**
- Increased storage requirements
- More complex queries (need to filter on current flag or date range)
- ETL complexity
- Larger dimension tables

**Query Examples:**
```sql
-- Get current record
SELECT * FROM DimCustomer 
WHERE CustomerID = 100 AND IsCurrent = 1;

-- Get record as of specific date
SELECT * FROM DimCustomer 
WHERE CustomerID = 100 
  AND EffectiveDate <= '2024-05-15' 
  AND EndDate > '2024-05-15';

-- Get full history
SELECT * FROM DimCustomer 
WHERE CustomerID = 100 
ORDER BY EffectiveDate;
```

---

## 🛠️ Technologies & Tools

This project explores concepts using:
- Databricks
- Apache Spark
- SQL
- Delta Lake
- Data Warehousing best practices

## 📖 Learning Objectives

- ✅ Understand the difference between OLTP and OLAP systems
- ✅ Implement Medallion Architecture for data organization
- ✅ Design and implement ETL pipelines
- ✅ Compare Star and Snowflake schemas
- ✅ Implement SCD Type 1 and Type 2 strategies
- ✅ Apply dimensional modeling best practices
- ✅ Build scalable data warehouse solutions

## 🎯 Key Takeaways

1. **Choose the Right Model**: OLTP for transactions, OLAP for analytics
2. **Layer Your Data**: Bronze → Silver → Gold for progressive refinement
3. **Transform Strategically**: Modern cloud platforms favor ELT over ETL
4. **Schema Selection**: Star for performance, Snowflake for normalization
5. **Track Changes**: SCD Type 1 for non-critical changes, Type 2 for history

## 📚 Additional Resources

- [Kimball Group - Dimensional Modeling Techniques](https://www.kimballgroup.com/)
- [Databricks Medallion Architecture](https://www.databricks.com/glossary/medallion-architecture)
- [Star Schema vs Snowflake Schema](https://www.databricks.com/glossary/star-schema)
- [Slowly Changing Dimensions](https://en.wikipedia.org/wiki/Slowly_changing_dimension)

## 🤝 Contributing

This is a learning project. Feel free to explore, experiment, and expand on these concepts.

## 📝 License

This project is for educational purposes.

---

**Author**: Ansh Lamba YouTube Learning Series  
**Last Updated**: November 2025

