# Exploratory Data Analysis (EDA)

## UrbanEV Dataset (Demand & Utilization)

We analyzed 8,640 hourly observations collected from 248 charging locations across the UrbanEV network.

### Key Findings

#### 1. Strong Daily Demand Pattern

Charging demand is highly time-dependent, with clear peak periods observed during afternoon and evening hours. Load demand varies significantly throughout the day, indicating opportunities for dynamic pricing.

#### 2. Utilization Follows Demand

Station utilization closely tracks charging demand. During high-demand periods, charger occupancy increases substantially, creating localized congestion and reduced charger availability.

#### 3. Congestion Concentrated in Peak Windows

Congestion events are not uniformly distributed. Most congestion occurs during a small number of peak hours, suggesting that targeted pricing interventions can effectively reduce network stress.

#### 4. Large Untapped Off-Peak Capacity

Several hours exhibit low utilization despite significant charger availability. This indicates an opportunity to shift demand through discounted tariffs without adding infrastructure.

#### 5. Spatial Variability Across Stations

Different charging locations show different utilization profiles. Some stations operate near capacity while others remain underutilized, highlighting the need for location-aware decision making.

---

## ACN Dataset (Revenue & Customer Behaviour)

We analyzed 14,971 real charging sessions from the ACN charging network.

### Key Findings

#### 1. Significant Idle Occupancy

Many charging sessions remain connected after charging is complete, reducing charger availability for other users.

#### 2. Revenue Depends on Charging Time and Utilization

Peak-period charging sessions contribute disproportionately to total revenue, making intelligent tariff design important for balancing utilization and profitability.

#### 3. Customer Demand Responds to Price

Historical price and volume patterns indicate a negative price elasticity relationship: higher prices reduce demand while discounts increase charging activity.

#### 4. Opportunity for Dynamic Tariffs

Simulation results suggest that moderate dynamic pricing can improve revenue while maintaining customer acceptance and network efficiency.

---

## Insights Used for Agent Design

The EDA directly informed the design of the multi-agent system:

* Demand Prediction Agent forecasts hourly load, utilization, and congestion.
* Tariff Agent adjusts prices based on predicted network conditions.
* Customer Response Agent models elasticity-driven demand shifts.
* Monitoring Agent evaluates utilization, congestion, and revenue outcomes.
* Learning Agent continuously adapts pricing thresholds based on feedback.

These insights demonstrate that demand is predictable, utilization varies substantially across time, and dynamic pricing can improve both operational efficiency and revenue performance.
