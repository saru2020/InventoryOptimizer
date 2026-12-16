# Comprehensive Inventory Metrics Documentation

This document provides detailed explanations, formulas, and business impact for all 16 inventory optimization metrics implemented in the system.

## Table of Contents

### Core Inventory Optimization Metrics
1. [Safety Stock](#1-safety-stock-🛡️)
2. [Economic Order Quantity (EOQ)](#2-economic-order-quantity-eoq-📦)
3. [Reorder Point](#3-reorder-point-🔄)
4. [Daily Order Quantity](#4-daily-order-quantity-📋)
5. [Inventory Turnover](#5-inventory-turnover-🔄)
6. [Store Turnover](#6-store-turnover-🏪)

### Advanced Analytics Metrics
7. [Excess Inventory Items](#7-excess-inventory-items-📦)
8. [Stock-out Risk Items](#8-stock-out-risk-items-⚠️)
9. [Never Sold Items](#9-never-sold-items-🚫)
10. [Fast/Slow Moving Items](#10-fastslow-moving-items-🏃‍♂️)
11. [Most Urgent Orders Items](#11-most-urgent-orders-items-🚨)
12. [Most Profitable/Stagnant Items](#12-most-profitablestagnant-items-💰)
13. [Days Left for Stock-out](#13-days-left-for-stock-out-⏰)
14. [Average Daily Demand](#14-average-daily-demand-📊)
15. [Lead Time Analysis](#15-lead-time-analysis-⏱️)
16. [On Order Analysis](#16-on-order-analysis-📋)

---

## Core Inventory Optimization Metrics

### 1. Safety Stock 🛡️

**Purpose**: Buffer inventory to prevent stock-outs during demand variability and lead time uncertainty.

**Formula**: 
```
Safety Stock = Z-score × Standard Deviation of Daily Sales
```

**Where**:
- Z-score = 1.96, fixed in the code; as a one-sided service level that is 97.5% (1.65 gives 95%, 2.33 gives 99%)
- Standard Deviation of Daily Sales = Historical demand variability over the whole period
- The textbook formula also multiplies by √(Lead Time); the code does not (IMP-08 in the [improvement plan](docs/IMPROVEMENT_PLAN_DETAILED.md))

**Business Impact**:
- **Reduces stock-out risk** by providing buffer for demand spikes
- **Minimizes excess inventory** by using statistical methods
- **Improves customer satisfaction** through better service levels
- **Optimizes working capital** by balancing risk vs. cost

**Implementation Details**:
- Calculated per SKU-store combination
- Uses the standard deviation of daily sales for demand variability
- Automatically adjusts based on historical demand patterns
- Does not use lead time

---

### 2. Economic Order Quantity (EOQ) 📦

**Purpose**: Optimal order quantity to minimize total inventory costs (ordering + holding costs).

**Formula**:
```
EOQ = √(2 × Daily Demand Forecast × Ordering Cost / Holding Cost)
```

**Where**:
- Daily Demand Forecast = 7-day rolling average of sales
- Ordering Cost = Cost per order placement (fixed: $100)
- Holding Cost = Cost to hold one unit (fixed: $5)
- The textbook formula uses annual demand with an annual holding cost, which gives an EOQ √365 (about 19) times larger (IMP-08 in the [improvement plan](docs/IMPROVEMENT_PLAN_DETAILED.md))

**Business Impact**:
- **Minimizes total inventory costs** by balancing ordering and holding costs
- **Reduces administrative overhead** through optimal order frequencies
- **Improves cash flow** by avoiding over-ordering
- **Standardizes ordering processes** across all SKUs

**Implementation Details**:
- Calculated for each SKU-store combination and day from the demand forecast
- Uses fixed ordering and holding costs, set in `calculate_eoq`
- Not used by the reorder point or order quantity calculations

---

### 3. Reorder Point 🔄

**Purpose**: Inventory level at which a new order should be placed, considering pending orders.

**Formula**:
```
Reorder Point = Safety Stock + (Average Daily Demand × Lead Time) - Pending Orders
```

**Where**:
- Safety Stock = Calculated buffer inventory
- Average Daily Demand = Forecasted daily sales
- Lead Time = Time from order to receipt
- Pending Orders = Quantity already on order but not yet received

**Business Impact**:
- **Ensures timely reordering** before stock-outs occur
- **Prevents over-ordering** by considering pending orders
- **Optimizes inventory levels** for each SKU-store combination
- **Reduces stock-out incidents** through proactive ordering

**Implementation Details**:
- Calculated daily for each SKU-store combination
- Considers order status (Pending, Confirmed, Shipped, In Transit)
- Automatically adjusts for lead time changes
- Prevents negative reorder points through clipping

---

### 4. Daily Order Quantity 📋

**Purpose**: Determines daily ordering decisions with priority ranking based on urgency.

**Formula**:
```
Order Quantity = max(Reorder Point - Current Inventory - Pending Orders, 0)
```

**Priority Classification**:
- **High Priority**: Order quantity > 7 days of demand
- **Medium Priority**: Order quantity > 3 days of demand
- **Low Priority**: Order quantity ≤ 3 days of demand

**Business Impact**:
- **Prioritizes urgent orders** for immediate attention
- **Prevents stock-outs** through proactive ordering
- **Optimizes ordering workflow** by urgency levels
- **Reduces manual decision-making** through automated prioritization

**Implementation Details**:
- Calculated only when reorder point is reached
- Considers current inventory and pending orders; as the reorder point already subtracts pending orders, they are subtracted twice (IMP-08)
- Provides priority classification for order processing

---

### 5. Inventory Turnover 🔄

**Purpose**: Measures how efficiently inventory is being sold and replaced.

**Formula**:
```
Inventory Turnover = Total Sales Quantity / Average Inventory Level
```

**Where**:
- Total Sales Quantity = Sum of sales over the analysis period
- Average Inventory Level = Mean inventory level over the period

**Business Impact**:
- **Identifies slow-moving inventory** that ties up capital
- **Optimizes inventory investment** by focusing on fast-moving items
- **Improves cash flow** through better inventory velocity
- **Enables ABC analysis** for inventory classification

**Implementation Details**:
- Calculated per SKU-store combination
- Uses the mean inventory level over the period
- Provides basis for movement classification
- Helps identify optimization opportunities

---

### 6. Store Turnover 🏪

**Purpose**: Store-level inventory efficiency measurement for performance comparison.

**Formula**:
```
Store Turnover = Total Units Sold / Average Inventory Level
```

**Where**:
- Total Units Sold = Sum of all sales quantities at the store
- Average Inventory Level = Mean inventory level in units over all SKUs and days of the store

**Business Impact**:
- **Compares store performance** across locations
- **Identifies underperforming stores** for improvement
- **Enables store-specific strategies** based on turnover rates
- **Supports expansion decisions** through performance metrics

**Implementation Details**:
- Calculated per store across all SKUs
- Uses units, not monetary values
- Provides store-level insights
- Enables performance benchmarking

---

## Advanced Analytics Metrics

### 7. Excess Inventory Items 📦

**Purpose**: Identifies overstocked items that tie up capital unnecessarily.

**Formula**:
```
Excess Threshold = 1.5 × (Safety Stock + Average Daily Demand × Lead Time)
Excess Inventory = Current Inventory - Excess Threshold
```

**Classification**:
- **Normal**: Excess Inventory ≤ 0
- **Low Excess**: 0 < Excess Inventory ≤ 50th percentile of the excess threshold
- **Medium Excess**: 50th percentile < Excess Inventory ≤ 80th percentile of the excess threshold
- **High Excess**: Excess Inventory > 80th percentile of the excess threshold

**Business Impact**:
- **Identifies capital tied up** in excess inventory
- **Enables markdown strategies** for slow-moving items
- **Improves cash flow** through inventory reduction
- **Supports promotional activities** for excess stock

**Implementation Details**:
- Calculated daily for each SKU-store combination
- Uses configurable excess threshold (default: 1.5x)
- Provides severity classification
- Enables targeted inventory reduction strategies

---

### 8. Stock-out Risk Items ⚠️

**Purpose**: Prevents lost sales by identifying items at risk of running out.

**Formula**:
```
Stock-out Risk = (Safety Stock + Average Daily Demand × Lead Time) - Current Inventory
Days to Stock-out = Current Inventory / Average Daily Demand
```

**Risk Levels**:
- **Critical**: up to 3 days to stock-out
- **High**: over 3 and up to 7 days to stock-out
- **Medium**: over 7 and up to 14 days to stock-out
- **Low**: over 14 days to stock-out

**Business Impact**:
- **Prevents lost sales** through early warning system
- **Improves customer satisfaction** by maintaining stock availability
- **Enables proactive ordering** before stock-outs occur
- **Reduces emergency ordering costs** through planning

**Implementation Details**:
- Calculated daily for each SKU-store combination
- Considers demand variability and lead time
- Provides time-based urgency indicators
- Integrates with reorder point calculations

---

### 9. Never Sold Items 🚫

**Purpose**: Identifies dead stock and potential obsolescence issues.

**Formula**:
```
Never Sold = Total Sales Quantity over analysis period = 0
Low Sales = Total Sales < 10% of average sales across all SKUs
```

**Classification**:
- **Never Sold**: Zero sales over the entire period
- **Low Sales**: Sales < 10% of average sales
- **Normal Sales**: Sales ≥ 10% of average sales (not listed in the output)

**Business Impact**:
- **Identifies dead stock** that should be liquidated
- **Prevents obsolescence costs** through early detection
- **Improves inventory efficiency** by removing non-performing items
- **Enables markdown strategies** for slow-moving items

**Implementation Details**:
- Calculated over the entire analysis period
- Uses a fixed threshold for low sales (10%)
- Provides clear identification of non-performing items
- Enables targeted liquidation strategies

---

### 10. Fast/Slow Moving Items 🏃‍♂️

**Purpose**: Optimizes inventory strategies by classifying items based on sales velocity.

**Formula**:
```
Inventory Turnover = Total Sales Quantity / Average Inventory Level
```

**Classification**:
- **Fast Moving**: Turnover over 2.0
- **Medium Moving**: Turnover over 1.0 and up to 2.0
- **Slow Moving**: Turnover up to 1.0

**Business Impact**:
- **Optimizes inventory strategies** based on velocity
- **Improves space allocation** for fast-moving items
- **Enables targeted promotions** for slow-moving items
- **Supports category management** decisions

**Implementation Details**:
- Calculated per SKU-store combination
- Uses fixed turnover thresholds; `TurnoverPercentile` is reported alongside
- Provides movement category labels
- Enables velocity-based inventory strategies

---

### 11. Most Urgent Orders Items 🚨

**Purpose**: Prioritizes reorder activities to prevent stock-outs.

**Formula**:
```
Urgency Score = (Reorder Point - Current Inventory) / Average Daily Demand
```

**Urgency Levels**:
- **Critical**: Urgency Score over 7 days
- **High**: Urgency Score over 3 and up to 7 days
- **Medium**: Urgency Score over 1 and up to 3 days
- **Low**: Urgency Score up to 1 day

**Business Impact**:
- **Prioritizes ordering activities** based on urgency
- **Prevents stock-outs** through systematic prioritization
- **Improves order processing efficiency** through clear priorities
- **Reduces emergency ordering** through proactive management

**Implementation Details**:
- Calculated daily for items requiring reorder
- Uses demand-based urgency scoring
- Provides clear priority levels
- Enables systematic order processing

---

### 12. Most Profitable/Stagnant Items 💰

**Purpose**: Focuses resources on high-value items and identifies low-value inventory.

**Formula**:
```
Profit per Unit = Selling Price - Unit Cost
Total Profit = Profit per Unit × Total Sales
Profitability Ratio = Total Profit / Total Sales
```

**Classification**:
- **Profitable**: Top 20% by profitability ratio
- **Stagnant**: Bottom 20% by profitability ratio
- **Average**: Middle 60% by profitability ratio

**Business Impact**:
- **Focuses resources** on high-value items
- **Identifies low-value inventory** for optimization
- **Improves profit margins** through strategic focus
- **Enables category management** decisions

**Implementation Details**:
- Calculated per SKU-store combination
- Uses percentile-based classification
- Considers both unit profit and sales volume
- Provides comprehensive profitability analysis

---

### 13. Days Left for Stock-out ⏰

**Purpose**: Provides time-based urgency for reorder decisions.

**Formula**:
```
Days to Stock-out = Current Inventory Level / Average Daily Demand
```

**Urgency Classification**:
- **Critical**: up to 3 days to stock-out
- **Urgent**: over 3 and up to 7 days to stock-out
- **Normal**: over 7 and up to 14 days to stock-out
- **Safe**: over 14 days to stock-out

**Business Impact**:
- **Provides time-based urgency** for ordering decisions
- **Enables proactive management** before stock-outs occur
- **Improves planning accuracy** through time-based metrics
- **Reduces emergency situations** through early warning

**Implementation Details**:
- Calculated daily for each SKU-store combination
- Uses forecasted demand for calculations
- Provides clear urgency indicators
- Integrates with reorder point logic

---

### 14. Average Daily Demand 📊

**Purpose**: Provides baseline demand information for forecasting and planning.

**Formula**:
```
Average Daily Demand = Total Sales Quantity / Number of Days in Period
Demand Variability = Standard Deviation / Mean Demand
```

**Pattern Classification**:
- **Stable**: CV up to 0.3 (low variability)
- **Moderate**: CV over 0.3 and up to 0.7 (medium variability)
- **Variable**: CV over 0.7 (high variability)

**Business Impact**:
- **Provides demand baseline** for all other calculations
- **Enables demand forecasting** through pattern analysis
- **Supports inventory planning** with accurate demand data
- **Identifies demand patterns** for strategic decisions

**Implementation Details**:
- Calculated per SKU-store combination
- Uses statistical measures for variability
- Provides demand pattern classification
- Forms foundation for all demand-based calculations

---

### 15. Lead Time Analysis ⏱️

**Purpose**: Tracks supplier performance and lead time variability.

**Formula**:
```
Effective Lead Time = Lead Time × 1.1 (a fixed 10% allowance)
Days Since Last Order = Current Date - Last Order Date
```

**Lead Time Classification**:
- **Short**: up to 7 days
- **Medium**: over 7 and up to 14 days
- **Long**: over 14 and up to 30 days
- **Very Long**: over 30 days

**Business Impact**:
- **Tracks supplier performance** through lead time analysis
- **Identifies lead time variability** for better planning
- **Enables supplier selection** based on performance
- **Improves reorder point accuracy** through lead time insights

**Implementation Details**:
- Calculated per SKU-store combination
- Uses the fixed lead time of each SKU; there is no lead time history
- Enables lead time optimization

---

### 16. On Order Analysis 📋

**Purpose**: Tracks pending inventory to avoid over-ordering and manage order pipeline.

**Formula**:
```
On Order Quantity = Sum of all pending order quantities for the item
Days Since Order = Current Date - Order Date
Expected Delivery = Order Date + Lead Time
Is Overdue = Expected Delivery < Current Date
```

**Order Status Tracking**:
- **Pending**: Order placed but not confirmed
- **Confirmed**: Order confirmed by supplier
- **Shipped**: Order shipped by supplier
- **In Transit**: Order in transit to destination
- **Delivered**: Order received and processed

**Business Impact**:
- **Prevents over-ordering** by tracking pending orders
- **Manages order pipeline** for better visibility
- **Identifies overdue orders** for supplier follow-up
- **Improves order accuracy** through comprehensive tracking

**Implementation Details**:
- Calculated per SKU-store combination
- Tracks order status and quantities
- Provides overdue order identification
- Enables order pipeline management

---

## Implementation Notes

### Data Requirements
All metrics require the following core data fields:
- `Date`, `Store`, `SKU`, `SalesQuantity`, `InventoryLevel`
- `UnitCost`, `SellingPrice`, `LeadTime`, `SupplierID`, `Category`
- `OrderedDate`, `OrderedQuantity`, `OrderStatus`

### Calculation Frequency
- **Daily**: Reorder points, order quantities, EOQ, excess inventory, stock-out risk, days to stock-out, urgent orders
- **Periodic**: All other metrics (calculated at the end of analysis period)

### Performance Considerations
- Metrics are calculated one after another with pandas, on the whole dataset in memory
- Nothing is cached; every run recalculates all metrics

### Customization Options
- The excess inventory threshold is a parameter of `calculate_excess_inventory_items`; other thresholds and costs are constants inside the functions
- Classification boundaries can be adjusted per business needs by editing those constants
- Additional metrics can be added following the same pattern

---

## Business Value Summary

These 16 metrics provide comprehensive inventory optimization capabilities:

1. **Operational Efficiency**: Safety stock, EOQ, reorder points, daily orders
2. **Performance Measurement**: Inventory turnover, store turnover
3. **Risk Management**: Stock-out risk, excess inventory, days to stock-out
4. **Strategic Planning**: Demand analysis, lead time analysis, order tracking
5. **Profitability Optimization**: Profitable/stagnant items, movement classification
6. **Process Improvement**: Urgent orders, never sold items

Together, these metrics enable data-driven inventory management decisions that improve customer satisfaction, optimize working capital, and maximize profitability.
