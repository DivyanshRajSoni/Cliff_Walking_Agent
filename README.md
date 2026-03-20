````md
# 🚀 SARSA Reinforcement Learning – Cliff Walking

This project demonstrates the implementation of the **SARSA (State-Action-Reward-State-Action)** algorithm using the **Cliff Walking environment** from Gymnasium.

---

## 📌 Overview

SARSA is an **on-policy reinforcement learning algorithm** used to learn optimal policies by interacting with an environment.

In this project:
- We train an agent to navigate a grid world
- Avoid falling off the cliff
- Reach the goal with maximum reward

---

## 🧠 Algorithm Used

### SARSA (On-Policy TD Control)

The update rule:

Q(s, a) ← Q(s, a) + α [ r + γ Q(s', a') − Q(s, a) ]

Where:
- `s` → current state  
- `a` → current action  
- `r` → reward  
- `s'` → next state  
- `a'` → next action  
- `α` → learning rate  
- `γ` → discount factor  

---

## 🏗️ Environment

- **Environment:** `CliffWalking-v1`
- Provided by: `gymnasium[toy-text]`

### Features:
- Grid-based world
- Start → Goal navigation
- Cliff area gives heavy penalty
- Encourages safe path learning

---

## ⚙️ Installation

```bash
pip install gymnasium
pip install "gymnasium[toy-text]"
pip install numpy
````

---

## ▶️ How to Run

1. Open the notebook:

```bash
jupyter notebook sarsa.ipynb
```

2. Run all cells step-by-step:

   * Environment setup
   * Q-table initialization
   * Training loop
   * Policy evaluation

---

## 📊 Key Components

### 1. Environment Setup

```python
env = gym.make("CliffWalking-v1")
```

### 2. Q-Table Initialization

* Initialized with zeros
* Size = (states × actions)

### 3. Action Selection

* ε-greedy policy used
* Balances exploration vs exploitation

### 4. Training Loop

* Episodes-based learning
* Updates Q-values using SARSA rule

---

## 📈 Output

* Learned Q-table
* Improved policy over episodes
* Agent avoids cliff and reaches goal efficiently

---

## 🎯 Learning Outcomes

* Understanding of **Temporal Difference Learning**
* Difference between **SARSA (on-policy)** vs **Q-Learning (off-policy)**
* Hands-on experience with **Gymnasium environments**
* Practical implementation of RL concepts

---

## 🔥 Future Improvements

* Add visualization of agent movement
* Compare with Q-Learning
* Hyperparameter tuning
* Deep RL version (DQN)

---

## 📚 References

* Sutton & Barto – Reinforcement Learning Book
* Gymnasium Documentation
* OpenAI RL Resources

---

## 👨‍💻 Author

**Divyansh Raj Soni**

* AIML Student
* Reinforcement Learning Enthusiast

```
```
