## 📊 Project Overview

This is a **complete end-to-end data analytics project** that simulates a real-world business scenario: analyzing WhatsApp marketing campaign performance for an e-commerce company. The project demonstrates the full data analytics lifecycle from dataset creation to dashboard design and business insights.

**Project Scope:**
- 5,000+ customers
- 15 marketing campaigns
- 12,000+ message interactions
- ₹1.3M+ in revenue tracked
- 3-page interactive Power BI dashboard

---

## 🎯 Business Problem

### Context
An e-commerce company uses WhatsApp as its primary marketing channel to promote products, engage customers, and drive sales. The marketing team runs multiple campaigns throughout the year but lacks data-driven insights to optimize performance.

### Objectives
1. **Measure Campaign Effectiveness** - Which campaigns generate the highest ROI?
2. **Optimize Marketing Budget** - Where should we allocate resources?
3. **Improve Customer Engagement** - How can we increase conversion rates?
4. **Segment Analysis** - Which customer segments are most valuable?
5. **Revenue Maximization** - How can we increase revenue per campaign?

### Key Stakeholders
- **Marketing Manager** - Campaign strategy and optimization
- **Sales Director** - Revenue targets and forecasting
- **CFO** - ROI analysis and budget justification
- **Data Analytics Team** - Insights and reporting

---

## 🛠️ Technologies Used

### Programming & Scripting
- **Python 3.8+** - Data generation, cleaning, analysis
  - pandas - Data manipulation
  - numpy - Numerical operations
  - datetime - Date handling
  - random - Synthetic data generation

### Database & Querying
- **SQL** (MySQL/PostgreSQL compatible)
  - Complex joins and aggregations
  - Window functions
  - CTEs (Common Table Expressions)
  - Production-ready queries

### Visualization
- **Power BI Desktop**
  - Interactive dashboards
  - DAX measures
  - Custom visuals
  - Mobile layouts

### Documentation
- **Markdown** - All documentation
- **Git** - Version control

---

## 🏗️ Data Architecture

### Entity Relationship Diagram

```
┌─────────────────┐
│   CUSTOMERS     │
├─────────────────┤
│ customer_id (PK)│──┐
│ name            │  │
│ city            │  │
│ signup_date     │  │
│ segment         │  │
│ age             │  │
│ gender          │  │
└─────────────────┘  │
                     │
                     │    ┌─────────────────┐
                     │    │   CAMPAIGNS     │
                     │    ├─────────────────┤
                     │    │ campaign_id (PK)│──┐
                     │    │ campaign_name   │  │
                     │    │ campaign_type   │  │
                     │    │ start_date      │  │
                     │    │ end_date        │  │
                     │    │ budget          │  │
                     │    │ target_segment  │  │
                     │    └─────────────────┘  │
                     │                          │
                     │    ┌─────────────────────┴────┐
                     └────│     MESSAGES             │
                          ├──────────────────────────┤
                          │ message_id (PK)          │
                          │ customer_id (FK)         │
                          │ campaign_id (FK)         │
                          │ sent_date                │
                          │ delivered (0/1)          │
                          │ opened (0/1)             │
                          │ clicked (0/1)            │
                          │ converted (0/1)          │
                          │ revenue                  │
                          └──────────────────────────┘
```

### Data Flow

```
1. DATA GENERATION           2. DATA CLEANING              3. ANALYSIS
   ↓                            ↓                             ↓
[Python Script]            [Python/Pandas]              [SQL Queries]
   ↓                            ↓                             ↓
Raw CSV Files      →       Cleaned CSV Files      →      Insights
   ↓                            ↓                             ↓
5K customers               Feature Engineering          Power BI
15 campaigns               Analytical Datasets          Dashboard
12K messages               Quality Checks
```

---

## ⭐ Key Features

