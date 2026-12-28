# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Description
This project simulates two competing food delivery platforms, FoodExpress and QuickBite. Each platform selects a delivery fee, competes for a shared pool of customers, and receives profit as a reinforcement-learning reward. Independent tabular Q-learning agents learn pricing actions through repeated interaction.

## Objectives
1. Define two competing food delivery platforms and their business environment.
2. Identify possible delivery fee actions for both platforms.
3. Model customer demand using the fees selected by both platforms.
4. Simulate customer demand, revenue, and profit.
5. Train two Q-learning agents through repeated interactions.
6. Evaluate rewards, profits, and learned pricing behaviour.

## Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- Tabular Q-Learning

## Project Structure
```text
Reinforcement_Learning_Competitive_Pricing/
├── data/
├── models/
├── results/
├── src/
│   ├── environment.py
│   ├── demand_model.py
│   ├── market_simulator.py
│   ├── q_learning.py
│   ├── evaluation.py
│   └── visualization.py
├── main.py
├── requirements.txt
└── README.md
```

## Business Environment and Assumptions
- Platforms: FoodExpress and QuickBite (hypothetical).
- Potential customers per round: 1,000.
- Delivery fee actions: ₹10, ₹20, ₹30, ₹40, and ₹50.
- Operating cost per completed order: ₹20 for each platform.
- Demand sensitivity: 0.05.
- Training episodes: 10,000 (configurable in `main.py`).

These are illustrative simulation assumptions, not real company data.

## Demand Model
A softmax choice model determines each platform's share of customers:

\[
P_A = \frac{e^{-kF_A}}{e^{-kF_A}+e^{-kF_B}}, \qquad P_B=1-P_A
\]

where `F_A` and `F_B` are delivery fees and `k` is demand sensitivity. Customer orders are sampled using a binomial distribution, so the total number of orders across both platforms equals the market size.

## Revenue and Profit
- Revenue = delivery fee × completed orders
- Profit = (delivery fee − operating cost per order) × completed orders

## Reinforcement Learning
Each platform uses an independent Q-learning agent. The state records the two platforms' previous pricing actions (25 possible joint states), and each agent chooses one of five fee actions. The agent receives its own platform's scaled profit as reward. An epsilon-greedy policy supports exploration and gradually reduces exploration over training.

Q-learning update:

\[
Q(s,a) \leftarrow Q(s,a)+\alpha[r+\gamma\max_{a'}Q(s',a')-Q(s,a)]
\]

## Installation
Open a terminal in this project folder and run:

```bash
python -m pip install -r requirements.txt
```

## Execution
Run:

```bash
python main.py
```

## Generated Outputs
After execution:
- `data/training_results.csv` — episode-by-episode fees, orders, revenue, and profit.
- `models/foodexpress_q_table.csv` — FoodExpress learned Q-table.
- `models/quickbite_q_table.csv` — QuickBite learned Q-table.
- `results/profit_learning.png` — moving-average profit during training.
- `results/pricing_strategy.png` — selected delivery fees during training.
- `results/final_profit_comparison.png` — average profit comparison for the final 10% of training.
- `results/fixed_price_baseline.csv` — fixed ₹30 pricing baseline.

## Evaluation
The program prints average profits and fees for the final 10% of training and compares them with a fixed ₹30-per-platform baseline. Results depend on random customer allocation and training. Run multiple seeds for a more reliable comparison. Do not claim a globally optimal price solely from one training run.

## Limitations
This is a simplified model. It does not include food prices, delivery times, discounts, customer loyalty, capacity limits, or platform-specific service quality. The model assumes all customers choose one of the two platforms.

## Conclusion
The project demonstrates how independent reinforcement-learning agents can learn delivery-fee decisions in a simplified competitive market. It evaluates the resulting customer allocation, revenue, and profit using simulation outputs and visualizations.
