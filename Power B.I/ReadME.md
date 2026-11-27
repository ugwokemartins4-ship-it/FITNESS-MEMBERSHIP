# Project Overview: Fitness Membership Analytics

##  Purpose
Analyze membership distribution, revenue performance, subscription preferences, and discount effectiveness across four membership plans (Basic, Standard, Premium, Elite) to support retention and revenue-growth decisions.

##  Scope
- **Membership plans:** Basic, Standard, Premium, Elite
- **Subscription models:** Monthly, Early Bird Annual, Quarterly
- **Discount categories:** None, Promo, Student, Loyalty
- **Time view:** Monthly membership and revenue trends

##  Project Workflow

| Stage | Tool | Activity |
|-------|------|----------|
| 1. Data preparation | Excel | Organize records and run preliminary checks |
| 2. Data cleaning | Power Query | Clean, standardize, and transform data |
| 3. Data modeling | Power BI | Structure tables and relationships |
| 4. Calculations | DAX | Build measures for members, revenue, and plan-level KPIs |
| 5. Design | Canva / Figma, PowerPoint | Cover page design and dashboard wireframe |
| 6. Visualization | Power BI | Build the interactive dashboard |
| 7. Storytelling | Power BI / Image export | Summarize insights and recommendations |

##  Key Metrics

| Metric | Value |
|--------|------:|
| Total Members | 1,998 |
| Total Revenue | ₦68.87K |
| Premium Members / Revenue | 812 / ₦34.48K |
| Standard Members / Revenue | 593 / ₦15.45K |
| Elite Members / Revenue | 199 / ₦12.16K |
| Basic Members / Revenue | 394 / ₦6.79K |

##  Dashboard Components
- Three report pages: Cover Page, Dashboard, and Insights & Recommendations (I&R), linked by navigation buttons
- Header KPI cards for total members (1,998) and total revenue (₦68.87K)
- One panel per plan (Basic, Standard, Premium, Elite) with member and revenue cards
- Line charts of revenue and members by month
- Clustered bar charts by subscription model (Monthly, Early Bird (Annual), Quarterly)
- Clustered bar charts by discount type (None, Promo, Student, Loyalty)
- `personal_training` slicer for filtering

##  Summary of Findings
1. Premium is the strongest revenue contributor (40.6% of members, 50.1% of revenue).
2. Elite has the fewest members (10%) but contributes 17.7% of revenue.
3. Standard holds 29.7% of members and 22.4% of revenue.
4. Monthly subscriptions lead in members and revenue; quarterly contribute the least.
5. Memberships without discounts generate the highest revenue and member counts.

## Recommendations
1. Strengthen Premium retention (benefits, coaching, loyalty rewards).
2. Run targeted campaigns to grow Elite membership.
3. Offer upgrade incentives from Standard to Premium.
4. Promote annual subscriptions with long-term packages.
5. Review discount strategies to protect revenue.

**Priority action:** Prioritize Premium membership growth and Elite conversion: retain high-value members, convert qualified Standard members to Premium, and expand Elite through targeted campaigns.

##  Limitations
- Findings are descriptive and based on the dataset provided.
- Recommendations are opportunities, not established outcomes.

##  How to Use This Repository
1. Open `PowerBI/Fitness_Membership_Analysis.pbix` in Power BI Desktop.
2. Refer to `Dataset/Fitness_Membership_Dataset.xlsx` for source data.
3. View dashboard images in `Dashboard/` and `Insights/`.
4. Read the main `README.md` for the full project summary.
