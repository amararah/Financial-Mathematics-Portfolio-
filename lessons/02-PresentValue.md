---
title: "Week 2 – Present Value"
---

# Week 2 – Present Value

## Theory Summary

### Cash-flow Streams

Cash-flow Stream is a sequence of payments which are specified by their amount and transaction time.

$$
\mathbf{a}=(a_1,a_2,\ldots,a_n)
$$

### Present Value

Present Value is the money or payments someone expects to recieve in the future but in the value of todays money.

**Present value of a single payment:**

$$
PV(V)=\frac{V}{(1+r)^t}
$$

**Present value of a cash-flow stream:**

$$
PV(\mathbf{a})=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i}
$$

When Interest Rates increase Present Value decreases as they have an negative relationship. Its scaled by the time until payment. For example if the time until payment increases the present value will decrease.

### Perpetuities

A perpetuity is a cash flow stream that pays a fixed amount at the end of every time period indefinitely, theres no proper end.

$$
PV=\sum_{i=1}^{\infty}\frac{a}{(1+r)^i}=\frac{a}{r}
$$

### Discount Factors

The Discount Factor is the present value of a payment of 1 unit of cash in T units of time.

**Annual compounding:**

$$
D(T)=\frac{1}{(1+r)^T}
$$

**Compounding n times per year:**

$$
D(T)=\left(1+\frac{r}{n}\right)^{-nT}
$$

**Continuous compounding:**

$$
D(T)=e^{-rT}
$$

**Variable interest rates:**

$$
D(T)=e^{-\bar{r}(T)T}
$$

**Present value using discount factors:**

$$
PV=\sum_{i=1}^{n}D(t_i)a_i
$$

### Balancing Present Values

Balancing present value is when the present value of assets and liabilities are equal. This is so that assets cover future liabilites.

$$
PV(\text{Assets})=PV(\text{Liabilities})
$$

### Return, Profit and Rate of Return

Return is the total money recieved from investment, including interest.

$$
\text{Return}=P_{\text{final}}
$$

Profit is the money recieved from a transaction after cost is taken away.

$$
\text{Profit}=P_{\text{final}}-P
$$

The rate of return is the fraction of profit gained from the initial investment.

$$
R=\frac{P_{\text{final}}-P}{P}
$$

### Annualised Rate of Return

Annualised rate of return is the average rate of return within an investment period.

$$
r=\frac{R}{T}
$$

### Equivalent Effective Interest Rate

The equivalent effective interest rate is the constant annual compound interest rate that produces the same overall return on an investment.

$$
P(1+r)^T=P_{\text{final}}
$$

$$
r=(1+R)^{1/T}-1
$$

$$
r=\left(\frac{P_{\text{final}}}{P}\right)^{1/T}-1
$$

The equivalent rate takes into account compounding interest whereas annualised rate of returns divides the total rate of return by the years.

### Internal Rate of Return (IRR)

The IRR is a measure of the annualised rate of return that takes into account all payments. It also equates the present value of future payments to the initial investment.

$$
P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}
$$

$$
f(r)=-P+\sum_{i=1}^{n}a_i(1+r)^{-t_i}=0
$$

### Meaning of Symbols

| Symbol | Meaning |
|---|---|
| $a$ | Cash-flow stream or fixed annual payment in a perpetuity |
| $a_i$ | Amount paid at the end of period $i$ |
| $i$ | Index of the payment |
| $n$ | Number of payments in a cash-flow stream or compounding intervals per year |
| $r$ | Interest rate |
| $r_{\text{eff}}$ | Effective interest rate |
| $V$ | Value of a future payment |
| $PV(V)$ | Present value of a future payment |
| $PV(a)$ | Present value of a cash-flow stream |
| $D(T)$ | Discount factor for $T$ years |
| $T$ | Time in years |
| $t_i$ | Time at which payment $a_i$ occurs |
| $r(t)$ | Instantaneous interest rate at time $t$ |
| $\bar{r}(T)$ | Average instantaneous interest rate over $T$ years |
| $P$ | Principal (initial investment) |
| $P_{\text{final}}$ | Return on the investment |
| $R$ | Rate of return |
| $P_{\text{final}}-P$ | Profit on the investment |
| $r=R/T$ | Annualised rate of return |
| $r=(1+R)^{1/T}-1$ | Equivalent effective interest rate |
| $f(r)$ | Function used to calculate the internal rate of return |
| $r$ satisfying $f(r)=0$ | Internal rate of return (IRR) |
| $\sum$ | Summation |
| $\infty$ | Infinity |

## My Worked Example

Nami and Usopp from One Piece are considering investing 600,000 berries in upgrades to the Going Merry ship to reduce future maintenance costs so Usopp can focus on being a lying bum. Nami expects the investment to generate savings over four years, with an annual interest rate of 5%. The savings are calculated at the end of every year.

| Year | Expected savings (berries) |
|------|---------------------------:|
| 1    | 70,000                     |
| 2    | 120,000                    |
| 3    | 220,000                    |
| 4    | 330,000                    |

a) Calculate the present value of the future cash-flow stream.

b) Calculate the total return, profit and rate of return.

c) Calculate the annualised rate of return.

d) Calculate the internal rate of return (IRR).

e) Determine whether Nami should proceed with the investment, justifying your answer.

## Solved Exercises

## Spreadsheet

[Back to Home](../)
