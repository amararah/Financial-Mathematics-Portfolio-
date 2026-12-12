# 4. Bonds

[Back to contents](../README.md)

## Summary

### Bonds

A Bond is an example of a fixed income security or debt which can be traded as their cash flow is fixed or predetermined but the present value of the fixed income security may fluctuate since their value depends on the interest rate at the time.

A bond is a contract issued by a firm or government so they can raise capital. Investors purchase the bond to receive fixed payments called coupons and a redemption. It’s predetermined but not always a fixed amount.

### Issue Price

The issue price is the amount an investor pays to buy a bond.

### Face Value (Principal)

The face value/principal determines the final redemption payment and sometimes also the coupon values.

### Maturity

The bond expiry is the date of the last coupon payment and/or it can be when the investor gets the last redemption payment.

### Coupon Value and Frequency

Coupon value and frequency is for how often the coupon payments are made and how much is paid. It’s sometimes can be shown as a fixed amount and sometimes as an annualised coupon rate. It’s different to the interest rate.

$$
C=\frac{kP}{m}
$$

### Zero-Coupon Bond

A zero coupon bond is one with no coupon payments.

For a zero-coupon bond redeemable at par:

$$
PV=\frac{P}{(1+r)^T}
$$

### Redemption Value

The redemption value is the value of the redemption payment at expiry. If R>1 then it is redeemable above par. If R=1 then the bond is ‘redeemable at par’ and if R<1 then it is ‘redeemable below par’. Most bonds are redeemable at par.

$$
\text{Redemption payment}=RP
$$

### Present Value of a Bond

The present value of a bond is equal to the present value of a cash flow stream that the bond generates. It does not include the issue price in a cash flow stream unless asked.

$$
PV=\sum_{i=1}^{n}C_iD(t_i)+RP D(T)
$$

### Arbitrage

An arbitrage is an investment that makes sure you receive a risk free profit. This is because there is no possibility of loss and at least one outcome with a strictly positive profit.

### No-Arbitrage Principle

The no arbitrage principle is that we assume that in a financial market no arbitrage opportunities exist.

### Law of One Price

The law of one price states that under the no arbitrage assumption, if two financial instruments generate identical cash flow streams then they must have the same current price.

$$
P_A=P_B
$$

### Fair Price of a Bond

Under the no arbitrage principal the fair price of a bond equals the present value of its present cash flows.

$$
P_0=PV
$$

### Bond Yield

The bond yield is the hypothetical interest rate that would make the bond fairly priced and is the same as the IRR of an investment in the bond.

$$
P_0=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}
+\frac{RP}{(1+r)^T}
$$

### Spot Rate

A spot rate is when an effective rates specific to term dependent interest rates. These are annualised as nominal rates. The function sT is the spot rate curve.

$$
s_T=(1+r_TT)^{1/T}-1
$$

The discount factor can therefore be expressed as:

$$
D(T)=(1+s_T)^{-T}
$$

### Forward Rate and Forward Rate Agreement (FRA)

A forward rate agreement is a contract where the party agrees to place a principal value in a deposit or loan at time n1 for an effective interest rate of f and the deposit or loan will expire at time n2.

$$
f_{n_1,n_2}=
\left(
\frac{(1+s_{n_2})^{n_2}}
{(1+s_{n_1})^{n_1}}
\right)^{\frac{1}{n_2-n_1}}-1
$$

### Meaning of Symbols

| Symbol | Meaning |
| --- | --- |
| $P$ | Face value |
| $P_0$ | Issue price |
| $R$ | Redemption factor |
| $C_i$ | Coupon payment at time $t_i$ |
| $k$ | Annual coupon rate |
| $m$ | Coupon payments per year |
| $n$ | Total number of coupon payments |
| $T$ | Maturity |
| $t_i$ | Coupon payment time |
| $D(T)$ | Discount factor |
| $r$ | Interest rate or bond yield |
| $r_T$ | Nominal rate for maturity $T$ |
| $s_T$ | Spot rate |
| $f_{n_1,n_2}$ | Forward rate |


---

## My example

### Survey Corps Bonds Example

Erwin Smith from Attack on Titan wants to raise capital to fund new equipment for the Survey Corps. He issues bonds with a principal value of 10,000 coins, an annual coupon rate of 6% and a maturity of 4 years. The current annual effective interest rate is 4% and the issue price of each bond is 10,500 coins. The bonds are redeemable at par and paid annually.

a) Calculate the annual coupon payment and the final redemption payment.

b)Calculate the present value of the bond at the prevailing interest rate of 4%.

c) Using the no arbitrage principle, determine whether Erwin's bond is fairly priced, overpriced or underpriced.

d) Calculate the bond yield given the issue price of 10,500 coins.

e) By comparing the bond yield with the current interest rate, determine whether investing in Erwin's bond is worthwhile.

![Worked Example Part 1](../images/week4-example-1.png)

![Worked Example Part 2](../images/week4-example-2.png)

![Worked Example Part 3](../images/week4-example-3.png)

---

## Solved exercises

### Exercise 1

Write down the cash-flow stream generated by a 3-year bond, with face value £200,000, semi-annual coupons at rate 6% per annum, and redeemable at par.

**Solution:**

![Exercise 1 Solution](../images/week4-tutorial-1.png)

---

### Exercise 7

Suppose that a broker quotes the price of unit zero-coupon bonds, with maturity times of $(0.5, 1.0, 1.5, 2.0)$ years, to be respectively:

$$
(0.95, 0.92, 0.86, 0.84)
$$

What are these numbers also called?

Calculate the no-arbitrage price of a 2-year bond with face-value £500,000, semi-annual coupons at rate 4% per annum, and no redemption payment.

**Solution:**

![Exercise 7 Solution](../images/week4-tutorial-2.png)
![Exercise 7 Solution Continued](../images/week4-tutorial-3.png)

---

## Spreadsheet

### Download the Excel Spreadsheet

[Download Excel Spreadsheet](./week4-bonds.xlsx)

The spreadsheet calculates present value, discount factors, cash flow, fair bond price, net present value and the bond yield. 
The bond is underpriced because its fair price is greater than the issue price. So youre paying less than what the future cash flows are worth today, giving you a positive NPV.
The sensitivity graph shows the inverse relationship between interest rates and bond prices. It also demonstrates the risk from investing in bonds.
