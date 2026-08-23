# CommercePulse Analytics

> A customer intelligence and Reverse ETL platform that transforms raw e-commerce data into customer segments, Customer 360 profiles, and personalized campaign recommendations.

## Overview

CommercePulse Analytics is a data engineering and analytics project designed to help businesses better understand their customers and act on those insights.

The platform extracts customer, product, and order data from PostgreSQL, processes it through analytics pipelines, creates customer segments and Customer 360 profiles, identifies potential churn risks, enriches customer data with holiday information, and generates personalized marketing campaign recommendations.

The final insights are stored in an analytics database and synchronized with Monday.com CRM using its GraphQL API.

## What Does This Project Do?

The project answers important business questions such as:

- Who are the most valuable customers?
- Which customers are at risk of churning?
- Who are new, returning, or VIP customers?
- How much has each customer spent over their lifetime?
- How frequently does each customer make purchases?
- Which product category does a customer prefer?
- Which customers should receive a win-back campaign?
- Which upcoming holiday or event can be used for a marketing campaign?

Instead of leaving this information in raw database tables, CommercePulse transforms it into actionable customer intelligence.

## How It Works

```text
         Raw E-Commerce Data
                 |
                 v
        PostgreSQL Staging DB
                 |
                 v
        Apache Airflow Pipeline
                 |
       +---------+----------+
       |                    |
       v                    v
Customer Segmentation    Customer 360
       |                    |
       +---------+----------+
                 |
                 v
       Holiday Data Enrichment
                 |
                 v
     Campaign Recommendation Engine
                 |
                 v
        Analytics PostgreSQL DB
                 |
                 v
       Monday.com CRM Integration
```

## Key Features

### Customer Segmentation

Customers are classified based on their purchasing behavior.

Typical segments include:

- **New Customer** – Recently acquired customers
- **Returning Customer** – Customers with repeat purchases
- **VIP Customer** – High-value customers
- **At-Risk Customer** – Customers who may have stopped purchasing

### Customer 360 Profiles

The platform creates a complete analytical view of each customer.

A Customer 360 profile can include:

- Customer identity information
- Total number of orders
- Customer lifetime value
- Average order value
- Purchase frequency
- Last purchase date
- Preferred product category
- Customer segment
- Churn risk indicators

### Holiday and Event Enrichment

The pipeline retrieves holiday information from external APIs.

This information can be used to connect customer behavior with upcoming events and marketing opportunities.

### Campaign Recommendations

The project combines customer analytics with business rules to recommend campaigns.

Example logic:

| Customer Situation | Recommended Action |
|---|---|
| High-value customer at risk | Premium Win-Back Campaign |
| Regular customer at risk | Win-Back Campaign |
| New customer | Welcome Offer |
| Returning customer | Seasonal Discount |
| High-potential customer | VIP Upgrade Offer |

### Reverse ETL

After generating customer insights, the platform synchronizes the data with Monday.com.

This allows business teams to access analytics directly inside their CRM or operational workflow instead of manually exporting and importing CSV files.

## Tech Stack

### Programming and Data Processing

| Technology | Purpose |
|---|---|
| Python 3.11 | Main programming language |
| Pandas | Data transformation and analytics |
| NumPy | Numerical data processing |

### Data Engineering

| Technology | Purpose |
|---|---|
| Apache Airflow 2.9.3 | Pipeline orchestration and scheduling |
| Airflow DAGs | Define and manage data workflows |
| Python ETL | Extract, transform, and load operations |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL 15 | Stores staging and analytics data |
| SQLAlchemy | Python database ORM and abstraction |
| psycopg2 | PostgreSQL database connectivity |

### External APIs

| Technology | Purpose |
|---|---|
| Monday.com GraphQL API | Synchronizes customer insights with CRM |
| Calendarific API | Retrieves holiday and event information |
| Nager.Date API | Holiday data fallback |
| Requests | HTTP API communication |

### DevOps

| Technology | Purpose |
|---|---|
| Docker | Containerizes application services |
| Docker Compose | Runs the complete local environment |

### Testing and Configuration

| Technology | Purpose |
|---|---|
| Pytest | Automated testing |
| python-dotenv | Environment variable management |

## Data Pipeline

The analytics workflow is orchestrated using Apache Airflow.

### Step 1: Extract Data

