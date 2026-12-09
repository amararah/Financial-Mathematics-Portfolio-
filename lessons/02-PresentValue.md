---
title: "Week 2 – Present Value"
---

# Week 2 – Present Value

## Theory Summary

### Cash-flow Streams

A cash-flow stream is a sequence of payments which are specified by their amount and transaction time.

A cash-flow stream with regular payments can be represented as:

$$
\mathbf{a}=(a_1,a_2,\ldots,a_n)
$$

where $a_i$ represents the payment at the end of period $i$.

### Present Value and Discounting

Present value is the money or payments someone expects to receive in the future, expressed in the value of today's money.

The present value of a single payment under annual compounding is:

$$
PV(V)=\frac{V}{(1+r)^t}
$$

The present value of a cash-flow stream is:

$$
PV(\mathbf{a})=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i}
$$

When interest rates increase, present value decreases as they have a negative relationship. The time until payment also affects present value. If the time until payment increases, the present value decreases, assuming positive interest rates and a fixed positive payment.

### Perpetuities

[Add your own definition of a perpetuity here.]

The present value of a perpetuity is:

$$
PV=\sum_{i=1}^{\infty}\frac{a}{(1+r)^i}=\frac{a}{r}
$$

where $a$ is the constant annual payment and $r$ is the annual interest rate.

### Discount Factors

The discount factor is the present value of a payment of one unit of cash in $T$ years.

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

The present value of a cash-flow stream using discount factors is:

$$
PV=\sum_{i=1}^{n}D(t_i)a_i
$$

### Balancing Present Values

Balancing present values is when the present values of assets and liabilities are equal. This is so that assets can cover future liabilities.

$$
PV(\text{Assets})=PV(\text{Liabilities})
$$

### Return, Profit and Rate of Return

**Return** is the total money received from an investment.

$$
\text{Return}=P_{\text{final}}
$$

**Profit** is the money received from an investment after the initial cost is taken away.

$$
\text{Profit}=P_{\text{final}}-P
$$

**Rate of return** is the ratio of profit to the initial investment.

$$
R=\frac{P_{\text{final}}-P}{P}
$$

### Annualised Rate of Return

The annualised rate of return is the average rate of return per year over the investment period.

$$
r=\frac{R}{T}
$$

### Equivalent Effective Interest Rate

The equivalent effective interest rate is the constant annual compound interest rate that produces the same overall return on an investment.

$$
P(1+r)^T=P_{\text{final}}
$$

Rearranging:

$$
r=(1+R)^{1/T}-1
$$

Or equivalently:

$$
r=\left(\frac{P_{\text{final}}}{P}\right)^{1/T}-1
$$

The equivalent effective interest rate takes into account compounding interest, whereas the annualised rate of return divides the total rate of return by the number of years in the investment period.

### Internal Rate of Return (IRR)

The IRR is a measure of the annualised rate of return that takes into account all payments. It is the interest rate that equates the present value of future payments to the initial investment.

$$
P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}
$$

The IRR can therefore be found by solving:

$$
f(r)=-P+\sum_{i=1}^{n}a_i(1+r)^{-t_i}=0
$$

## My Worked Example

## Solved Exercises

## Spreadsheet

[Back to Home](../)

