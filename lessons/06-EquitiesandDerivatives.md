# Lesson 6: Equities and Derivatives


## Notation

- $t$ — time in years from today with $t=0$ meaning today

- $T$ — delivery date of a forward or expiry date of an option measured in years from today

- $S_t$ or $S(t)$ — spot price of the underlying asset at time $t$. In the currency example $S_t$ is the number of pounds needed to buy €1

- $S_0$ or $S$ is the underlying asset’s price today

- $S_T$ or $S(T)$ is the underlying asset’s price at time $T$.

- $K$ — the agreed delivery price in a forward contract or the strike price at which an option holder can buy or sell the asset.

- $F_T$ — the fair forward price agreed today for delivery at time $T$. A new forward with $K=F_T$ has zero value at the start

- $r$ — annual interest rate as a decimal. When it is continuously compounded the discount factor is $e^{-rT}$.

- $D(T)$ — discount factor to time $T$ or the value today of £1 paid at time $T$.

- $r_{\text{GBP}}$ and $r_{\text{EUR}}$ is the continuously compounded annual interest rates for sterling and euros 

- $C$ — price today of a European call option

- $P$ — price today of a European put option

- $x^+$ — the positive part of $x$ defined as $\max(x,0)$

- $\Delta_C=\frac{\partial C}{\partial S}$ call delta which measures how the call price changes as today’s share price changes, holding other inputs fixed.

- $\Delta_P=\frac{\partial P}{\partial S}$ — put delta which measures how the put price changes as today’s share price changes, holding other inputs fixed.


## Summary


### Forward contracts and the forward price

A forward contract is when two parties commit to trade an asset at a future date $T$ for a price of $K$ agreed today. The buyer takes a long position whilst the seller a short position. At delivery, their payoffs per unit are:

$\text{Long payoff}=S_T-K,\qquad\text{Short payoff}=K-S_T$

The fair forward price of $F_T$ is the delivery price that makes a new contract that is worth zero today. An asset that pays no income before delivery is calculated through:

$F_T=\frac{S_0}{D(T)}$

Using continuous compounding we get:

$F_T=S_0e^{rT}$

This follows from no arbitrage meaning that buying the asset today uses borrowed money costs of $S_0e^{rT}$ to repay at the delivery so purchasing through a forward must have same cost.

For foreign currency though, holding the currency will also earn foreign interest, with the exchange quoted as pounds per euro, making the fair forward rate:

$F_T=S_0e^{(r_{\text{GBP}}-r_{\text{EUR}})T}$

The sterling rate shows the cost of financing the purchase, whilst the euro shows the interest that is earned on the euros that are held until the delivery.