The pipeline retrieves raw data from PostgreSQL staging tables.

The main data sources include:

- Customers
- Products
- Orders

### Step 2: Transform Data

Python and Pandas are used to clean, aggregate, and transform the raw data.

Examples include:

- Calculating customer lifetime value
- Counting customer orders
- Calculating purchase frequency
- Identifying preferred product categories
- Measuring recency of purchases

### Step 3: Customer Segmentation

Customers are grouped based on their purchasing behavior and business rules.

### Step 4: Customer 360 Generation

The transformed information is combined to create a complete customer profile.

### Step 5: Holiday Enrichment

The system fetches holiday information from external APIs and adds relevant context for marketing decisions.

### Step 6: Campaign Recommendation

Business rules combine:

```text
Customer Segment
        +
Customer Lifetime Value
        +
Purchase Behavior
        +
Churn Risk
        +
Upcoming Holiday
        =
Campaign Recommendation
```

### Step 7: Store Analytics Results

The final analytical data is written to PostgreSQL.

### Step 8: Reverse ETL to Monday.com

Selected customer insights are synchronized with Monday.com through its GraphQL API.

## Project Structure

```text
CommercePulse-Analytics/
├── dags/                       # Apache Airflow DAGs
├── src/
│   ├── ingestion/              # Data extraction
│   ├── transformation/         # Data transformation logic
│   ├── segmentation/           # Customer segmentation
│   ├── customer_360/           # Customer profile generation
│   ├── campaigns/              # Campaign recommendation logic
│   ├── integrations/           # Monday.com and holiday APIs
│   └── database/               # PostgreSQL operations
├── tests/                      # Automated tests
├── docker/                     # Container configuration
├── docker-compose.yml          # Local environment setup
├── requirements.txt            # Python dependencies
└── .env.example                # Environment variable template
```

## Installation

### Prerequisites

Install:

- Python 3.11+
- Docker
- Docker Compose

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd CommercePulse-Analytics
```

### 2. Configure Environment Variables

Create a `.env` file based on the example configuration.

Example:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=commercepulse

MONDAY_API_TOKEN=your_monday_api_token
CALENDARIFIC_API_KEY=your_calendarific_api_key
```

### 3. Start the Infrastructure

```bash
docker compose up --build
```

This starts the required services, including PostgreSQL and Apache Airflow.

### 4. Access Airflow

After the services start, open the Airflow interface using the port configured in `docker-compose.yml`.

From the Airflow UI, you can:

- View available DAGs
- Trigger the analytics pipeline
- Monitor task execution
- Review pipeline logs

## Reverse ETL Workflow

Traditional ETL usually follows this direction:

```text
Operational Systems → Data Warehouse
```

CommercePulse also performs Reverse ETL:

```text
Analytics Database → Monday.com CRM
```

This means the customer intelligence generated by the pipeline is sent back into a business tool where marketing and sales teams can use it directly.

## Example Use Case

Suppose the system identifies a customer who:

- Has placed several orders in the past
- Has a high lifetime value
- Has not purchased recently
- Has an upcoming seasonal holiday

The pipeline could classify this customer as:

```text
Segment: At-Risk VIP
```

And recommend:

```text
Campaign: Premium Win-Back Offer
```

This information can then be synchronized to Monday.com for the business team to act on.

## Short Project Explanation

> CommercePulse Analytics is a customer intelligence and Reverse ETL platform that transforms raw e-commerce data into actionable business insights. Apache Airflow orchestrates the data pipeline, while Python, Pandas, and PostgreSQL are used for customer segmentation and Customer 360 analysis. The system identifies churn risk, calculates customer lifetime value, enriches data with holiday information, and generates personalized campaign recommendations. Finally, the insights are synchronized with Monday.com CRM through its GraphQL API.

## Tech Stack

> **Python 3.11, Apache Airflow, PostgreSQL, Pandas, NumPy, SQLAlchemy, psycopg2, Monday.com GraphQL API, Calendarific API, Nager.Date API, Docker, Docker Compose, Pytest, Requests, and python-dotenv.**

## In One Line

> **A data engineering platform that converts raw e-commerce data into customer intelligence and personalized marketing recommendations, then pushes those insights into a CRM using Reverse ETL.**

## License

This project is licensed under the terms specified in the repository's `LICENSE` file.
