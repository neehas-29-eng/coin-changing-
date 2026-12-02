# 🪙 Coin Change Algorithm Explorer

## 📌 Project Overview

The Coin Change Algorithm Explorer is a web-based application that demonstrates four different algorithmic approaches to solve the Coin Change Problem.

The application finds the minimum number of coins required to make a given target amount using available coin denominations.

## 🎯 Problem Statement

Given a set of coin denominations and a target amount, find the minimum number of coins needed to make that amount.

### Real-World Applications
- Cash handling systems
- Vending machines
- Payment systems
- Currency exchange

## 🚀 Algorithms Implemented

### 1. Brute Force
- Tries all possible coin combinations.
- Compares solutions.
- Selects the solution with the minimum number of coins.
- Time Complexity: Exponential.

### 2. Greedy Algorithm
- Selects the largest possible coin first.
- Continues until the target amount is reached.
- Time Complexity: O(n log n + amount).

### 3. Dynamic Programming
- Stores the minimum coins required for smaller amounts.
- Reuses previously calculated results.
- Guarantees an optimal minimum-coin solution when one exists.
- Time Complexity: O(n × amount).

### 4. Backtracking
- Explores different coin combinations.
- Goes back when exploring another possibility.
- Selects the combination with the minimum number of coins.
- Time Complexity: Exponential in the worst case.

