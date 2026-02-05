# Hot Tub Production & Distribution Optimizer (Excel LP)

Linear programming model in Excel Solver to maximize total contribution margin by choosing:
- Product mix (Aqua-Spa vs Hydro-Lux)
- Production allocation across 3 lines
- Shipments from lines to 3 markets

## Problem
A brand produces two hot tub models on three manufacturing lines and ships to three retail markets.
Goal: maximize production profit minus transportation cost subject to resource and capacity limits.

## Model (LP)
Decision variables:
- x[l,m,p] = units of product p shipped from line l to market m (continuous, >= 0)

Objective:
- Maximize sum(profit[p] * total_units[p]) - sum(transport_cost[l,m] * shipments[l,m,p])

Constraints:
- Resource limits (pumps, labor hours, tubing)
- Line capacity (each line ≤ 200 total units)
- Market capacity (each market ≤ 200 total units, across products)
- Non-negativity

## How to run
1. Open `/excel/hot_tub_optimizer_template.xlsx`
2. Data inputs are on the `Parameters` sheet.
3. Decision variables are on the `Model` sheet (shipment matrix).
4. Excel Solver settings:
   - Set Objective: Total Revenue (Max)
   - By Changing Variable Cells: shipment matrix
   - Constraints: resource + capacity constraints
   - Solving method: Simplex LP; check non-negativity

## Example result (included)
The included solved file shows an optimal plan and the objective breakdown
(production profit, transportation cost, total revenue).

## Notes / assumptions
- Linear costs and profits, no fixed costs, no setup/changeover costs.
- Continuous decision variables (can be extended to integer if needed).

## Acknowledgements
This project is inspired by:
- Kaggle dataset/problem: https://www.kaggle.com/datasets/sph617/optimal-hot-tub-production-plan
- Excel-Easy assignment problem example: https://www.excel-easy.com/examples/assignment-problem.html
