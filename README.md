# 🧠 Reinforcement Learning - Cliff Walking

## 📌 Overview

This project implements Reinforcement Learning algorithms to solve the Cliff Walking problem using Gymnasium.

## 🚀 Algorithms Used

* Q-Learning (Off-policy)
* SARSA (On-policy)

## 🎯 Objective

Train an agent to reach the goal while avoiding the cliff, which gives a heavy negative reward.

## 🧠 Key Concepts

* Agent, Environment, State, Action, Reward
* Epsilon-Greedy Policy
* Q-Table

## ⚡ Key Difference

* Q-Learning: Learns optimal (risky but shortest path)
* SARSA: Learns safe (avoids cliff, longer path)

## 🛠️ Tools Used

* Python
* Gymnasium
* NumPy

## 📊 Result

Q-learning tends to choose shorter but riskier paths, while SARSA learns safer navigation strategies.

## 🔧 Future Improvements

* Visualization of reward vs episodes
* Deep Q-Network (DQN)
* Better hyperparameter tuning
