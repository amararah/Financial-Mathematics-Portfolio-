# 2. Present Value
---
[Back to contents](../README.md)

# Week 2 – Present Value

## Summary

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
| $a$ | Cash-flow stream or perpetuity payment |
| $a_i$ | Payment in period $i$ |
| $n$ | Number of payments or compounding intervals per year |
| $r$ | Interest rate |
| $r_{\text{eff}}$ | Effective interest rate |
| $V$ | Future payment |
| $PV$ | Present value |
| $D(T)$ | Discount factor |
| $T$ | Time in years |
| $t_i$ | Time of payment $a_i$ |
| $P$ | Principal |
| $P_{\text{final}}$ | Return on investment |
| $R$ | Rate of return |
| $f(r)$ | Function used to determine IRR |

## My Worked Example

Nami and Usopp from One Piece are considering investing 600,000 berries in upgrades to the Going Merry ship to reduce future maintenance costs so Usopp can focus on being a useless bum. Nami expects the investment to generate savings over four years, with an annual interest rate of 5%. The savings are calculated at the end of every year.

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
### Investing in the Going Merry

![Worked Example - Page 1](../images/week2-worked-example-1.png)

![Worked Example - Page 2](../images/week2-worked-example-2.png)

![Worked Example - Page 3](../images/week2-worked-example-3.png)

## Solved Exercises

### Exercise 1 — Internal Rate of Return

Calculate the internal rate of return of an investment that, for an initial £1,000, gives payments of £500 at the end of the second year and £750 at the end of the fourth year.

**Remark:** In general you cannot find the IRR with a closed formula, but in this case you can.

**My Solution:**

![Page 1](../images/week2-tutorial-1.png)

![Page 2](../images/week2-tutorial-2.png)

![Page 3](../images/week2-tutorial-3.png)

![Page 4](../images/week2-tutorial-4.png)

---

### Exercise 2 — Comparing Present Values

After graduation you have two job offers, both for a fixed term of 3 years:

- **Company A** offers you a salary of £65,000 at the end of the first year, £75,000 at the end of the second year, and £115,000 at the end of your final year.

- **Company B** offers you a signing bonus of £15,000 when you start the job, and then a constant salary of £79,000 at the end of each of the three years.

By comparing the present values of the pay packages, determine which company offers the better deal if the interest rate is 3.75% and is compounded

(i) annually,

(ii) continuously.

**My Solution:**

![Page 1](../images/week2-tutorial-5.png)

![Page 2](../images/week2-tutorial-6.png)

## Spreadsheet

### Sanji's Restaurant – Perpetuity Valuation

![Perpetuity Spreadsheet](../images/week2-perpetuity.png)

[Download Excel Spreadsheet](../spreadsheets/week2-perpetuity.xlsx)

### Explanation

This spreadsheet calculates the present value of Sanjis income depending on future interest rates. Sanjis annual income is the same but the interest rate increases, this means future payments are discounted more heavily at higher interest rates. Were modelling a perpetuity so his income is assumed to remain the same indefinitely.

[Back to Home](../)
