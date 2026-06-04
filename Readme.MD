![header](./Images/Header.gif)

![SILA Logo](./Images/SILA.png)

# SILA Customer Management System

A comprehensive relational database system for managing telecom customer data, call operations, billing, services, and employee workflows.

---

## Contributors

<div align="center">

### 👥 Development Team

| Contributor | GitHub |
|---|---|
| **Mohamed Gamal** | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/Muhammed-Maklad) |
| **Farag Rady** | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/faragrady666) |
| **Menna Abdelhamed** | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/Mennatallah-Abdelhamed) |
| **Menna Mahmoud** | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/Menna-mahmoud23) |
| **Dalia Ali** | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/daliaali25) |

</div>

**Key Contributions:**
- 🏗️ Enterprise-grade database architecture with dimensional data warehouse
- 📊 16+ interactive Power BI dashboards for real-time analytics
- 📉 7+ Tableau dashboards for advanced data visualization
- 🧮 7+ Excel dashboards for self-service analytics
- 🔌 Complete ETL pipeline with SSIS packages
- 📋 6+ SSRS operational reports
- 🎯 AI-powered churn prediction modeling
- 🌐 Modern web application interface

---

## Table of Contents

- [Project Overview](#project-overview)
- [ERD & Mapping](#entity-relationship-diagram---mapping)
- [SSRS Reports](#ssrs-reports)
    1. [Agent Performance Report](#1-agent-performance-report)
    2. [Branch Performance Report](#2-branch-performance-report)
    3. [Churn Category Per Governorate Report](#3-churn-category-per-governorate-report)
    4. [Customer Offer Uptake Report](#4-customer-offer-uptake-report)
    5. [Problem Resolution Report](#5-problem-resolution-report)
    6. [Referral Source & Loyalty Report](#6-referral-source--loyalty-report)
- [SSIS ETL Packages](#ssis-etl-packages)
    1. [Dimension Tables](#dimension-tables)
    2. [Fact Tables](#fact-tables)
    3. [Bridge Tables](#bridge-tables)
- [Data Warehouse Schema](#data-warehouse-schema)
- [Power BI Dashboards](#power-bi-dashboards)
    1. [Executive Overview](#1-executive-overview)
    2. [Team Performance](#2-team-performance)
    3. [Customer 360](#3-customer-360)
    4. [Agent Champion Leaderboard](#4-agent-champion-leaderboard)
    5. [AI Churned Customer Analysis](#5-ai-churned-customer-analysis)
    6. [Complaints and Churned Customers](#6-complaints-and-churned-customers)
    7. [Customer Loyalty & NPS Analysis](#7-customer-loyalty--nps-analysis)
    8. [Offers and Services](#8-offers-and-services)
    9. [Customer Segment Analysis](#9-customer-segment-analysis)
    10. [Service Level Dashboard](#10-service-level-dashboard)
- [Tableau Dashboards](#tableau-dashboards)
    1. [Executive Overview - Billing & Revenue](#1-executive-overview---billing--revenue)
    2. [Shift & Staffing Analysis](#2-shift--staffing-analysis)
    3. [Agent Coaching Dashboard](#3-agent-coaching-dashboard)
    4. [Customer Service Excellence & Retention](#4-customer-service-excellence--retention)
    5. [Churn Analysis](#5-churn-analysis)
    6. [Churn Risk Dashboard](#6-churn-risk-dashboard)
- [Excel Dashboards](#excel-dashboards)
    1. [Call Performance Dashboard](#1-call-performance-dashboard)
    2. [Churn Analysis Dashboard](#2-churn-analysis-dashboard)
    3. [Customer Classification Dashboard](#3-customer-classification-dashboard)
    4. [Customer Satisfaction Dashboard](#4-customer-satisfaction-dashboard)
    5. [Complaints Resolution Dashboard](#5-complaints-resolution-dashboard)
    6. [Employee Productivity & Distribution Dashboard](#6-employee-productivity--distribution-dashboard)
    7. [Problem Resolution Dashboard](#7-problem-resolution-dashboard)
    

---

## Project Overview

### Problem Statement
Modern telecom companies face complex challenges in managing large-scale customer interactions, call center operations, billing processes, and customer retention. Key challenges include:

- **Data Fragmentation**: Customer data scattered across multiple systems without unified views
- **Performance Monitoring**: Difficulty tracking real-time agent and branch performance metrics
- **Churn Management**: Lack of predictive insights into customer attrition patterns and retention opportunities
- **Billing Accuracy**: Complex billing processes with multiple service charges and contract terms
- **Business Intelligence**: Limited analytics capabilities for data-driven decision making
- **Reporting Delays**: Manual reporting processes causing delays in executive insights

### Solution Overview
This **Customer Intelligence Analytics Platform** provides an integrated database and business intelligence solution to address these challenges. It enables organizations to:

- **Centralize Data**: Consolidate customer, call, billing, and operational data into a unified repository
- **Monitor Performance**: Track real-time KPIs for agents, branches, and departments
- **Predict Churn**: Identify at-risk customers and implement targeted retention strategies
- **Streamline Billing**: Automate billing processes and ensure accuracy across services
- **Enable Analytics**: Provide interactive dashboards and reports for data-driven decisions
- **Improve Operations**: Optimize call center staffing, routing, and resource allocation

### Key Business Areas
This database system is designed for a **Customer Intelligence Analytics Platform** to track and manage:

-  **Customer** profiles, accounts, and churn behavior
-  **Calls** made and logged by customers and employees
-  **Billing** details including charges, contracts, and revenue
-  **Problems & Solutions** reported during calls
-  **Employees**, departments, and call routing
-  **Locations** with geographic data
-  **Offers & Services** subscribed by customers
-  **Referrals** tracking customer acquisition sources

---

## Entity-Relationship Diagram & Mapping

### Overview
The Entity-Relationship Diagram (ERD) illustrates the complete data structure of the system using Chen Notation. It shows all entities, their attributes, and the relationships between them. The mapping diagram represents how source data is transformed and loaded into the data warehouse dimensions and fact tables.

### Purpose
- **Data Modeling**: Provides a visual representation of the database schema and entity relationships
- **Data Integration**: Maps source system data to target warehouse dimensions and facts
- **Normalization**: Ensures data integrity and eliminates redundancy through proper relationships
- **Query Optimization**: Enables efficient data retrieval and complex analytical queries
- **Documentation**: Serves as comprehensive documentation of the system architecture

### Visual Representations

![ERD.png](./Images/ERD.png)
![Mapping.png](./Images/Mapping.png)

The ERD (Chen Notation) represents all entities, their attributes, and the relationships between them.

### Key Entities:
| Entity | Description |
|---|---|
| `Customer` | Core entity holding all customer personal data |
| `Billing` | Financial records tied to each customer |
| `Call` | Each call made by a customer |
| `Call_log` | Detailed log of call activity |
| `Problem` | Issues reported in calls |
| `Solution` | Resolutions linked to problems |
| `Employee` | Staff handling calls and departments |
| `Department` | Organizational units |
| `Call Routing` | Routing centers for calls |
| `Location` | Geographic data per customer/employee |
| `Referral` | Customer referral sources |
| `Churn` | Churn prediction and scoring |
| `Offers` | Promotional offers available |
| `Services` | Telecom services available |
| `Time` | Time dimension for analysis |

---

## SSRS Reports

A collection of SQL Server Reporting Services (SSRS) reports designed to provide insights into customer behavior, call operations, employee performance, and business metrics. These interactive reports are available in **`Images/SSRS/`** folder. You will find new items and updated visualizations in this folder as the project evolves.

---

### 1. Agent Performance Report

**Description:**  
This report evaluates the performance metrics of individual call center agents. It tracks key performance indicators (KPIs) such as call handling time, call completion rates, customer satisfaction scores, and productivity levels. Useful for identifying top performers, training needs, and monitoring agent quality standards.

![Agent Performance Report](./Images/SSRS/Agent%20Performance%20Report.png)

**Key Metrics:**
- Average call handling time
- Calls completed per agent
- Call success rate
- Customer satisfaction rating
- Daily/monthly performance trends

---

### 2. Branch Performance Report

**Description:**  
This report provides performance analysis at the branch or call center location level. It compares performance across different branches, including call volume, revenue generation, customer satisfaction, and operational efficiency. Essential for regional management and branch-to-branch benchmarking.

![Branch Performance Report](./Images/SSRS/Branch%20Performance%20Report.png)

**Key Metrics:**
- Call volume per branch
- Revenue generation
- Customer satisfaction by branch
- Operational efficiency metrics
- Branch ranking and comparison

---

### 3. Churn Category Per Governorate Report

**Description:**  
This report analyzes customer churn patterns across different geographic regions (governorates). It identifies which regions have the highest churn rates, correlates churn with demographic factors, and highlights regional trends. Valuable for targeted retention strategies and geographic insights into customer loyalty.

![Churn Category Per Governorate Report](./Images/SSRS/Churn%20Category%20Per%20Governorate%20Report.png)

**Key Metrics:**
- Churn rate by governorate
- Regional customer retention rates
- Churn category breakdown
- Geographic risk analysis
- Regional trends and patterns

---

### 4. Customer Offer Uptake Report

**Description:**  
This report analyzes customer response and adoption rates for promotional offers. It tracks which customers have accepted specific offers, measures engagement levels, and identifies trends in offer uptake across different customer segments and time periods. Useful for evaluating marketing campaign effectiveness and customer interest patterns.

![Customer Offer Uptake Report](./Images/SSRS/Customer%20Offer%20Uptake%20Report.png)

**Key Metrics:**
- Total offers distributed
- Offer acceptance rate
- Customer segment analysis
- Time-based trends
- Campaign performance metrics

---

### 5. Problem Resolution Report

**Description:**  
This report tracks problem reporting and resolution processes. It monitors issue categories, resolution time, customer impact, and solution effectiveness. Helps identify recurring problems, bottlenecks in resolution processes, and areas for improvement in customer service delivery.

![Problem Resolution Report](./Images/SSRS/Problem%20Resolution%20Report.png)

**Key Metrics:**
- Problems reported and resolved
- Average resolution time
- Problem category distribution
- Resolution success rate
- Customer impact assessment

---

### 6. Referral Source & Loyalty Report

**Description:**  
This report examines customer acquisition through referrals and tracks loyalty metrics. It identifies the most effective referral sources, measures customer retention from referred customers, and provides insights into loyalty programs. Essential for understanding customer acquisition costs and long-term value of referral-based customers.

![Referral Source & Loyalty Report](./Images/SSRS/Referral%20Source%20%26%20Loyalty%20Report.png)

**Key Metrics:**
- Referral source effectiveness
- Customer retention rates
- Loyalty program participation
- Referral conversion trends
- Long-term customer value

---

## SSIS ETL Packages

A comprehensive set of SQL Server Integration Services (SSIS) ETL (Extract, Transform, Load) packages designed to automate data extraction from source systems and load it into the data warehouse. These packages handle data transformation, cleansing, and movement to dimension and fact tables. All ETL packages are available in **`Images/SSIS/`** folder showing the data flow and transformation logic.

---

### Dimension Tables

Dimension tables store descriptive attributes about entities in the data warehouse. The following SSIS packages handle dimension table population:

#### 1. SSIS Dim_Customer Package

**Description:**  
Extracts customer data from source systems and transforms it into a conformed dimension table. Handles deduplication, standardization of customer attributes, and historical tracking. Loads customer master data with attributes like demographics, contact information, and customer status.

![SSIS Dim_Customer](./Images/SSIS/SSIS%20Dim_Customer.png)

**Key Processes:**
- Customer data extraction and validation
- Deduplication and conflict resolution
- Demographic standardization
- Customer status categorization
- Historical data tracking

---

#### 2. SSIS Dim_Employee Package

**Description:**  
Manages employee dimension data including staff information, department assignments, and job roles. Tracks employee hierarchies, team structures, and organizational changes. Essential for workforce analytics and call center operations.

![SSIS Dim_Employee](./Images/SSIS/SSIS%20Dim_Employee.png)

**Key Processes:**
- Employee information extraction
- Department hierarchy mapping
- Job role standardization
- Employee status tracking
- Performance metrics loading

---

#### 3. SSIS Dim_Location Package

**Description:**  
Handles geographic dimension data including regions, governorates, branches, and call centers. Standardizes location codes and names for consistent geographic analysis across reports.

![SSIS Dim_Location](./Images/SSIS/SSIS%20Dim_Location.png)

**Key Processes:**
- Location hierarchy creation
- Geographic data standardization
- Branch and call center mapping
- Regional classification
- Location status updates

---

#### 4. SSIS Dim_Problem Package

**Description:**  
Transforms problem classification data into a structured dimension. Categorizes issues by type, severity, and problem code for consistent problem analysis and resolution tracking.

![SSIS Dim_Problem](./Images/SSIS/SSIS%20Dim%20Problem.png)

**Key Processes:**
- Problem category standardization
- Severity level assignment
- Problem code normalization
- Problem type classification
- Problem hierarchy creation

---

#### 5. SSIS Dim_Problem_Call Package

**Description:**  
Links problems to specific call instances, creating a relationship dimension for detailed problem-to-call analysis. Enables tracking which problems occur most frequently in calls.

![SSIS Dim_Problem_Call](./Images/SSIS/SSIS%20Dim_Problem_Call.png)

**Key Processes:**
- Problem-call relationship mapping
- Call-to-problem linking
- Problem occurrence tracking
- Resolution history linking
- Problem impact assessment

---

#### 6. SSIS Dim_Offer Package

**Description:**  
Manages promotional offers data including offer types, pricing, promotions periods, and offer validity. Tracks all offers available in the system with their business rules.

![SSIS Dim_Offer](./Images/SSIS/SSIS%20Dim_Offer.png)

**Key Processes:**
- Offer information extraction
- Promotion period validation
- Pricing standardization
- Offer type categorization
- Validity date tracking

---

#### 7. SSIS Dim_Service Package

**Description:**  
Loads telecom services dimension including service types, service codes, service packages, and service attributes. Supports service subscription analysis and bundling insights.

![SSIS Dim_Service](./Images/SSIS/SSIS%20Dim_Service.png)

**Key Processes:**
- Service data standardization
- Service code normalization
- Service package creation
- Service attribute mapping
- Service status tracking

---

#### 8. SSIS Dim_Churn_Reason Package

**Description:**  
Categorizes and transforms churn reason data to enable churn analysis by reason. Standardizes churn classification for identifying patterns in customer attrition.

![SSIS Dim_Churn_Reason](./Images/SSIS/SSIS%20Dim_Churn_Reason.png)

**Key Processes:**
- Churn reason standardization
- Reason code assignment
- Churn category classification
- Reason severity assessment
- Trend tracking

---

#### 9. SSIS Dim_Emp_CallLog Package

**Description:**  
Links employees to their call logs creating a relationship dimension. Tracks which employee handled each call, supporting workforce performance analysis.

![SSIS Dim_Emp_CallLog](./Images/SSIS/SSIS%20Dim_Emp_CallLpg.png)

**Key Processes:**
- Employee-call log linking
- Call assignment tracking
- Workload distribution analysis
- Performance metric calculation
- Employee activity logging

---

### Fact Tables

Fact tables contain quantitative measures and metrics for analysis. The following SSIS packages populate fact tables:

#### 1. SSIS Fact_Call Package

**Description:**  
The core fact table for call center operations. Loads all call transactions including call duration, outcomes, costs, and associated dimensions like caller, employee, and call routing.

![SSIS Fact_Call](./Images/SSIS/SSIS%20Fact_Call.png)

**Key Measures:**
- Call duration (seconds)
- Call cost
- Call status
- Call outcome
- Customer satisfaction score
- Call timestamp and duration metrics

---

#### 2. SSIS Fact_Billing Package

**Description:**  
Captures billing transactions and charges. Loads billing records including amounts, billing periods, payment status, and service charges for revenue analysis.

![SSIS Fact_Billing](./Images/SSIS/SSIS%20Fact_Billing.png)

**Key Measures:**
- Billing amount
- Charges by service
- Payment status
- Invoice date
- Revenue metrics
- Discount/surcharge tracking

---

#### 3. SSIS Fact_Churn Package

**Description:**  
Tracks customer churn events with associated metrics and reasons. Loads churn indicators, churn probability scores, and customer retention flags for predictive analysis.

![SSIS Fact_Churn](./Images/SSIS/SSIS%20Fact_Churn.png)

**Key Measures:**
- Churn indicator (yes/no)
- Churn probability score
- Days since last activity
- Customer lifetime value
- Retention risk level
- Churn prediction metrics

---

### Bridge Tables

Bridge tables handle many-to-many relationships between dimensions:

#### 1. Bridge_Cust_Services Package

**Description:**  
Creates relationship between customers and services they subscribe to. Enables analysis of service adoption, subscription trends, and customer-service combinations.

![Dim_Cust_Service(Bridge)](./Images/SSIS/Dim_Cust_Service%28Bridge%29.png)

**Key Relationships:**
- Customer-to-service mapping
- Subscription dates and status
- Service activation/deactivation
- Multiple service subscriptions per customer
- Service usage tracking

---

#### 2. Bridge_Cust_Offer Package

**Description:**  
Maps customer-offer relationships showing which customers received which offers and their response status. Enables detailed offer performance analysis by customer segment.

![Dim_Cust_Offer_Bridge](./Images/SSIS/Dim_Cust_Offer_Bridge.png)

**Key Relationships:**
- Customer-to-offer assignment
- Offer acceptance/rejection tracking
- Offer response date
- Offer validity period
- Customer segment analysis

---

#### 3. Bridge_Problem Package

**Description:**  
Related to problem-call-solution relationships in the ETL workflow. Connects problems reported during calls to their solutions, enabling resolution tracking and problem resolution effectiveness analysis.

**Key Relationships:**
- Problem-to-solution mapping
- Resolution status tracking
- Resolution time calculation
- Solution effectiveness metrics
- Problem recurrence analysis

---

## Data Warehouse Schema

The Data Warehouse Schema represents the complete dimensional model architecture of the system. This schema organizes all dimensions, facts, and their relationships into a coherent structure optimized for business analytics and reporting.

![DWH Schema](./Images/DWH%20Schema.png)

**Schema Overview:**

The data warehouse follows a **Galaxy Schema** design pattern with the following structure:

**Fact Tables (Center):**
- `Fact_Call` - Core call transactions
- `Fact_Billing` - Revenue and billing transactions
- `Fact_Churn` - Customer churn events and predictions

**Dimension Tables (Surrounding Stars):**
- `Dim_Customer` - Customer attributes and demographics
- `Dim_Employee` - Employee and staff information
- `Dim_Location` - Geographic and branch data
- `Dim_Time` - Time and date attributes for temporal analysis
- `Dim_Problem` - Problem categories and types
- `Dim_Offer` - Promotional offers
- `Dim_Service` - Telecom services
- `Dim_Payment` - Payment methods and status

**Bridge Tables (Many-to-Many Relationships):**
- `Bridge_Cust_Services` - Customer to service subscriptions
- `Bridge_Cust_Offer` - Customer to offer assignments
- `Bridge_Problem_Call` - Problem to call relationships

**Key Features:**
- Optimized for OLAP (Online Analytical Processing)
- Supports complex business queries and reporting
- Enables fast aggregations and calculations
- Degenerate dimensions for call-specific metrics
- Historical tracking and SCD (Slowly Changing Dimensions)
- Conformed dimensions for consistent business semantics

---

## Data Validation

### Overview
Data validation is a critical quality assurance layer that ensures all data entering the data warehouse meets strict quality standards and business requirements. Before data is loaded into the analytical warehouse, it undergoes comprehensive validation checks to identify and correct data quality issues.

### Data Validation Process

The validation layer performs the following critical functions:

1. **Data Completeness Checks** - Ensures all required fields contain valid data
2. **Format Validation** - Verifies data conforms to expected formats and patterns
3. **Range & Constraint Validation** - Confirms values fall within acceptable ranges
4. **Business Rule Validation** - Validates against specific business logic requirements
5. **Referential Integrity** - Ensures foreign key relationships are valid
6. **Duplicate Detection** - Identifies and flags duplicate records
7. **Outlier Detection** - Flags unusual or suspicious values for review

### Data Quality Analysis

The following visualizations show data quality assessment across key dimensions:

#### Billing Data Validation

![Billing CLTV](./Images/Data%20Validation/Billing_CLTV.png)

**Status:** Needs Transformation - CLTV (Customer Lifetime Value) shows heavily right-skewed distribution with outliers requiring normalization for predictive modeling.

![Billing Total Charges](./Images/Data%20Validation/Billing_Total_Charges.png)

**Status:** Usable with Processing - Total Charges distribution is suitable for analysis with appropriate outlier handling.

![Billing Total Revenue](./Images/Data%20Validation/Billing_Total_Revenue.png)

**Status:** Usable with Processing - Total Revenue metrics ready for analytical use after minor data transformations.

---

#### Call Log Data Validation

![Call Count Called](./Images/Data%20Validation/Call_Log_Count_Called.png)

**Status:** Good for Analysis - Call counts distribution shows normal patterns suitable for direct analysis.

![Call Phone Number](./Images/Data%20Validation/Call_Phone_Number.png)

**Status:** Good for Analysis - Phone number distribution validates correctly with no major data quality issues.

---

#### Customer Data Validation

![Customer Dependents](./Images/Data%20Validation/Customer_Dependents.png)

**Status:** Good for Analysis - Dependent counts show discrete distribution appropriate for segmentation.

![Customer Rating](./Images/Data%20Validation/Customer_Rating.png)

**Status:** Good for Analysis - Customer ratings are normally distributed and ready for analysis.

---

#### Churn Data Validation

![Churn Score](./Images/Data%20Validation/Churn_Churn_Score.png)

**Status:** Good - Churn scores show approximately normal distribution suitable for predictive modeling.

![Churn Satisfaction Score](./Images/Data%20Validation/Churn_Satisfaction_Score.png)

**Status:** Good for Analysis - Satisfaction scores show discrete/ordinal distribution valid for analysis.

---

#### Location Data Validation

![Location Latitude](./Images/Data%20Validation/Location_Latitude.png)

**Status:** Good for Analysis - Latitude coordinates show valid geographic distribution.

![Location Longitude](./Images/Data%20Validation/Location_Longitude.png)

**Status:** Good for Analysis - Longitude coordinates display approximately normal distribution.

---

#### Time Data Validation

![Time Tenure in Months](./Images/Data%20Validation/Time_Tenure_in_Months.png)

**Status:** Good - Tenure duration shows normal distribution appropriate for lifecycle analysis.

---

#### Problem Data Validation

![Problem Solved](./Images/Data%20Validation/Problem_Solved.png)

**Status:** Good for Analysis - Problem resolution status shows 70.1% resolution rate, indicating healthy problem management.

---

### Validation Rules Summary

| Data Element | Validation Rule | Status |
|---|---|---|
| Customer CLTV | Range: 0 - 80,000 | Needs Review |
| Total Charges | Range: 0 - 120,000 | Valid |
| Total Revenue | Range: 0 - 120,000 | Valid |
| Call Count | Range: 1 - 8 | Valid |
| Phone Numbers | Valid telecom format | Valid |
| Customer Rating | Range: 0 - 10 | Valid |
| Churn Score | Range: 0 - 100 | Valid |
| Satisfaction Score | Range: 1 - 5 | Valid |
| Tenure (Months) | Range: 0 - 120 | Valid |
| Problem Resolution | Binary (0/1) | Valid (70.1% resolved) |
| Latitude | Range: 24 - 31 | Valid |
| Longitude | Range: 27 - 34 | Valid |

---

## Power BI Dashboards

A comprehensive collection of interactive Power BI dashboards designed for advanced analytics and executive-level insights. These modern, interactive dashboards provide real-time data visualization and drill-down capabilities for deep analysis of business metrics, leveraging Microsoft Fabric for enterprise-scale analytics.

---

### 1. Customer 360 & AI Churned Customer Analysis

**Description:**  
Unified customer view dashboard providing comprehensive 360-degree customer insights combined with machine learning-powered churn analysis. Combines customer profile data, transaction history, service usage, billing information, and AI-driven churn predictions in a single integrated view for personalized customer service and proactive retention strategies.

**View Dashboard:** [Customer 360 & AI Churned Analysis](https://app.fabric.microsoft.com/view?r=eyJrIjoiYjliYWE5ZDAtM2UzYy00M2QyLWI3ZTgtMzM4ZTA2NDQzZjBmIiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Complete customer profile
- Purchase and service history
- Customer lifetime value (CLV)
- Interaction and engagement metrics
- Customer segmentation data
- AI-driven churn risk indicators
- Churn probability scores
- Recommended retention actions
- Loyalty program status

---

### 2. Call Performance Dashboard

**Description:**  
Comprehensive call center performance analytics dashboard tracking call operations, agent performance, and service quality metrics. Provides real-time visibility into call volume, handling times, customer satisfaction, and operational efficiency.

**View Dashboard:** [Call Performance Dashboard](https://app.fabric.microsoft.com/view?r=eyJrIjoiM2MzZDc4ODktYWExMi00Njk5LWIyY2QtNmQyZDdjMTgwYTllIiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Call volume metrics
- Average handle time (AHT)
- Call quality scores
- Agent productivity trends
- Performance benchmarks and KPIs
- Inbound/outbound call analysis
- Wait time tracking

---

### 3. Complaints, Churned Customers & Agent Champions Leaderboard

**Description:**  
Integrated analysis combining customer complaints, churn correlation, and agent performance rankings. Identifies relationships between service complaints, support issues, customer attrition, and highlights top-performing agents and sales representatives with real-time rankings and achievement tracking.

**View Dashboard:** [Complaints, Churn & Agent Champions](https://app.fabric.microsoft.com/view?r=eyJrIjoiYTE0YjYyMGMtMTRmMS00YzYxLTg0YzctZmMzOGY1NmNkODRiIiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Complaint volume and frequency
- Complaint categories and root causes
- Complaint resolution rates
- Impact on customer churn
- Complaint-to-churn correlation analysis
- Service quality indicators
- Agent performance rankings
- Sales and revenue contribution
- Customer satisfaction scores
- Call handling efficiency
- Achievement and badge tracking
- Performance improvements over time
- Team competition metrics

---

### 4. Customer Segmentation, Service Level, Revenue Leakage & Customer Risk

**Description:**  
Advanced segmentation and service performance dashboard providing deep insights into customer segments, service level agreement compliance, revenue optimization opportunities, and customer risk assessment. Enables targeted marketing strategies and identifies at-risk revenue streams.

**View Dashboard:** [Segmentation, Service Level & Risk Analysis](https://app.fabric.microsoft.com/view?r=eyJrIjoiNTNmYTRiZTYtNmIxNy00MTAwLWJmZmItOTIzNTFmMjc2MTY5IiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Customer segmentation by demographics
- Usage patterns and behaviors
- Value tier analysis
- Segment profitability
- Service level agreement (SLA) compliance
- Call wait times and queue metrics
- Service quality indicators
- Department performance comparison
- Revenue leakage analysis
- Revenue recovery opportunities
- Customer risk scoring
- High-risk customer identification
- Risk factor analysis
- Segment growth trends
- Targeted marketing opportunities

---

### 5. Offers and Services Performance Dashboard

**Description:**  
Comprehensive offers and services performance dashboard tracking promotional effectiveness and service adoption. Analyzes offer response rates, service bundling, cross-sell opportunities, and revenue impact of various promotional campaigns and service offerings.

**View Dashboard:** [Offers and Services Performance](https://app.fabric.microsoft.com/view?r=eyJrIjoiZTM3ZGZhNjQtN2E3My00ZjNlLWFhNjctMzM3Yjg3NDg4NzVkIiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Offer acceptance and response rates
- Service adoption metrics
- Revenue generated by offers
- Customer segment uptake analysis
- Service bundling trends
- Cross-sell and upsell opportunities
- Campaign effectiveness metrics
- Promotional ROI
- Service uptake trends

---

### 6. Branch Operations Dashboard

**Description:**  
Performance analytics dashboard at the branch or call center location level. Compares performance across different branches, including call volume, revenue generation, customer satisfaction, and operational efficiency. Essential for regional management and branch-to-branch benchmarking.

**View Dashboard:** [Branch Operations Dashboard](https://app.fabric.microsoft.com/view?r=eyJrIjoiNTE0MzA0MzctOGMxNi00ZmNhLTlkOGMtNThkMGZmZGUwYjE0IiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Call volume per branch
- Revenue generation by branch
- Customer satisfaction by branch
- Operational efficiency metrics
- Branch ranking and comparison
- Staffing levels and utilization
- Cost per branch
- Performance trends

---

### 7. Customer Overview, Loyalty & NPS Analysis, and Executive Overview

**Description:**  
High-level executive dashboard providing comprehensive business health metrics combined with customer loyalty insights. Delivers a complete view of business performance, customer loyalty program participation, Net Promoter Score trends, and critical success factors for C-suite decision making.

**View Dashboard:** [Executive Overview & Customer Loyalty](https://app.fabric.microsoft.com/view?r=eyJrIjoiMWRlMzk4YTEtNDAzNi00NTljLTk3MGQtNDEyMTZmMmY2NDIzIiwidCI6IjNmNGYyOGVkLTAwNWUtNGI5Ny1hNzJkLWFkNDQ4OWYzMTg1NyJ9)

**Key Metrics:**
- Overall business health indicators
- Revenue and sales trends
- Customer acquisition and retention rates
- Operational efficiency metrics
- Key performance indicators (KPIs)
- Executive summary cards and gauges
- Net Promoter Score (NPS) trends
- Customer loyalty levels
- Loyalty program participation rates
- Promoter, passive, and detractor segments
- Customer advocacy indicators
- Satisfaction progression over time
- Loyalty program ROI
- Executive dashboard with critical metrics

---

## Power BI Dashboard Showcase

A comprehensive collection of interactive Power BI dashboards designed for advanced analytics and executive-level insights. Each dashboard provides real-time data visualization and drill-down capabilities for deep analysis of business metrics.

### Power BI Dashboard Gallery

#### Executive Overview Dashboard

![Executive Overview](./Images/PowerBi/Executive%20Overview.png)

**Purpose:** High-level executive dashboard providing comprehensive business health metrics for C-suite decision making. Displays overall revenue trends, key performance indicators, and critical business metrics.

**Key Features:**
- Overall business health indicators
- Revenue and sales trends
- Customer acquisition and retention rates
- Operational efficiency metrics
- Executive summary cards and gauges

---

#### Customer 360 Dashboard

![Customer 360](./Images/PowerBi/Customer%20360.png)

**Purpose:** Unified customer view dashboard providing comprehensive 360-degree customer insights. Combines customer profile data, transaction history, service usage, and billing information.

**Key Features:**
- Complete customer profile
- Purchase and service history
- Customer lifetime value (CLV)
- Interaction and engagement metrics
- Customer segmentation data

---

#### Customer Overview Dashboard

![Customer Overview](./Images/PowerBi/Customer%20Overview.png)

**Purpose:** Detailed customer demographic and behavioral analytics dashboard. Provides insights into customer segments, usage patterns, and lifecycle stages.

**Key Features:**
- Customer demographic analysis
- Behavioral patterns and trends
- Lifecycle stage classification
- Segment profitability analysis
- Customer value distribution

---

#### AI Churned Customer Analysis

![AI Churned Customer](./Images/PowerBi/AI%20Churned%20Customer.png)

**Purpose:** Machine learning-powered churn analysis dashboard. Uses AI algorithms to identify patterns in customer attrition and recommend retention strategies.

**Key Features:**
- AI-driven churn risk indicators
- Churn probability scores
- Recommended retention actions
- Churn prediction metrics
- Risk factor analysis

---

#### Agent Champion Leaderboard

![Agent Champion Leaderboard](./Images/PowerBi/Agent%20Champion%20Leaderboard.png)

**Purpose:** Real-time agent performance rankings and achievement tracking dashboard. Highlights top-performing agents and sales representatives.

**Key Features:**
- Agent performance rankings
- Sales and revenue contribution
- Customer satisfaction scores
- Call handling efficiency
- Achievement and badge tracking
- Performance improvements over time
- Team competition metrics

---

#### Complaints and Churned Customers

![Complaints and Churned Customers](./Images/PowerBi/Complaints%20and%20Churned%20Customers.png)

**Purpose:** Integrated analysis combining customer complaints and churn correlation. Identifies relationships between service issues and customer attrition.

**Key Features:**
- Complaint volume and frequency
- Complaint categories and root causes
- Complaint resolution rates
- Impact on customer churn
- Complaint-to-churn correlation analysis
- Service quality indicators

---

#### Call Performance Dashboard

![Call Performance](./Images/PowerBi/Call%20Performance.png)

**Purpose:** Comprehensive call center performance analytics dashboard. Tracks call operations, agent performance, and service quality metrics.

**Key Features:**
- Call volume metrics
- Average handle time (AHT)
- Call quality scores
- Agent productivity trends
- Performance benchmarks and KPIs
- Inbound/outbound call analysis
- Wait time tracking

---

#### Branch Operations Dashboard

![Branch Operations](./Images/PowerBi/Branch_Operation.png)

**Purpose:** Performance analytics dashboard at branch/call center location level. Compares performance across different locations.

**Key Features:**
- Call volume per branch
- Revenue generation by branch
- Customer satisfaction by branch
- Operational efficiency metrics
- Branch ranking and comparison
- Staffing levels and utilization
- Cost per branch
- Performance trends

---

#### Team Performance Dashboard

![Team Performance](./Images/PowerBi/Team%20Performance.png)

**Purpose:** Team-level performance and productivity analytics. Visualizes team efficiency, workload distribution, and performance metrics.

**Key Features:**
- Team productivity metrics
- Individual performance within teams
- Workload distribution
- Team collaboration metrics
- Performance improvement tracking
- Team-wise efficiency comparison

---

#### Offers and Services Performance

![Offers and Services](./Images/PowerBi/Offers%20and%20Services.png)

**Purpose:** Comprehensive offers and services performance dashboard. Tracks promotional effectiveness and service adoption rates.

**Key Features:**
- Offer acceptance and response rates
- Service adoption metrics
- Revenue generated by offers
- Customer segment uptake analysis
- Service bundling trends
- Cross-sell and upsell opportunities
- Campaign effectiveness metrics
- Promotional ROI

---

#### Customer Segmentation Dashboard

![Customer Segmentation](./Images/PowerBi/Customer%20Segmentation.jpg)

**Purpose:** Advanced customer segmentation and profiling dashboard. Enables targeted marketing strategies based on behavioral and demographic analysis.

**Key Features:**
- Customer segmentation by demographics
- Usage patterns and behaviors
- Value tier analysis
- Segment profitability
- Targeted marketing opportunities
- Segment growth trends

---

#### Customer Risk Dashboard

![Customer Risk](./Images/PowerBi/Customer%20Risk.jpg)

**Purpose:** Customer risk assessment and identification dashboard. Highlights high-risk customers and at-risk revenue streams.

**Key Features:**
- Customer risk scoring
- High-risk customer identification
- Risk factor analysis
- At-risk customer prioritization
- Retention opportunity assessment
- Customer lifetime value at risk

---

#### Customer Loyalty & NPS Analysis

![Customer Loyalty & NPS](./Images/PowerBi/Customer%20Loyalty%20%26%20NPS%20Aanalysis.png)

**Purpose:** Customer loyalty program and Net Promoter Score trends dashboard. Tracks loyalty program participation and customer advocacy.

**Key Features:**
- Net Promoter Score (NPS) trends
- Customer loyalty levels
- Loyalty program participation rates
- Promoter, passive, and detractor segments
- Customer advocacy indicators
- Satisfaction progression over time
- Loyalty program ROI

---

#### Revenue Leakage Dashboard

![Revenue Leakage](./Images/PowerBi/Revenue%20Leakage.jpg)

**Purpose:** Revenue optimization and leakage analysis dashboard. Identifies revenue recovery opportunities and at-risk income streams.

**Key Features:**
- Revenue leakage analysis
- Revenue recovery opportunities
- At-risk revenue identification
- Loss prevention metrics
- Revenue optimization strategies
- Opportunity quantification

---

#### Service Level Dashboard

![Service Level](./Images/PowerBi/service%20level.jpg)

**Purpose:** Service level agreement compliance and monitoring dashboard. Tracks SLA performance and service quality indicators.

**Key Features:**
- Service level agreement (SLA) compliance
- Call wait times and queue metrics
- Service quality indicators
- Department performance comparison
- Compliance trending

---

#### Profit Analysis Dashboard

![Profit Analysis](./Images/PowerBi/profit%20Analysis.jpg)

**Purpose:** Comprehensive profitability and margin analysis dashboard. Provides deep insights into profit drivers and cost optimization opportunities.

**Key Features:**
- Profit and margin analysis
- Revenue vs. cost comparison
- Profit by segment and product
- Margin trends and forecasts
- Cost optimization opportunities

---

## Tableau Dashboards

A suite of interactive Tableau dashboards providing sophisticated data visualization and exploration capabilities. These dashboards complement the Power BI and Excel dashboards, offering alternative perspectives and analytical approaches to business intelligence.

---

### 1. Shift and Staffing Dashboard

![Shift and Staffing Dashboard](./Images/Tableau/Shift%20%26%20Staffing.png)

**Description:**  
Workforce scheduling and staffing optimization dashboard tracking shift coverage, staff utilization, and workload distribution. This comprehensive scheduling tool helps manage call center operations effectively by identifying staffing gaps and optimizing shift assignments for improved service levels. The dashboard provides real-time visibility into shift performance metrics and helps reduce overtime costs while maintaining service quality.

**View Dashboard:** [Shift and Staffing Dashboard](https://public.tableau.com/app/profile/muhammed.gamal5404/viz/ShiftandstaffingdashboardITI/ShiftStaffing?publish=yes)

**Key Metrics:**
- Shift coverage and utilization rates
- Staffing levels by shift and team
- Headcount and FTE (Full-Time Equivalent) analysis
- Workload per staff member
- Shift performance comparison
- Break and overtime tracking
- Staffing cost analysis
- Schedule adherence metrics
- Peak hour staffing analysis

---

### 2. Agent Coaching Dashboard

![Agent Coaching Dashboard](./Images/Tableau/Agent%20Coaching.png)

**Description:**  
Performance coaching and development dashboard for agent managers and supervisors. This specialized dashboard identifies coaching opportunities, tracks agent improvement initiatives, and measures development program effectiveness. It supports targeted coaching and skill development for call center agents by highlighting performance gaps and recommended development areas.

**View Dashboard:** [Agent Coaching Dashboard](https://public.tableau.com/app/profile/menna.mahmoud2642/viz/GPFINAL_17792065060320/Dashboard5?publish=yes)

**Key Metrics:**
- Individual agent development areas
- Coaching opportunity identification
- Performance improvement tracking
- Quality assurance scores
- Training program effectiveness
- Skill level assessments
- Development plans and progress
- Call quality metrics
- Customer satisfaction by agent
- Coaching session tracking

---

### 3. Billing & Revenue Summary

![Billing & Revenue Summary](./Images/Tableau/Billing%26Revenue%20Summary.png)

**Description:**  
Comprehensive billing and revenue dashboard providing high-level financial performance metrics and revenue trends. This executive-level dashboard tracks billing operations, payment collection, revenue streams by service, and financial forecasting. Essential for financial planning and revenue optimization.

**Key Metrics:**
- Total revenue and billing amounts
- Revenue by service type
- Payment collection rates and trends
- Outstanding payments analysis
- Billing cycle analysis
- Revenue trends and forecasts
- Customer billing segments
- Payment method analysis
- Margin analysis

---

### 4. Billing & Revenue Details

![Billing & Revenue Details](./Images/Tableau/Billing%20%26%20Revenue%20Details.png)

**Description:**  
Detailed financial breakdown dashboard providing granular insights into billing transactions and revenue components. Enables drill-down analysis into individual services, customer segments, and billing periods.

**Key Metrics:**
- Transaction-level billing details
- Service-wise revenue breakdown
- Customer-wise billing analysis
- Invoice details and status
- Payment tracking by customer
- Charge type analysis
- Discount and surcharge tracking
- Revenue by geographic location

---

### 5. Churn Analysis Dashboard

![Churn Analysis](./Images/Tableau/churn%20Analysis.jpg)

**Description:**  
Detailed churn pattern analysis dashboard visualizing customer attrition trends, segmentation, and contributing factors. Provides insights into why customers are leaving and identifies at-risk segments for targeted retention efforts.

**Key Metrics:**
- Historical churn rates and trends
- Customer segmentation by churn risk
- Reasons for customer churn
- Retention metrics by segment
- Predictive churn indicators
- Churn by geographic region
- Churn by customer tenure
- Service-specific churn analysis

---

### 6. Churn Risk Dashboard

![Churn Risk Dashboard](./Images/Tableau/churn%20risk.jpg)

**Description:**  
Real-time identification of at-risk customers with high probability of churning. Provides early warning indicators and risk scoring for proactive intervention. Helps retention teams prioritize outreach efforts and develop targeted win-back strategies for high-value at-risk customers.

**View Dashboard:** [Churn Risk Dashboard](https://public.tableau.com/app/profile/dalia.ali2854/viz/churnriskdashbord/final2?publish=yes)

**Key Metrics:**
- Customer churn risk scoring
- High-risk customer identification and ranking
- Early warning indicators
- Risk factor analysis and drivers
- At-risk customer prioritization
- Retention opportunity assessment
- Customer lifetime value at risk
- Recommended intervention strategies
- Risk segment profiling

---

### 7. Customer Service Excellence & Retention

![Customer Service Excellence](./Images/Tableau/Customer%20Service%20Excellence%20%26%20Retention%20Dashboard.jpg)

**Description:**  
Comprehensive customer service performance dashboard combining service quality metrics with retention analysis. Tracks customer satisfaction, service level compliance, and loyalty indicators to identify opportunities for improving customer experience and reducing churn.

**Key Metrics:**
- Customer satisfaction scores
- Service quality indicators
- First contact resolution rates
- Response and resolution times
- Customer effort score
- Complaint handling metrics
- Loyalty program metrics
- Customer lifetime value trends
- Service performance by department
- Retention program effectiveness

---

## Excel Dashboards

A collection of interactive Excel dashboards for real-time data visualization and business intelligence. These self-service dashboards provide stakeholders with immediate access to key metrics and performance indicators. All dashboards are available in the **`Images/Excel/`** folder with detailed documentation in **`Excel/README.md`**.

---

### 1. Call Performance Dashboard

**Description:**  
Comprehensive dashboard for monitoring call center agent performance metrics. Provides real-time visibility into individual and team performance with interactive filters for date ranges, departments, and agents. Helps managers identify top performers, spot performance issues, and track improvement initiatives.

![Calls Performance Dashboard](./Images/Excel/Calls%20Performance.png)

**Key Metrics:**
- Call volume metrics
- Average handle time (AHT)
- Call quality scores
- Agent productivity trends
- Performance benchmarks and KPIs

---

### 2. Churn Analysis Dashboard

**Description:**  
Analyzes customer churn patterns and trends to identify at-risk customers. This interactive dashboard visualizes churn rates, customer segmentation by risk level, and reasons for customer attrition. Essential for developing targeted retention strategies.

![Churn Analysis Dashboard](./Images/Excel/Churn%20Analysis%20.png)

**Key Metrics:**
- Churn rate trends over time
- Customer segmentation by churn risk
- Reasons for customer churn
- Retention metrics
- Predictive churn indicators

---

### 3. Customer Classification Dashboard

**Description:**
Segments customers into meaningful categories based on behavioral and demographic patterns. This dashboard enables data-driven customer stratification for targeted marketing and service delivery strategies. It classifies customers into value tiers (High-value, Medium, Low-value) and lifecycle stages for targeted engagement and resource allocation.

**Classification Methodology:**
- **High-Value Customers**: Top 20% by revenue contribution and lifetime value with premium support priority
- **Medium-Value Customers**: Core profitable segment with standard service levels
- **Low-Value Customers**: Growth opportunity segment requiring targeted engagement strategies

**Key Metrics:**
- Customer segmentation (High-value, Medium, Low-value)
- Lifecycle stage classification (New, Active, At-Risk, Dormant, Churned)
- Purchase frequency analysis and trends
- Customer lifetime value (CLV) metrics and distribution
- Segment profiling and characteristics
- Revenue contribution by segment
- Growth potential analysis
- Risk assessment by segment

**Use Cases:**
- Personalized marketing campaigns by segment
- Sales resource allocation optimization
- Customer service prioritization
- Product and offer recommendations
- Retention strategy customization
- Pricing optimization by segment

---

### 4. Customer Satisfaction Dashboard

**Description:**
Tracks and visualizes customer satisfaction metrics and feedback across multiple touchpoints. Monitors satisfaction trends, identifies service improvement areas, and measures the impact of quality initiatives.

![Customer Satisfaction Dashboard](./Images/Excel/Customer%20Satisfication.png)

**Key Metrics:**
- Net Promoter Score (NPS) trends
- Customer satisfaction scores (CSAT)
- Survey response rates
- Satisfaction by service type
- Feedback sentiment analysis

---

### 5. Complaints Resolution Dashboard

**Description:**
Comprehensive dashboard for tracking and monitoring customer complaint handling and resolution processes. Provides visibility into complaint volume, resolution times, satisfaction recovery, and support team performance across complaint categories.

![Complaints Resolution Dashboard](./Images/Excel/Complaints%20Resolution.png)

**Key Metrics:**
- Complaint volume and trends
- Complaint categories and distribution
- Resolution time tracking
- First contact resolution (FCR) rates
- Customer satisfaction recovery
- Support team performance metrics
- Complaint escalation analysis

---

### 6. Employee Productivity & Distribution Dashboard

**Description:**
Provides detailed workforce analytics and productivity insights for workforce planning and optimization. Visualizes workload distribution, shift performance, and team efficiency metrics across departments.

![Employee Productivity Dashboard](./Images/Excel/Employee%20Productivity%20%26%20Distribution%20.png)

**Key Metrics:**
- Employee productivity metrics
- Workload distribution across team members
- Shift-wise performance analysis
- Headcount and staffing levels
- Department-wise productivity comparison
- Utilization rates

---

### 7. Problem Resolution Dashboard

**File:** `Personal resolution dashboard.xlsx`

**Preview:** `Personal resolution dashboard.png`

**Description:**
Monitors problem reporting and resolution processes with focus on efficiency and effectiveness. Tracks issue resolution times, identifies bottlenecks, and measures support team performance across problem categories.

![Problem Resolution Dashboard](./Images/Excel/Personal%20resolution%20dashboard.png)

**Key Metrics:**
- Problem resolution time (PRT)
- First-call resolution (FCR) rates
- Problem categories and distribution
- Resolution rates by problem type
- Average time to resolution trends
- Support team performance metrics

---


## Web Application Interface

The telecom customer management system features a modern web application with intuitive user interface for managing customer data, calls, billing, and operations.

### Application Demo Video

📹 **[Watch Application Demo Video](./Images/WebApp/APP.mp4)** - Complete walkthrough of the web application interface, features, and functionality.

---

### Application Screenshots Gallery

#### Main Dashboard and Navigation

![Web App Main Screen](./Images/WebApp/Screenshot%202026-05-21%20001820.png)

**Features:** Central hub displaying key operational metrics, quick access to main functions, and real-time performance indicators. Provides easy navigation to customer management, billing, reports, and settings modules.

---

#### Customer Management Interface

![Customer Management](./Images/WebApp/Screenshot%202026-05-21%20001812.png)

**Features:** Comprehensive customer data management interface with search, filtering, and profile editing capabilities. Displays customer information, service subscriptions, and account status.

---

#### Call Management and Logging

![Call Management](./Images/WebApp/Screenshot%202026-05-21%20001713.png)

**Features:** Call logging and tracking interface allowing staff to record call details, duration, outcomes, and customer interactions. Supports real-time call status updates.

---

#### Billing and Invoice Management

![Billing Interface](./Images/WebApp/Screenshot%202026-05-21%20001704.png)

**Features:** Billing operations module for generating invoices, tracking payments, and managing billing cycles. Displays billing history and payment status.

---

#### Service and Offer Management

![Services Management](./Images/WebApp/Screenshot%202026-05-21%20001650.png)

**Features:** Interface for managing telecom services and promotional offers. Allows configuration of service packages, pricing, and offer eligibility rules.

---

#### Problem and Solution Tracking

![Problem Tracking](./Images/WebApp/Screenshot%202026-05-21%20001641.png)

**Features:** Problem ticketing system for tracking customer issues and their resolution progress. Links problems to calls and solutions.

---

#### Employee and Department Management

![Employee Management](./Images/WebApp/Screenshot%202026-05-21%20001632.png)

**Features:** HR and organizational management interface for employee profiles, department assignments, and team structures.

---

#### Reporting and Analytics

![Reports Module](./Images/WebApp/Screenshot%202026-05-21%20001621.png)

**Features:** Built-in reporting module providing real-time data export and custom report generation from operational data.

---

#### System Settings and Configuration

![Settings Interface](./Images/WebApp/Screenshot%202026-05-21%20001613.png)

**Features:** Administrative settings for user management, system configuration, and integration options.

---

#### Data Analytics Dashboard

![Analytics View](./Images/WebApp/Screenshot%202026-05-21%20001603.png)

**Features:** Embedded analytics dashboard showing real-time KPIs and operational metrics within the application.

---

#### Search and Filter Interface

![Search Interface](./Images/WebApp/Screenshot%202026-05-21%20001543.png)

**Features:** Advanced search and filtering interface for querying customer data, calls, and transactions across the system.

---