[See Example 1](#example-1-share-purchase-in-an-ai-data-centre-cooling-company)


### Options and their payoffs

An option gives its buyer the right to trade an asset at a strike price $K$. The buyer pays an upfront premium for this choice and can let the option expire if exercising it would be unfavourable.

A call option gives someone the right to buy. At expiry it is worth exercising when the asset's market price exceeds the strike:

$\text{Call payoff}=(S_T-K)^+=\max(S_T-K,0).$

A put option is one that gives the right to sell. It is worth exercising when the market price is below the strike, written as:

$\text{Put payoff}=(K-S_T)^+=\max(K-S_T,0).$

A European option is one that can be exercised only at expiry. An American option however can be exercised at any time up to and including expiry.

The stated formulae give the long position’s payoff per unit before accounting for the premium. A short position means writing or selling the option meaning its payoff is the negative of the buyer's payoff. For several units, multiply by the number covered.


[See Example 2](#example-2-a-call-option-on-a-london-frozen-yoghurt-franchise)


[See Example 3](#example-3-shares-in-a-california-rail-company)


### Put-call parity

Put call parity is what links the prices of a European call and put on the same non dividend paying share with the same strike $K$ and expiry $T$, as:

$C+KD(T)=P+S_0.$

With continuous compounding it is written as:

$C+Ke^{-rT}=P+S_0.$

The relationship follows by comparing two portfolios.

- One being a call plus enough cash to pay $K$ at expiry. If the share finishes above $K$, exercise the call. If not you keep the cash.

- A put plus one share being the other, where if the share finishes below $K$ you exercise the put to sell it for $K$. Otherwise you keep the share.

Both portfolios are worth $\max(S_T,K)$ at expiry so no arbitrage requires them to have the same price today. If the call price and the share price and discount factor are known, parity lets us calculate the matching put price and vice versa.


[See Example 4](#example-4-pricing-a-put-on-an-ai-research-company)


### Sensitivity to the share price (delta)

Delta is used to measure how much an options price changes when the current share price changes, when holding the other inputs fixed:

$\Delta_C=\frac{\partial C}{\partial S},\qquad\Delta_P=\frac{\partial P}{\partial S}.$

For a small share price move, multiply delta by the change in the share price to estimate the change in the options’ value. As an example, a call with a delta of 0.6 gains approximately £0.60 if the share price rises by £1.

A long call has a non-negative delta because a higher share price makes the right to buy more valuable. A long put has a non-positive delta because a higher share price makes the right to sell at the fixed strike less valuable.

For European options on a non dividend paying share, differentiate put call parity with respect to $S$:

$C+KD(T)=P+S\quad\Longrightarrow\quad\boxed{\Delta_C=\Delta_P+1}.$

Delta also helps manage risk. If we hold $-\Delta_C$ shares alongside one call offsets its sensitivity to a small share price move at that moment is offset. As Delta changes the holding may also need adjusting.


[See Example 5](#example-5-measuring-delta-for-a-streaming-company)


## My example


### Example 1: Share purchase in an AI data centre cooling company

A high net worth individual is planning to buy 5000 shares in a renewable energy company supplying cooling systems for AI data centres in six months. Each share costs £55 and the company will not pay dividends before delivery. Interest rate is 4% compounded continuously.

What is the fair forward price and what is the fund’s payoff if the share price reaches £60 at delivery?

The fair forward price per share is calculated as:

$F_T=S_0e^{rT}=55e^{0.04(0.5)}\approx£56.11.$

We use the unrounded forward price the fund agrees to pay a total of:

$5{,}000\left(55e^{0.02}\right)\approx£280{,}555.37.$

If shares are worth £60 each at delivery, the long forward payoff is:

$5{,}000(S_T-K)=5{,}000\left(60-55e^{0.02}\right)\approx£19{,}444.63.$

The fund will pay £280,555.37 for shares worth £300,000 at delivery but it must still complete the purchase if their market price falls below the agreed forward price.


### Example 2: A call option on a London frozen yoghurt franchise

An investor buys a European call option covering 50 shares in a new frozen yoghurt franchise in London. Strike price is £6.30 per share, expiry in 3 months and the premium at £3 per share.

What is the payoff if the share price at expiry is £10 or £5?

Investor pays 50(3) = £150 upfront. The options payoff is:

$50\max(S_T-6.30,0).$

If share price reaches £10 then the investor can buy shares worth £10 for £6.30 each, calculated as:

$\text{Payoff}=50(10-6.30)=£185.$

Subtract the premium to get a £35 profit, ignoring interest on the premium.

If share price falls to £5 the investor lets the option expire:

$\text{Payoff}=50\max(5-6.30,0)=£0.$

The investor loses the £150 premium. The share price must exceed £9.30 at expiry to make a profit after the premium, ignoring interest.


### Example 3: Shares in a California rail company

A newly listed rail company wins a US government contract to develop a bullet rail network across California. An investor owns 1000 shares, trading at £80 each and buys European puts covering the entire holding. The puts have a strike of £80 expire in six months and cost £5 per share. 

What happens if the share price falls to £60 or rises to £100 at expiry?

The puts cost $1{,}000(5)=£5{,}000$ upfront. Their total payoff is:

$1{,}000\max(80-S_T,0).$

If construction delays push the share price down to £60, the investor can exercise the puts and sell for £80 per share:

$\text{Put payoff}=1{,}000(80-60)=£20{,}000.$

The shares alone are worth £60,000, while the shares and puts together are worth £80,000. The investor’s loss is £5,000, the premium paid, ignoring interest.

If progress lifts the share price to £100, the puts expire with zero payoff. The shares are worth £100,000, giving a £15,000 profit after subtracting the original £80,000 share purchase and £5,000 premium, ignoring interest.

The protection sets a minimum combined value of £80,000 at expiry, while allowing the investor to benefit from a rising share price.


### Example 4: Pricing a put on an AI research company

A company researching biologically inspired AI methods for LLMs has shares trading at £271. A European call with a £280 strike and one year to expiry costs £22. The company doesn't pay dividends and the interest rate is 4% compounded continuously.

What is the fair price of a European put with the same strike and expiry?

Rearrange put call parity to find the put price:

$P=C+Ke^{-rT}-S_0.$

The present value of the £280 strike payment is:

$Ke^{-rT}=280e^{-0.04}\approx £269.02.$

Substitute the values and round only at the end:

$P=22+280e^{-0.04}-271\approx£20.02.$

The call plus cash that grows to £280 costs £291.02 today matching the cost of the put plus one share. Both portfolios pay $\max(S_T,280)$ at expiry.


### Example 5: Measuring delta for a streaming company

HBO operate as a separately listed company whose shares trade at £45. Let's say a European call has a delta of 0.60 and a European put has the same strike and expiry. Assume the shares pay no dividends.

What is the puts delta and how would a £1.50 rise in the share price affect each options value?

From put-call parity:

$\Delta_C=\Delta_P+1.$

The put’s delta is:

$\Delta_P=0.60-1=-0.40.$

If the share price rises from £45 to £46.50 we then multiply each delta by the £1.50 change:

$\text{Change in call price}\approx0.60(1.50)=£0.90,$

$\text{Change in put price}\approx-0.40(1.50)=-£0.60.$

For 100 calls each covering one share the estimated gain is £90. Selling short 60 shares would produce a £90 loss on the same move which offsets the calls’ gain. The holding may need adjusting as delta changes.


## Solved exercises


### Exercise 5

A UK company must pay €10 million in six months and wants to fix the sterling cost today. 
Let $S_t$ be the exchange rate in pounds per euro, and let $r_{\text{GBP}}$ and $r_{\text{EUR}}$ be the continuously compounded annual interest rates. Explain how a bank can hedge the transaction and derive the fair forward rate.

a) Which exchange rate movement worries the company?

b) What is the bank's hedge today?

c) What is the bank's position at delivery?

d) What is the fair forward rate?

<details>
<summary>Show hint</summary>

Work backwards from €10 million the bank must deliver. How many euros must it deposit today to grow to that much?

</details>


<details>
<summary>Show part a</summary>

The company is concerned that $S_t$ will increase. Since the rate is quoted in pounds per euro an increase means more pounds are needed to buy the same €10 million.

</details>


<details>
<summary>Show part b</summary>

Set $T=0.5$. To have €10 million at delivery the bank deposits:

$€10{,}000{,}000e^{-r_{\text{EUR}}T}.$

Buying those euros costs:

$£10{,}000{,}000S_0e^{-r_{\text{EUR}}T}.$

The bank borrows this sterling amount and exchanges it for the euro deposit. The borrowing finances the deposit perfectly so its net initial cash flow is zero. A forward agreed at the fair rate also has zero initial value.

</details>


<details>
<summary>Show part c</summary>

The euro deposit has grown to €10 million, which the bank delivers to the company. Its sterling loan has grown to:

$£10{,}000{,}000S_0e^{-r_{\text{EUR}}T}e^{r_{\text{GBP}}T}=£10{,}000{,}000S_0e^{(r_{\text{GBP}}-r_{\text{EUR}})T}.$

The company pays the bank $£10{,}000{,}000F_T$. The bank uses that payment to repay the loan.

</details>


<details>
<summary>Show part d</summary>

For the bank to break even the company’s sterling payment must equal the loan repayment being:

$10{,}000{,}000F_T=10{,}000{,}000S_0e^{(r_{\text{GBP}}-r_{\text{EUR}})T}.$

Therefore, the fair forward rate in pounds per euro is:

$F_T=S_0e^{(r_{\text{GBP}}-r_{\text{EUR}})T},\qquad T=0.5.$

The company fixes its sterling purchase cost today and the bank’s euro deposit and sterling loan cover the promised exchange at delivery.

</details>


### Exercise 7

he prices of a call and a put depend on the current share price $S$, as well as their strike, expiry and other market inputs. Their sensitivities to $S$ are called delta:

$\Delta_C=\frac{\partial C}{\partial S},\qquad\Delta_P=\frac{\partial P}{\partial S}.$

(a) Explain intuitively the signs of the two deltas.

(b) Differentiate put-call parity to find a relationship between them.


<details>
<summary>Show hint</summary>

For part (a) think about how a rising share price affects the right to buy or sell at a fixed strike. 
For part (b) differentiate with respect to $S$ whilst holding the strike, expiry and interest rate fixed.

</details>


<details>
<summary>Show part a</summary>

A higher share price makes the right to buy at the fixed strike more valuable meaning the call price increases or stays unchanged:

$\Delta_C\ge0$

A higher share price makes the right to sell at the fixed strike less valuable so the put price decreases or stays unchanged:

$\Delta_P\le0$

</details>


<details>
<summary>Show part b</summary>

For European options on a non-dividend paying share with the same strike and expiry put-call parity is calculated as:

$C+KD(T)=P+S.$

Differentiate both sides with respect to $S$. The discounted strike $KD(T)$ is constant when the other inputs are held fixed:

$\frac{\partial C}{\partial S}+0=\frac{\partial P}{\partial S}+1.$

Therefore:

$\Delta_C=\Delta_P+1$

As an example, if the call delta is $0.6$ the matching put delta is $0.6-1=-0.4$.

</details>


## Spreadsheet


[Download the Lesson 6 spreadsheet](../spreadsheets/06-Derivatives.xlsx)

### Sheet 1: Payoffs

**What it does**
Calculates and plots the payoffs of calls, puts, a short forward and a strap at different share prices at expiry.


**Inputs**
The named cells in B3:B11 contain the strikes, forward price and quantities. The starting positions are 3 calls with strike £40, 2 puts with strike £100, and a forward to sell 2 shares at £80. The strap combines 5 puts and 10 calls, all with strike £50.


**How it works**
- Rows 15–27 test expiry prices from £0 to £120. Calls use CallN*MAX(S_T-CallK,0) and puts use PutN*MAX(PutK-S_T,0). The short forward uses FwdN*(FwdF-S_T), giving a negative payoff when the share price exceeds the agreed selling price.

- The strap adds its put and call payoffs. Its chart reaches zero at £50 and rises on either side, more steeply above £50 because the portfolio contains twice as many calls as puts. These are payoffs before accounting for option premiums.


**Link to the lesson**
The sheet applies Forward contracts and the forward price and Options and their payoffs, using the positions from Exercises 2 and 6.


### Sheet 2: Put call parity


**What it does**
Uses put-call parity to infer an interest rate and calculate a put price. It also shows the relationship between call and put delta.


**Inputs**
The first block uses $S_0=£12$, $C=£12.50$, $P=£14.50$, $K=£30$ and $T=10$ years. The second uses $S_0=£271$, $K=£280$, $C=£22$, $r=4\%$ and $T=1$ year. The delta calculation starts with a call delta of 0.60.


**How it works**
- The first block finds the present value of the strike as $P+S_0-C=£14$. It then calculates the continuously compounded rate using -LN(14/30)/10, giving 7.6214%. Substituting this rate into parity gives £26.50 on both sides, with a difference of zero.
- The second block calculates $P=C+Ke^{-rT}-S_0$, giving a put price of £20.02. The delta calculation uses $\Delta_P=\Delta_C-1$, so a call delta of 0.60 gives a put delta of −0.40.


**Link to the lesson**
The sheet connects Put call parity and sensitivity to the share price (delta) with Examples 4 and 5. It also reproduces Exercise 4 and the delta relationship proved in Exercise 7, assuming European options on a non-dividend paying share.