# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary

### Equities and Derivatives

Equities and Derivatives have cash flow streams that are not predetermined but instead depend on market fluctuations.

### Derivatives

A derivative is a financial instrument which its value is derived from one or more underlying assets.

An example of an underlying asset is a bond or an interest rate. Derivatives can be bought and traded through an exchange. They are used to reduce exposure to risk or even to increase exposure to risk. (Hedge and speculate)

### Shares

A share is a unit of the company that people can buy and sell. Dividends are cash payments made by the company to its shareholders.

### Short-selling

Short selling a share is when an investor borrows a share to then sell it. It can be viewed as owning a negative amount of shares.

### Forward Contracts

A forward contract is where two parties agree for the seller to sell a specific asset for a specified price (the forward price) at a specified time $T$ in the future. The buyer agrees to buy it. The asset (the underlying) is usually a commodity or a foreign exchange.

### Long and Short Positions

Forward contracts are not bought or sold instead they are entered into. If an investor enters a long position that means they are buying the underlying asset at a given time and if they are in the short position they are selling that asset at a given time.

### Hedging and Speculation

Forward contracts can be used to hedge as you can enter into a forward contract where they fix the price of a future purchase and eliminate the exposure to price fluctuations.

It can also be used to speculate by agreeing to buy a commodity or foreign exchange at a fixed low price and then immediately sell it for profit on the settlement date.

### Fair Forward Price

The fair forward price is determined using the no-arbitrage principle and the current price of the underlying asset.

$$
F = \frac{S}{D(T)}
$$

### Options

An option is a derivative contract that gives the buyer an option to buy or sell an underlying asset at a strike price, sometimes before maturity. The seller must fulfil the transaction but the buyer pays a fee to purchase this option. A forward contract is obligated where an option is a right to choose.

### Call and Put Options

A call option gives the owner the right to buy the asset at the strike price.

The put option gives the owner the right to sell the asset at the strike price.

### European and American Options

A European option gives the owner the right to buy or sell the asset at the strike price at the maturity date.

An American option gives the owner the right to buy or sell the underlying asset at the strike price any time up to and at the maturity.

### In the money and Out of the money

A European call option is in the money when the market price at maturity is higher than the strike price.

$$
S(T)>K
$$

It is out-of-the-money when the market price at maturity is lower than the strike price.

$$
S(T)<K
$$

### European Call Option Payoff

The payoff is the difference between the market price at maturity and the strike price if it is beneficial to exercise the option. Otherwise the payoff is zero.

$$
\mathrm{Payoff}(S(T))=(S(T)-K)^+
$$

### European Put Option Payoff

The payoff is the difference between the strike price and the market price at maturity if it is beneficial to exercise the option. Otherwise the payoff is zero.

$$
\mathrm{Payoff}(S(T))=(K-S(T))^+
$$

### Put call Parity

Put call parity establishes a relationship between the prices of European call and put options with the same underlying asset, strike price and maturity date.

$$
P+S(0)=C+KD(T)
$$

### Meaning of Symbols

| Symbol | Meaning |
| --- | --- |
| $F$ | Fair forward price |
| $S$ | Current price of the underlying asset |
| $S(0)$ | Share price at time zero |
| $S(T)$ | Share price at maturity |
| $D(T)$ | Discount factor to time $T$ |
| $T$ | Settlement or expiry date |
| $K$ | Strike price |
| $C$ | Price of a European call option |
| $P$ | Price of a European put option |
| $x^+$ | Positive part of $x$, equal to zero if $x$ is negative |

---

## My Worked example

### Speedwagon's Oil Investment

Speedwagon from Jojo's Bizarre Adventure wants to protect the Speedwagon Foundation against fluctuations in oil prices. With the current price of oil at 80 USD a barrel, he is considering entering a forward contract and purchasing European options with a strike price of 85 USD per barrel and a maturity of one year. The continuously compounded interest rate is 4% and the call option costs 8 USD.

We assume there are no storage costs or income from holding the oil.

We assume there is no storge costs or income from holding the oil.

**a)** Calculate the fair forward price of one barrel of oil.

**b)** Calculate the European call and put option payoffs under three possible oil prices at maturity: 65 USD, 85 USD and 110 USD.

**c)** Using put-call parity, calculate the fair price of the European put option.

**d)** Explain how Speedwagon could use a call option to hedge against rising oil prices.

![Speedwagon Worked Example Page 1](../images/week6-example-1.png)

![Speedwagon Worked Example Page 2](../images/week6-example-2.png)

## Solved exercises

### Exercise 3

Write down an expression of put-call parity if interest is continuously-compounded.

### Exercise 4

Suppose that a stock is currently trading at £12, and that the current prices for European call and put options on a stock with maturity $T=10$ and strike $K=30$ are equal to £12.50 and £14.50 respectively.

Assuming that interest is continuously-compounded, use put-call parity to deduce the current interest rate.

### Solutions

![Tutorial Exercises 3 and 4](../images/week6-tutorial-1.png)

## Spreadsheet

[Download Excel Spreadsheet](../spreadsheets/06-equitiesandderivatives.xlsx)

The spreadsheet calculates the discount factor, the fair forward price, the fair put option price and the payoffs.

The call payoff increases as share price increases, on my spreadsheet the value starts to sit above 0 when the share price at maturity is above £110.

The put payoff decreases as share price increases and when the share price reaches £110 it falls to zero and stays there.

The forward contract can have a negative payoff unlike the others as it is an obligation not an option so the buyer must purchase the share at £110.52 causing a negative payoff if the share price at maturity is below £110.52.



