**Zero Intelligence**

AI Zero Intelligence(ZI) is based on statistical assumptions and z-score. This AI is largely deterministic.
***
## General Idea:
The result of the player's own dice is known while those of others follow the binomial distribution, which can be approximated by the normal distribution. So the idea would be calculating the z-score of a bet: if the z-score exceeds a predetermined level, it calls "liar"; otherwise, it raises the bet.

## Calculate z-score:
we'll show the calculation through an example. 
Let's say we have 5 dice, and the total number of dice the other players have is 36. Suppose our roll result is one 2 and four threes, it's represented by an array [0,1,4,0,0,0]. Now for the 36 dice owned by others, the mean will be [6,12,12,12,12,12]( remember 1 is wild !) and the standard deviation is [s1,s2,s2,s2,s2,s2], where $s1=\sqrt{36\times \frac{1}{6}\times(1-\frac{1}{6})}, s2=\sqrt{36\times \frac{1}{3}\times(1-\frac{1}{3})}$.

 Now someone bet sixteen threes, which is represented as [16,3], has z-score calculated as follows:

my_expectation=[0,1,4,0,0,0]+[6,12,12,12,12,12]=[6,13,16,12,12,12]

and z_score = (16+0.5-16)/s2, here 0.5 is the error adjustment.

## Calculate "Payoff":
Now suppose the previous bet does not exceed the call level, then we need to raise the bet, for which we have to calculate the payoff of each legit bet. So what is the model that describes the payoff? First, we need to know $P$, the probability of a bet to be **BAD**  and we need a model to describe the behavior of next player.

### calculate $p$:
$p$ is fairly easy to calculate, we can just use the z-score. We find the z-score of the bet, say [17,3], then p is the cdf of normal distribution. We can get a more accurate result by using the binomial distribution. In general, suppose we have the bet $[r,d]$ while our rollout is $[s,d]$(here it means the part that matters). Then $$ p=\mathbb{P}_X(X+s<r)$$ or equivalently, $$p=\mathbb{P}_X(X<r-s)=F_X(r -s-1)$$

### Parsimonious model of the next player's behavior:
To understand the behavior of the next player B, we need to make assumptions of B. Here we'll make a simple assumption (or "hold the belief " -- in game theory jargon) that the next player B will call if the bet exceeds a certain level $\lambda$. 

Now suppose that player A's bet is $[r,d]$, what is the probability of player B call liar based on our(A's) belief? Well, let us suppose the next player's(B's) rollout is $[x,d]$(here we only care about the part concern denomination $d$), will player B call liar? It all depends on whether the bet $[r,d]$ exceeding level $\lambda$ from B's viewpoint. That is, suppose the total number of dice owned by the rest players(except B) is $n$. Then the number of $d$ is a random variable $Y$, which follows the binomial distribution(we can use the normal distribution to approximate it). player B would call liar if the probability of bet $[r,d]$ being good is less than level $\lambda$. That is,
$$ \mathbb{P}_Y(x+Y\geq r)<\lambda.$$
Equivalently,
$$ \mathbb{P}_Y(Y\geq r-x)<\lambda.$$
Let $y_0 :=\min \\{ y|\mathbb{P}_Y(Y\geq y)<\lambda \\} $, the above inequality is equivalent to 
$$ r-x \geq y_0.$$
So we conclude that **player B will call liar iff**  $$ x\leq r- y_0.$$ 

#### **Remark:** $y_0$ can be computed since $Y$ is discrete. In the case where Y has continuous density function, 
$y_0=F_Y^{-1}(1-\lambda)$

### "Payoff":
Now we can calculate payoff $\omega$ of bet $[r,d]$. Let $Z$ be the number of $d$'s rolled by players other than $A$ and $B$, which follows the binomial distribution. we have:

_Suppose player A's rollout is $[s,d]$, player B's rollout has $X$ $d$'s, $y_0$ and $Z$ are defined as above, then player A's payoff $\omega$ by raising bet to $[r,d]$ is_ 

$$\omega([r,d])=-\sum_{x\leq r-y_0}\mathbb{P}_X(X=x)\mathbb{P}_Z(Z<r-s-x)$$
or 
$$\omega([r,d]) =-\mathbb{E}\_X I\_{\\{X\leq r-y_0\\}} F\_Z(r-s-1-X)$$
noticing $Z$ is discrete, where $I$ is the indicator variable.

_Proof: It's straight forward and we only explain the first equation. Player A will lose a dice, only when_
* Player B call liar, i.e, $x\leq r-y_0$
* Bet $[r,d]$ is bad, that is, $s+x+Z < r$

In this case, the expected payoff is $\mathbb{P}_Z(s+x+Z<r)$, and the total expectation is the weighted sum.
#### Remark, the real payoff is actually less than the payoff here, because as the game continues, there is still chance for player A to lose dice. 


## some theoretical thoughts on $\lambda$ : 
The general calculation is feasible yet tedious due to its finite nature. We'll instead use the standard **univariate**  normal distribution. 

Suppose $A$ and $B$'s rollout come from the standard normal distribution, while the sum of rollouts of the other players is $Z\sim N(0, \sigma^2)$, where $\sigma^2$ is the number of other players. Furthermore, suppose the rollout of A and B are $S=s$ and $X$, respectively. And the bet is $r$, then the payoff of A call liar is 
$$\omega_0=-\mathbb{P}_Y(Y+s\geq r)=-\lambda, $$ where $Y\sim N(0,\sigma^2+1)$.
Let $y_0=F\_Y^{-1}(1-\lambda)$, we have $$y_0=r-s.$$

On the other hand, if A raises $r$ to $r+\delta$ ($\delta$ is arbitarily small), then the "payoff" is 
$$\omega(r)=-\mathbb{E}\_X I\_{\\{X\leq r-y_0\\}} F\_Z(r-s-X).$$
That is,
$$\omega(r)=-\int_{-\infty}^{r-y_0}F\_Z(r-s-x)dF\_X(x)$$

Now if we set $\omega_0=\omega(r)$, we have
$$ 1-F\_Y(y_0)=\int_{-\infty}^{r-y_0}F\_Z(r-s-x)dF\_X(x)$$
That is,
$$ \int_{-\infty}^s F\_Z(y_0-x)dF\_X(x)+F\_Y(y_0)=1$$
where $X\sim N(0,1)$. 

Now in the case $s=0, \sigma^2 = 3$, we can solve $y_0=0.5775$, $\lambda=0.2818$.