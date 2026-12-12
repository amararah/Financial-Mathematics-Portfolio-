# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

### Deterministic Interest Rates

Deterministic Interest rates are when we know the interest rate in advance so they lack uncertainty.

### Stochastic Interest Rates

Stochastic interest rates are used to include uncertainty in the model. Often in long term financial contracts the initial interest rate is only valid for a small period and after that new interest rates are applied.

### Fixed Interest Rate Model

A fixed interest rate model is a single interest rate $R$ is fixed throughout the entire period of the investment that is a random variable.

### Varying Interest Rate Model

A varying interest rate model allows for varying interest rates where the interest rate between a given year and after is a random variable. We assume that all the interest rates are mutually independent and identically distributed.

### Independent and Identically Distributed (i.i.d.)

The assumptions of mutually independent interest rates and identically distributed may be unrealistic as interest rates in different periods will not usually be independent. We expect $R_i$ and $R_{i+1}$ to be positively correlated.

Also the interest rates for large $i$ are more uncertain than the interest rate in coming years. So we expect later variances of $R_i$ to be larger.

### Growth of a Single Deposit

Under the fixed interest rate model, the same random interest rate is applied every year.

$$
PS_n = P(1+R)^n
$$

Under the varying interest rate model, different random interest rates can be applied each year.

$$
PS_n = P\prod_{i=0}^{n-1}(1+R_i)
$$

### Expected Accumulated Value

The expected accumulated value is the average value we expect our investment to grow to.

**Fixed interest rate model:**

$$
\mathbb{E}(PS_n) = P\mathbb{E}((1+R)^n)
$$

**Varying interest rate model (i.i.d.):**

$$
\mathbb{E}(PS_n) = P(1+\mu)^n
$$

### Variance of the Accumulated Value

A larger variance means there is more uncertainty in the final value of the investment.

Under the varying interest rate model with i.i.d. interest rates:

$$
\mathrm{Var}(PS_n) = P^2\left[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}\right]
$$

### Growth of Regular Deposits

Instead of making a single deposit, we make additional deposits every year.

$$
A_0 = 0
$$

$$
A_n = (A_{n-1}+P_{n-1})(1+R_{n-1})
$$

If the expected interest rate is zero and the same amount is deposited every year:

$$
\mathbb{E}(A_n) = Pn
$$

### Log-normal Distribution

A random variable is log-normally distributed if its natural logarithm is normally distributed.

$$
Y \sim \mathrm{LogNormal}(\mu,\sigma^2)
$$

$$
\ln Y \sim N(\mu,\sigma^2)
$$

The log-normal model allows us to calculate the distribution of the accumulated value instead of just its mean and variance.

If the accumulation factors are i.i.d. and log-normally distributed:

$$
1+R_i \sim \mathrm{LogNormal}(\mu,\sigma^2)
$$

$$
S_n = \prod_{i=0}^{n-1}(1+R_i) \sim \mathrm{LogNormal}(n\mu,n\sigma^2)
$$

### Meaning of Symbols

| Symbol | Meaning |
| --- | --- |
| $P$ | Initial deposit or constant annual deposit |
| $R$ | Fixed random interest rate |
| $R_i$ | Interest rate between year $i$ and year $i+1$ |
| $n$ | Investment duration in years |
| $S_n$ | Accumulation factor after $n$ years |
| $PS_n$ | Accumulated value of a single deposit |
| $\mu$ | Mean interest rate |
| $\sigma^2$ | Variance of the interest rate |
| $A_n$ | Accumulated value of regular deposits at time $n$ |
| $P_{n-1}$ | Additional deposit at time $n-1$ |


---

## My Worked example

### Gintoki's Rent Savings Fund

Gintoki from Gintama has decided to stop being a bum and become financially responsible in order for Otose to stop nagging him about rent. He deposits ¥100,000 into a savings account to help cover future rent payments.

The annual interest rate is uncertain and follows the probability distribution below:

| Interest rate | Probability |
| --- | --- |
| 2% | 0.25 |
| 4% | 0.50 |
| 6% | 0.25 |

Gintoki wants to leave the money in the bank for three years.

**a)** Calculate the expected interest rate and its variance.

**b)** Assuming the interest rate is fixed throughout the three years, calculate the expected accumulated value of his savings.

**c)** Assuming the interest rates vary every year and are i.i.d., calculate the expected accumulated value of his savings.

**d)** Calculate the variance and standard deviation of the accumulated value under the varying interest rate model.

**e)** Compare the expected accumulated values under both models.

### Solution

![Worked Example Part 1](../images/week5-example-1.png)

![Worked Example Part 2](../images/week5-example-2.png)

![Worked Example Part 3](../images/week5-example-3.png)

![Worked Example Part 4](../images/week5-example-4.png)

---

## Solved exercises

### Exercise 1

The interest rate applicable in one year's time for a one year deposit is modelled by the random variable:

| Interest rate | Probability |
| --- | --- |
| 3% | 0.3 |
| 3.5% | 0.7 |

You place a deposit of £$P$ in a year's time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.

**a)** $R$ is the continuously compounded rate, so that cash grows by a factor of $\exp(R)$.

**b)** $R$ is the effective (spot) rate, so that cash grows by a factor of $1+R$.

### Exercise 2

Take the same random interest rate as in Exercise 1, and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor $\exp(R)$.

**a)** Find the expected rate $\mathbb{E}(R)$.

**b)** Find $\exp(\mathbb{E}(R))$, the growth factor of your deposit using the expected rate.

**c)** Find $\mathbb{E}(\exp(R))$, the expected growth factor.

**d)** Should $\mathbb{E}(\exp(R))$ not be the same as $\exp(\mathbb{E}(R))$?

### Solutions

![Tutorial Solutions Part 1](../images/week5-tutorial-1.png)

![Tutorial Solutions Part 2](../images/week5-tutorial-2.png)

## Spreadsheet

[Download Excel Spreadsheet](../spreadsheets/week5-stochastic-rates.xlsx)

The spreadsheet calculates the fixed and varying model means and the differences between them. It also calculates the value of the mean, variance and standard deviation at maturity.

The fixed model has a higher expected accumulated value after ten years by £298.86. The graph shows that for smaller durations the two models have very similar expected accumulated values but for longer periods there are more significant differences due to how the two models account for uncertainty in interest rates.

---
