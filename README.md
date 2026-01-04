# Big Data Analytics (Module B)

Course materials for the **Big Data Analytics (Module B)** module, part of the Master's Degree in **Data Science** at the **University of Messina**, Italy.

> **Academic Year: 2024-25**

---

## About the Course

This module focuses on advanced Big Data analytics architectures, data warehousing, and performance benchmarking of distributed systems. The course covers NoSQL databases, columnar storage, OLAP operations, and real-time stream processing.

### Key Technologies Covered
- **Apache HBase** - Columnar NoSQL database
- **Apache Hive** - Data warehouse with SQL interface
- **Apache Kylin** - OLAP engine for Big Data
- **Apache Mahout** - Machine learning on distributed systems
- **MongoDB** - Document-based NoSQL database
- **Orion-LD** - Context broker for NGSI-LD data
- **Hadoop Ecosystem** - HDFS, MapReduce, YARN

---

## Repository Structure

```
├── README.md                    # Course overview and project guide
├── Lectures/                    # Lecture slides (PDF)
│   ├── 01-Introduction-Slides.pdf
│   ├── 02-Introduction-Slides-2.pdf
│   ├── 03-Introduction-Slides-3.pdf
│   ├── 04-Introduction-BigData-Course.pdf
│   ├── 05-BigData-Technology-Components.pdf
│   ├── 06-Virtualization-Distributed-Computing.pdf
│   ├── 07-Cloud-BigData.pdf
│   ├── 08-Operational-Databases.pdf
│   ├── 09-HBase-Installation-Shell.pdf
│   ├── 10-Hadoop-HBase-Overview.pdf
│   ├── 11-MongoDB-Tutorial.pdf
│   ├── 12-BigData-Warehouses.pdf
│   ├── 13-BigData-Analytics.pdf
│   ├── 14-Data-Analytics-Chapter.pdf
│   └── 15-Stream-BigData.pdf
```

---

## Topics Covered

1. **Introduction to Big Data Analytics** - Overview and course structure
2. **Big Data Technology Components** - Hadoop, HDFS, MapReduce
3. **Virtualization & Distributed Computing** - Cloud infrastructure
4. **Cloud & Big Data** - Cloud-based Big Data solutions
5. **Operational Databases** - NoSQL and NewSQL systems
6. **HBase** - Installation, shell commands, column families
7. **MongoDB** - Document databases and queries
8. **Big Data Warehouses** - Hive, data modeling
9. **Big Data Analytics** - Kylin, Mahout, OLAP operations
10. **Stream Processing** - Real-time Big Data processing

---

## Project Architecture

