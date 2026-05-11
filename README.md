# Warehouse-Command-Centre
Power BI warehouse operations dashboard with drill-through, DAX measures and star schema data model.

# Project Overview
An interactive Power BI dashboard that gives warehouse managers real-time visibility across inventory health, KPI performance 
and workforce productivity — replacing end-of-day manual reports with a single connected operational view.

# Problem Statement
Warehouse managers at mid-sized logistics companies are operating without real-time visibility. They rely on end-of-day manual reports to track inventory levels, staff productivity and order fulfillment — meaning problems are only discovered after they've already cost money. There is no single real-time view that connects stock health, team performance and operational alerts in one place. The project aims to breach these gaps for optimization.

# Project Objectives
**Inventory Visibility** — Classify SKUs into A/B/C tiers, flag items below reorder point and identify dead stock
**KPI Monitoring** — Track 5 critical warehouse KPIs against targets : OTIF Rate,Order Accuracy Rate, Shrinkage Rate, Average picks per hour, Inventory turnover.
**Workforce Productivity** — Compare picks-per-hour across shifts and operators.
**Automated Alerts** — Surface critical issues without manual checking.

  # DAX Measures Built
- Total Revenue, COGS, Gross Profit, Gross Profit Margin %
- OTIF Rate, Order Accuracy Rate, Shrinkage Rate
- Inventory Turnover, Total Stock Value
- Avg Picks Per Hour, PPH Target Gap
- Dead Stock Count, Below Reorder Count
- ABC Classification (calculated column)
- Stock Alert Flag (calculated column)
  
# Analysis
<img width="847" height="344" alt="Warehouse Visual 1" src="https://github.com/user-attachments/assets/1ef4030c-de01-44fa-ac87-4d1cdea8308c" />
* OTIF of 96.8% and Shrinkage of 0.9% both beat targets. Order fulfillment and loss prevention are working.
* 97.0% accuracy against a 98% target indicates occasional pick errors that 
need monitoring.

<img width="557" height="323" alt="Warehouse Visual 2" src="https://github.com/user-attachments/assets/70ff40e3-0095-4fb1-8e04-8729177c6128" />
 * Zone B generates £231K of total revenue — significantly ahead of Zones A, C and D combined
 * 4 SKUs have had zero movement for 60+ days. Plasters In Tin Circus Parade has not moved in 143 days.
 * All three shifts averaging 82-83 picks/hr against an 84 target. No single shift is hitting the benchmark.

<img width="391" height="329" alt="Warehouse Visual 3" src="https://github.com/user-attachments/assets/4289d368-1cb9-48dc-8002-741005cd514c" />
* All the products shows great stock availability.

  <img width="646" height="387" alt="Warehouse Visual 4" src="https://github.com/user-attachments/assets/9ca03cfb-d85a-40f0-954b-a96a8c5fda74" />
 * No single employee has surpassed the average picks performance.

 # Key insights and recommendation
 * Inventory Turnover Critically Low
At 2.4x against a 6x target, stock is moving too slowly. Capital is tied up in slow-moving C-class items.
**Action**: Initiate clearance on dead stock SKUs. Reduce reorder quantities for C-class items to lean stock levels.

* Dead Stock Tying Up Zone Space
4 SKUs have had zero movement for 60+ days. Plasters In Tin Circus Parade has not moved in 143 days.
**Action**: Flag for supplier return or markdown clearance. Free up Zone D space for faster-moving items.

* Zone B Drives Revenue
Zone B generates £231K of total revenue — significantly ahead of Zones A, C and D combined.
**Action**: Prioritise Zone B slotting with high-velocity A-class items. Ensure adequate staffing allocation to this zone.

* Strong OTIF & Shrinkage Performance
OTIF of 96.8% and Shrinkage of 0.9% both beat targets. Order fulfillment and loss prevention are working.
**Action**: Maintain current processes. Document and replicate these practices across other operational areas.

* Order Accuracy Slightly Below Target
97.0% accuracy against a 98% target indicates occasional pick errors that need monitoring.
**Action**: Review pick error patterns by operator and shift. Consider barcode 
verification at pick station level.

* Workforce Productivity Below Target
All three shifts averaging 82-83 picks/hr against an 84 target. No single shift is hitting the benchmark.
**Action**: Investigate pick path routing and zone layout. Review whether slotting of A-class items is optimised for speed.



  






