**Zero Intelligence**

AI Zero Intelligence(ZI) is based on statistical assumptions and z-score. This AI is largely deterministic.
***
## General Idea:
The result of the player's own dice is known while those of others follow the binomial distribution, which can be approximated by the normal distribution. So the idea would be calculating the z-score of a bet: if the z-score exceeds a predetermined level, it calls "liar"; otherwise, it raises the bet.

## Calculate z-score:
we'll show the calculation through an example. 
Let's say we have 5 dice, and the total number of dice the other players have is 36. Suppose our roll result is one 2 and four threes, it's represented by an array [0,1,4,0,0,0]. Now for the 36 dice owned by others, the mean will be [6,12,12,12,12,12]( remember 1 is wild !) and the standard deviation is [s1,s2,s2,s2,s2,s2], where s1=\sqrt(36*(1/6)*(1-1/6)), s2=\sqrt(36*1/3*(1-1/3)). Now someone bet sixteen threes, which is represented as [16,3], has z-score calculated as follows:
my_expectation=[0,1,4,0,0,0]+[6,12,12,12,12,12]=[6,7,16,12,12,12]
and z_score= (16-16)/s2=0

## 