The course project involves building a Big Data analytics pipeline with the following architecture:

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              BIG DATA ANALYTICS SYSTEM                          │
├─────────────────────────────────┬───────────────────────────────────────────────┤
│           VM1 (Data Layer)      │           VM2 (Analytics Layer)               │
├─────────────────────────────────┼───────────────────────────────────────────────┤
│                                 │                                               │
│  ┌─────────────────────────┐    │    ┌─────────────────────────────────────┐   │
│  │     DATA SOURCES        │    │    │            HBase                    │   │
│  │  ┌───┐ ┌───┐ ┌───┐     │    │    │     (Column-Family Database)        │   │
│  │  │S1 │ │S2 │ │Sn │     │    │    │  ┌─────────┐ ┌─────────┐           │   │
│  │  └─┬─┘ └─┬─┘ └─┬─┘     │    │    │  │ Table 1 │ │ Table 2 │ ...       │   │
│  │    │     │     │        │    │    │  └────┬────┘ └────┬────┘           │   │
│  │    └─────┼─────┘        │    │    └───────┼──────────┼─────────────────┘   │
│  │          ▼              │    │            │          │                     │
│  │  ┌───────────────┐      │    │            ▼          ▼                     │
│  │  │   Orion-LD    │      │    │    ┌───────────────────────────────────┐   │
│  │  │ Context Broker│      │    │    │      Analytics Tools              │   │
│  │  └───────┬───────┘      │    │    │                                   │   │
│  │          │              │    │    │  ┌─────────┐  ┌─────────┐        │   │
│  │          ▼              │    │    │  │  Hive   │  │  Kylin  │        │   │
│  │  ┌───────────────────┐  │    │    │  │ SQL+OLAP│  │ SQL+OLAP│        │   │
│  │  │    Contexts       │  │    │    │  └─────────┘  └─────────┘        │   │
│  │  │ ┌────┐ ┌────┐    │  │    │    │                                   │   │
│  │  │ │ C1 │ │ C2 │ Cn │──┼────┼───▶│  ┌─────────┐                      │   │
│  │  │ └────┘ └────┘    │  │    │    │  │ Mahout  │                      │   │
│  │  └───────────────────┘  │    │    │  │Native QL│                      │   │
│  │                         │    │    │  └─────────┘                      │   │
│  │   Format: JSON/NGSI-LD  │    │    └───────────────────────────────────┘   │
│  │                         │    │                                             │
└─────────────────────────────────┴───────────────────────────────────────────────┘
```

### Architecture Components

| Component | Description | Purpose |
|-----------|-------------|---------|
| **Data Sources** | MongoDB or JSON files | Store raw data in NGSI-LD format |
| **Orion-LD** | Context Broker | Manage multiple data contexts |
| **HBase** | Column-family DB | Store contexts in tables with column families |
| **Hive** | Data Warehouse | SQL queries + OLAP operations |
| **Kylin** | OLAP Engine | SQL queries + OLAP cubes |
| **Mahout** | ML Platform | Advanced analytics with native query language |

---

## Experimental Design

The project requires performance benchmarking across different dataset sizes and query complexities.

### Dataset Configuration

```
Dataset Sizes (Scalability Testing)
───────────────────────────────────
D1 ████████████████████████████████ 100% (Full dataset)
D2 ████████████████████████         75%  (Subset of D1)
D3 ████████████████                 50%  (Subset of D2)
D4 ████████                         25%  (Subset of D3)
```

| Dataset | Size | Description |
|---------|------|-------------|
| **D1** | 100% | Complete dataset with all records |
| **D2** | ~75% | Subset of D1 |
| **D3** | ~50% | Subset of D2 |
| **D4** | ~25% | Subset of D3 |

### Query Design

| Query | Type | Tools | Description |
|-------|------|-------|-------------|
| **Q1** | Simple | Hive, Kylin | Basic aggregation |
| **Q2** | Simple | Hive, Kylin | Basic filtering |
| **Q3** | OLAP | Hive, Kylin | Complex OLAP operations |
| **Q4** | OLAP | Hive, Kylin | Advanced OLAP with cubes |

### Performance Benchmarking

```
Performance Comparison Graph (Example)

Time (ms)
    │
800 │                              ┌───┐
    │                         ┌───┐│   │
600 │                    ┌───┐│   ││   │
    │               ┌───┐│   ││   ││   │
400 │          ┌───┐│   ││   ││   ││   │
    │     ┌───┐│   ││   ││   ││   ││   │
200 │┌───┐│   ││   ││   ││   ││   ││   │
    ││   ││   ││   ││   ││   ││   ││   │
  0 │└───┘└───┘└───┘└───┘└───┘└───┘└───┘└───┘
    └─────────────────────────────────────────▶
      D4   D4   D3   D3   D2   D2   D1   D1
     Hive Kylin Hive Kylin Hive Kylin Hive Kylin
                    Dataset Size
```

**Objective**: Compare execution time of Hive vs Kylin across different dataset sizes for each query.

---

## Case Study: Smart Building

The recommended case study involves a **Smart Building** scenario with IoT sensor data:

### Data Contexts
- **Energy Consumption** - Power usage from different devices
- **Environmental Sensors** - Temperature, humidity, brightness
- **Device Status** - On/off states, operational metrics
- **Occupancy Data** - Room usage patterns

### Data Format
Data should follow the **NGSI-LD** format (JSON-based linked data):

```json
{
  "@context": "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld",
  "id": "urn:ngsi-ld:TemperatureSensor:001",
  "type": "TemperatureSensor",
  "temperature": {
    "type": "Property",
    "value": 23.5,
    "unitCode": "CEL"
  },
  "location": {
    "type": "GeoProperty",
    "value": { "type": "Point", "coordinates": [15.5, 38.2] }
  }
}
```

---

## Resources

### Official Documentation
- [Hadoop MapReduce Tutorial](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html)
- [Hadoop Single Cluster Setup](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)

### Practice Tools
- [MongoDB Playground](https://mongoplayground.net/)
- [Humongous MongoDB Playground](https://www.humongous.io/tools/playground/mongodb/new)

### Open Data Sources
- [50+ Open Data Sources (G2)](https://learn.g2.com/open-data-sources)

---

## University Information

**University of Messina (Università degli Studi di Messina)**  
Piazza Pugliatti, 1 - 98122 Messina, Italy

---

## Disclaimer

These materials are shared for educational purposes. All rights belong to their respective authors and the University of Messina.

---

## License

This repository is for personal educational use only.