### 1. Realistic Synthetic Data
- ✅ 12,000+ message records with realistic patterns
- ✅ Indian market context (cities, names, festivals)
- ✅ Proper funnel logic (can't click without opening)
- ✅ Seasonal revenue patterns
- ✅ Segment-based behavior differences

### 2. Comprehensive Data Cleaning
- ✅ Data type corrections
- ✅ Missing value handling
- ✅ Feature engineering (tenure, age groups, etc.)
- ✅ Quality assurance checks
- ✅ Analytical dataset creation

### 3. Production-Ready SQL Queries
- ✅ 12 complex analytical queries
- ✅ Performance metrics calculations
- ✅ Funnel analysis
- ✅ Segment analysis
- ✅ ROI calculations
- ✅ Time-series analysis

### 4. Interactive Power BI Dashboard
- ✅ 3 comprehensive pages
- ✅ 25+ DAX measures
- ✅ Cross-filtering enabled
- ✅ Mobile-optimized layouts
- ✅ Custom tooltips
- ✅ Conditional formatting

### 5. Business Insights
- ✅ Actionable recommendations
- ✅ ROI improvement strategies
- ✅ Segment optimization
- ✅ Campaign budget allocation
- ✅ Revenue projections

---
## 📖 Usage Guide

### For Recruiters/Reviewers

**Quick Review (15 minutes):**
1. Read `PROJECT_DOCUMENTATION.md` - Understand business problem
2. View `BUSINESS_INSIGHTS.md` - See analytical thinking
3. Check `sql_queries.sql` - Evaluate SQL skills
4. Review Power BI guide - Assess visualization expertise

**Deep Dive (1 hour):**
1. Run data generation script
2. Execute SQL queries in database
3. Build Power BI dashboard from scratch
4. Compare results with provided insights

### For Learning

**Week 1: Data Foundation**
- Study data generation logic
- Understand data cleaning process
- Practice feature engineering

**Week 2: SQL Analysis**
- Execute each query individually
- Understand business logic
- Modify queries for different scenarios

**Week 3: Visualization**
- Build Power BI dashboard page by page
- Create DAX measures step by step
- Practice storytelling with data

**Week 4: Business Context**
- Read all insights documents
- Practice presenting findings
- Create executive summary presentation

---

## 📸 Dashboard Screenshots

### Page 1: Executive Overview
![Bank Credit & Debit Dashboard](WhatsApp-CRM-Campaign-Analytics/Screenshots/overview.png)


**Highlights:**
- Total campaigns: 15
- Total revenue: ₹1.35M
- Overall ROI: 214%
- Conversion rate: 3.18%

### Page 2: Funnel Analysis
*![whatsapp-crm][Conversion funnel chart, drop-off analysis, stage-wise metrics]*

**Highlights:**
- 98% delivery rate
- 66% open rate
- 31% click-through rate
- 16% conversion rate

### Page 3: Customer Insights
*[Geographic map, segment performance, monthly trends]*

**Highlights:**
- Top city: Mumbai (₹217K)
- Best segment: Repeat (₹620K)
- Peak month: September (₹134K)

---

## 💡 Key Insights

### Top 3 Findings

1. **Festival Campaigns Dominate**
   - 37% of total revenue from festival-themed campaigns
   - 45% average ROI vs. 32% for discount campaigns
   - **Recommendation:** Increase festival campaign allocation by 10%

2. **Conversion Funnel Bottlenecks**
   - 69% drop-off from opened to clicked
   - 84% drop-off from clicked to converted
   - **Recommendation:** Optimize landing pages and CTAs

3. **VIP Segment Underperformance**
   - VIP ARPU (₹255) lower than New (₹302) and Repeat (₹301)
   - Unexpected pattern requiring investigation
   - **Recommendation:** Create VIP-exclusive high-value offers

### Revenue Projections

**Current Annual Revenue:** ₹1.35M  
**Optimized Revenue (Conservative):** ₹2.0M (+48%)  
**Optimized Revenue (Aggressive):** ₹2.5M (+85%)

---

## 🎓 Skills Demonstrated

### Technical Skills
- ✅ Python programming (pandas, numpy)
- ✅ SQL querying (joins, aggregations, window functions)
- ✅ Power BI dashboard design
- ✅ DAX measure creation
- ✅ Data modeling
- ✅ Feature engineering
- ✅ Data quality assurance

### Analytical Skills
- ✅ Business problem definition
- ✅ KPI identification and tracking
- ✅ Funnel analysis
- ✅ Cohort/segment analysis
- ✅ ROI calculation
- ✅ Trend analysis
- ✅ Statistical reasoning

### Business Skills
- ✅ Stakeholder identification
- ✅ Insight generation
- ✅ Recommendation development
- ✅ Business storytelling
- ✅ Executive communication
- ✅ Strategic thinking

### Soft Skills
- ✅ Project documentation
- ✅ Clear communication
- ✅ Attention to detail
- ✅ Self-directed learning
- ✅ Portfolio presentation

---

## 🔮 Future Enhancements

### Phase 2 Features
- [ ] Predictive modeling (conversion probability)
- [ ] Customer churn prediction
- [ ] A/B testing framework
- [ ] Real-time dashboard with auto-refresh
- [ ] Natural language query interface

### Advanced Analytics
- [ ] Customer lifetime value (CLV) prediction
- [ ] Next best action recommendations
- [ ] Sentiment analysis on message content
- [ ] Market basket analysis
- [ ] Cohort retention analysis

### Technical Improvements
- [ ] Automate data pipeline with Apache Airflow
- [ ] Deploy dashboard to Power BI Service
- [ ] Create REST API for data access
- [ ] Add unit tests for Python code
- [ ] Implement CI/CD pipeline

---

## 📧 Contact

**Project Author:** [GANGOJIPETA ABHILASH]  
**Email:** imabhi.1753@gmail.com  
**LinkedIn:** [https://www.linkedin.com/in/abhilashgangojipeta/]  
**Portfolio:** [https://abhilashgangojipeta.github.io/my-portfolio/]
**GitHub:** [https://github.com/ABHILASHGANGOJIPETA]

---

## 📄 License

This project is created for educational and portfolio purposes.  
Feel free to use it as a learning resource or template for your own projects.

---

## ⭐ If You Found This Helpful

- Give this repository a ⭐ star
- Share it with aspiring data analysts
- Provide feedback for improvements
- Connect on LinkedIn

---
