# Multi-Product Vending Machine using Verilog HDL

This project implements a finite state machine (FSM) based vending machine controller in Verilog HDL. The machine accepts ₹5 and ₹10 coins, supports three different products, returns change when necessary, and allows transaction cancellation.

## Features
- Three-process FSM architecture
- Supports ₹5 and ₹10 coin inputs
- Three products:
  - Product A : ₹5
  - Product B : ₹10
  - Product C : ₹20
- Product selection logic
- Change return mechanism
- Cancel transaction feature
- Five operating states:
  - S0  : ₹0
  - S5  : ₹5
  - S10 : ₹10
  - S15 : ₹15
  - S20 : ₹20
- Asynchronous reset

## Inputs
- coin = 01 : ₹5
- coin = 10 : ₹10
- sel = 01 : Product A
- sel = 10 : Product B
- sel = 11 : Product C
- cancel = 1 : Cancel transaction

## Outputs
- pr_A : Dispense Product A
- pr_B : Dispense Product B
- pr_C : Dispense Product C
- change : Return remaining amount
