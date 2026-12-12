# 1. Interest rates

[Back to contents](../README.md)

## Summary

An interest rate is a percentage. When an economic agent such as a firm or an individual takes out a loan or puts down money in savings and accrues an added percentage of that sum that they will either owe or gain. The interest rate is either charged or earned over a given period of time.

$$
A = P(1+rt)
$$

Simple interest is interest calculated on the initial sum. The interest is usually annualised or calculated once per time period. The accumulated interest does not earn interest.

Compound interest is when its calculated on the initial sum and the previously accumulated interest, calculated 1/nth of a time period. So an interest rate of r/n on top of the previous interest.

$$
A = P\left(1+\frac{r}{n}\right)^{nt}
$$

Symbols:
- $A$ = accumulated amount
- $P$ = initial principal
- $r$ = nominal annual interest rate
- $n$ = number of compounding periods per year
- $t$ = time in years

Increasing the frequency of compounding interest increases the effective interest rate (assuming a positive nominal rate) as you have earned interest on the interest making the money you earn or are charged higher.
More frequent compounding allows agents to earn additional interest on the previously accrued interest sooner. 

$$
r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n-1
$$

There is also continuosly compounding interest when the number of times the frequency is compounded approaches infinity.

$$
A = Pe^{rt}
$$

Nominal interest is the advertised/quoted annual rate whereas effective rate is what you actually earn/pay over a year. Effective interest rate can be influenced by how often the interest compounds resulting in a different expected total.

$$
r_{\text{eff}}=\left(1+\frac{r}{n}\right)^n-1
$$

$$
r_{\text{eff}}=e^r-1
$$

Inflation reduces the real value of your savings as interest rates may not always scale with inflation, this may reduce purchasing power.

Nominal interest rate is interest rates before inflation is taken into account and real interest rate is after inflation.

$$
r_{\text{ia}}=\frac{r-r_{\text{inf}}}{1+r_{\text{inf}}}
$$

For compounding interest:

$$
r_{\text{ia}}=\frac{r_{\text{eff}}-r_{\text{inf}}}{1+r_{\text{inf}}}
$$

$$
r_{\text{ia}}\approx r_{\text{eff}}-r_{\text{inf}}
$$

A variable interest rate means the interest rate is not constant over a period of time. So $r$ is not represented as a constant, but instead as a function of time $r(t)$. This helps financial models be more realistic as it takes into account that interest rates fluctuate.

$$
P(t)=P(0)\exp\left(\int_0^t r(u)\,du\right)
$$

The yield curve is the average value of $r(t)$ between time 0 and time $t$. Investors prefer higher yield when lending money as it means it can compensate uncertainty. They can account for inflation when lending.

$$
\bar{r}(t)=\frac{1}{t}\int_0^t r(u)\,du
$$

| Symbol | Meaning |
|---|---|
| $P$ | Initial principal |
| $r$ | Nominal interest rate |
| $n$ | Compounding frequency per year |
| $T$ | Investment duration in years |
| $t$ | Time |
| $r_{\text{eff}}$ | Effective interest rate |
| $r_{\text{inf}}$ | Inflation rate |
| $r_{\text{ia}}$ | Inflation-adjusted interest rate |
| $P(0)$ | Initial deposit |
| $P(t)$ | Accumulated amount at time $t$ |
| $r(t)$ | Instantaneous interest rate |
| $\bar{r}(t)$ | Yield curve |

### Continuous Compounding and Inflation Example

- Initial Principal $P$: £24,000
- Nominal Interest rate $r$: 3%
- Investment duration $t$: 40 years
- Annual inflation rate $r_{inf}$: 2.5%

**a)** What is the accumulated value of the principal sum after 40 years of continuous compounding interest.

**b)** What is the effective annual interest rate under continuous compounding?

**c)** What is the inflation adjusted interest rate, given inflation of 2.5%?

Here is my worked example: 
![Worked example - Part 1](../images/week1-example-1.png)

![Worked example - Part 2](../images/week1-example-2.png)

## Solved exercises
### Exercise 1 from Exercise Sheet 1

Suppose you put £700 in a bank account with nominal interest rate 3%.

**(a)** How much money will be in the bank account three years from now if the interest is:

- (i) Compounded annually?
- (ii) Compounded monthly?
- (iii) Compounded semi-annually?
- (iv) Compounded continuously?

**(b)** Find the effective interest rates $r_{\text{eff}}$ for each case (i)–(iv) from part (a).

**(c)** Suppose the inflation rate is $r_{\text{inf}} = 2\%$. Calculate the ‘inflation adjusted interest rate’ for each case (i)–(iv) from part (a).

**(d)** Suppose interest is compounded semi-annually. How long will it take for the bank balance to grow to £1,000?

![Exercise 1 - Page 1](../images/Week%201%20Tutorial-q1p1.png)

![Exercise 1 - Page 2](../images/Week%201%20Tutorial-q1p2.png)

![Exercise 1 - Page 3](../images/Week%201%20Tutorial-q1p3.png)

### Exercise 2 from Exercise Sheet 1

Assume the inflation rate is 2%. For what values of the interest rate is the approximation $r_{\text{real}} \approx r-i$ good to the second digit in percentage terms? I.e.

$$
\left\lvert r_{\text{real}}-(r-i)\right\rvert < 0.01\% = 0.0001
$$

![Exercise 2 - Page 1](../images/Week%201%20Tutorial%20question%202p1.png)

![Exercise 2 - Page 2](../images/Week%201%20Tutorial%20question%202.png)

## Spreadsheet

[Download Excel spreadsheet](../spreadsheets/01-InterestRates.xlsx)

The spreadsheet is a follow up of my own example, it shows the marginal differences in compound interest. It calculates how much your final balance after a number of times compounding,the effective rate and the inflation adjusted interest rate. The chart shows the value of the investments. It's a very small difference but important for individuals who want to make smart investment decisions. If you change the principal or the nominal rate you will see dfifferent values. This is my first spreadsheet so I basically learned everything from scratch including naming cells and writing formulas. 
