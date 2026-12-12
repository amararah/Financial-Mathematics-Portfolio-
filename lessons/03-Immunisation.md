# 3. Immunisation

[Back to contents](../README.md)

## Summary

### Immunisation

Immunisation is when a company which expects to receive payments in the future structures its cash flow in ways to reduce risk. This is done by manipulating cash flow streams to reduce exposure to fluctuations in the interest rate.

### Effective Duration

Effective duration measures how rapidly present value decreases with the interest rate by considering derivatives of present value.

$$
\nu=-\frac{V'(r)}{V(r)}
$$

### Duration

Duration can be considered the weighted average of the times where the present value of the payments are the weights. It only applies to positive payments.

$$
\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i)}
{\sum_{i=1}^{m}C_iD(t_i)}
$$

### Convexity

Convexity measures the weighted average of the squared payment times under continuous compounding, the weights are the present values of the payments and this only applies to positive payments.

$$
c=\frac{V''(r)}{V(r)}
$$

Under continuous compounding:

$$
c=\frac{\sum_{i=1}^{m}t_i^2C_iD(t_i)}
{\sum_{i=1}^{m}C_iD(t_i)}
$$

### Redington Immunisation

Redington Immunisation is a sequence of three conditions that assets and liabilities need to satisfy to reduce the exposure to fluctuating interest rates. It protects against small changes in the interest rates.

#### Zero Order Immunisation

The present value of assets is equal to the present value of liabilities. It can only be achieved if the chosen interest rate is = r0

$$
V_A(r_0)=V_L(r_0)
$$

#### First Order Immunisation

This needs zero order immunisation and equal effective durations of the assets and liabilities.
Therefore the present values respond to small changes in the interest rates, to first order differentiation.

$$
\nu_A=\nu_L
$$

#### Convexity Condition

The Convexity of the assets must be bigger than or equal to the Convexity of the liabilities. This is so small changes in the interest rates don’t cause major issues to a firms position, to second order differentiation.

$$
c_A\geq c_L
$$

### Continuous vs Annual Compounding

For continuous compounding effective duration and duration are exactly the same.

$$
\nu=\tau
$$

Under annual compounding effective duration is smaller than duration when the interest rate is positive as effective duration is divided by 1+r.

$$
\nu=\frac{\tau}{1+r}
$$

### Meaning of Symbols

| Symbol | Meaning |
| --- | --- |
| $\nu$ | Effective duration |
| $\tau$ | Duration |
| $c$ | Convexity |
| $V(r)$ | Present value |
| $V'(r)$ | First derivative of present value |
| $V''(r)$ | Second derivative of present value |
| $C_i$ | Cash payment |
| $t_i$ | Payment time |
| $D(t_i)$ | Discount factor |
| $m$ | Number of payments |
| $r$ | Interest rate |
| $r_0$ | Chosen interest rate |
| $A$ | Assets |
| $L$ | Liabilities |

---

## My Worked Example

Rimuru from the Time I was reincarnated as a slime wants to protect his kingdom against interest rate fluctuations. He expects to receive 200,000 gold coins from magic crystal sales in one year and 545,000 gold coins from potion sales in five years.

However he has infrastructure costs due in 3 years. Assuming a continuously compounded interest rate of 3%, he wants to see if Redington immunisation can be achieved.

a) Calculate the present value of Rimuru's assets. Hence, determine the infrastructure costs required in year 3 to satisfy zero-order immunisation.

b) Calculate the effective duration of the assets and liabilities. Determine whether first-order immunisation is satisfied.

c) Calculate the convexity of the assets and liabilities. Determine whether the convexity condition is satisfied and conclude whether Rimuru has achieved Redington immunisation.

![Worked Example Part 1](../images/week3-example-1.png)

![Worked Example Part 2](../images/week3-example-2.png)

![Worked Example Part 3](../images/week3-example-3.png)


---

## Solved Exercises

## Solved exercises

### Exercise 1

Find the duration of a perpetuity. Before any calculation, try to guess intuitively what happens to the duration if the interest rate is very large or very small.

---

![Tutorial Solution 1](../images/week3-tutorial-1.png)

![Tutorial Solution 2](../images/week3-tutorial-2.png)

## Solved exercises

### Exercise 2

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the:

- Present value
- Duration
- Effective duration
- Convexity

of the following cash-flow streams:

**(a)** An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

**(b)** A liability that requires you to pay £1,500 at the end of years 3 and 4.

**Solution:**

---

![Tutorial Solution 3](../images/week3-tutorial-3.png)

![Tutorial Solution 4](../images/week3-tutorial-4.png)

---

## Spreadsheet

[Download Excel Spreadsheet](../spreadsheets/week3-immunisation.xlsx)

### Spreadsheet Explanation

The spreadsheet automatically calculates if redington Immunisation has been met or not, duration, convexity and present value. It also shows the net present values sensitivity to interest rates.

Redington immunisation is achieved at 5% because that is when all three conditions are satisfied;

- Equal present values of £53,037.10.
- Equal durations of 3.32 years.
- Asset convexity (15.46) exceeds liability convexity (11.91).

The graph has a U shape because the NPV reaches it minimum value of zero at 5%. This shows the asset’s convexity is greater than the liability’s convexity. Small fluctuaitons in the interest rates result in a positive net present value in this model. So this shows protection against those small IR fluctuations.

---

[← Back to Home](../)
