# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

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
PS_n=P(1+R)^n
$$

Under the varying interest rate model, different random interest rates can be applied each year.

$$
PS_n=P\prod_{i=0}^{n-1}(1+R_i)
$$

### Expected Accumulated Value

The expected accumulated value is the average value we expect our investment to grow to.

Under the fixed interest rate model:

$$
\mathbb{E}(PS_n)=P\mathbb{E}((1+R)^n)
$$

Under the varying interest rate model with i.i.d. interest rates:

$$
\mathbb{E}(PS_n)=P(1+\mu)^n
$$

### Variance of the Accumulated Value

A larger variance means there is more uncertainty in the final value of the investment.

Under the varying interest rate model with i.i.d. interest rates:

$$
\operatorname{Var}(PS_n)=P^2\left[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}\right]
$$

### Growth of Regular Deposits

Instead of making a single deposit, we make additional deposits every year.

$$
A_0=0
$$

$$
A_n=(A_{n-1}+P_{n-1})(1+R_{n-1})
$$

If the expected interest rate is zero and the same amount is deposited every year:

$$
\mathbb{E}(A_n)=Pn
$$

### Log-normal Distribution

A random variable is log-normally distributed if its natural logarithm is normally distributed.

$$
Y\sim\operatorname{LogNormal}(\mu,\sigma^2)
$$

$$
\ln Y\sim N(\mu,\sigma^2)
$$

The log-normal model allows us to calculate the distribution of the accumulated value instead of just its mean and variance.

If the accumulation factors are i.i.d. and log-normally distributed:

$$
1+R_i\sim\operatorname{LogNormal}(\mu,\sigma^2)
$$

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)
\sim\operatorname{LogNormal}(n\mu,n\sigma^2)
$$

### Meaning of Symbols

| Symbol | Meaning |
|---|---|
| $P$ | Initial deposit or constant annual deposit |
| $R$ | Fixed random interest rate |
| $R_i$ | Random interest rate between year $i$ and year $i+1$ |
| $n$ | Number of years |
| $i$ | Time index |
| $S_n$ | Accumulation factor after $n$ years |
| $PS_n$ | Accumulated value of a single deposit |
| $\prod$ | Product of the terms |
| $A_n$ | Accumulated value of regular deposits at time $n$ |
| $A_{n-1}$ | Accumulated value in the previous year |
| $P_{n-1}$ | Additional deposit at time $n-1$ |
| $R_{n-1}$ | Interest rate between year $n-1$ and year $n$ |
| $Y$ | Random variable |



## My example

## Solved exercises

### Exercise 1

### Exercise 2

## Spreadsheet
