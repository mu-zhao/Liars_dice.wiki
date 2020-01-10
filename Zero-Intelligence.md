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
Now suppose the previous bet does not exceed the call level, then we need to raise the bet, for which we have to calculate the payoff of each legit bet. So what is the model that characterizes the payoff? Well, we need to parameters, say, for a legit bet [17,3], we need to know the probability of this bet being bad, say p, and next player call liar, say $q$. Then the possibility of losing a die would be $pq$, and the expected payoff would be defined as  $-pq$, the gain of dice.

### calculate $p$:
$p$ is fairly easy to calculate, we can just use the z-score. We find the z-score of the bet, say [17,3], then p is the cdf of normal distribution. We can get a more accurate result by using the binomial distribution.

### calculate $q$:
To calculate $q$, we would have to understand the behavior of the next player. Here we need to make the assumption (or "hold the belief " -- in game theory jargon) that the next player will call if the bet exceeds a certain level. 

