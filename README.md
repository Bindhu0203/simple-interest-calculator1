# simple-interest-calculator1
# Simple Interest Calculator

A simple interest calculator computes interest on a principal amount at a fixed annual interest rate over a given time period.

## Formula
$$\text{Simple Interest (SI)} = \frac{P \times R \times T}{100}$$

- **$P$**: Principal amount (initial amount)
- **$R$**: Annual rate of interest (in %)
- **$T$**: Time period (in years)
- **Total Amount ($A$)**: $A = P + \text{SI}$

## Example
- **Principal ($P$):** 10,000
- **Rate ($R$):** 5% per year
- **Time ($T$):** 2 years
- **Simple Interest ($\text{SI}$):** $(10000 \times 5 \times 2) / 100 = 1,000$
- **Total Amount ($A$):** $10,000 + 1,000 = 11,000$

## Python Example
```python
def simple_interest(principal, rate, time):
    return (principal * rate * time) / 100

p = float(input("Enter principal amount: "))
r = float(input("Enter rate of interest (%): "))
t = float(input("Enter time in years: "))

si = simple_interest(p, r, t)
print(f"Simple Interest: {si}")
print(f"Total Amount: {p + si}")
