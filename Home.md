Welcome to the TCP_LEDBAT_PP wiki!

# TCP LEDBAT
Low Extra Delay Background Transport

LEDBAT is a delay-based congestion control algorithm.
It aims to utilize the available bandwidth while with limiting delay increase.

It measures the one-way delay and uses changes in it to limit congestion that the flow itself induces in the network.

Goals of LEDBAT -
1) Utilize all available bandwidth and to maintain a low queuing delay when no other flows are 
   present.
2) Limit the queuing delay it adds to that induced by other traffic
3) To yield easily to standard TCPs that share the same bottleneck link.

# TCP LEDBAT++
Reference1 -> Internet draft -
https://tools.ietf.org/html/draft-balasubramanian-iccrg-ledbatplusplus-00

Set of enhancements from LEDBAT to LEDBAT++
1)Latecomer advantage
2)Inter-LEDBAT fairness
3)Latency drift
4)Low latency competition
5)Dependency on one-way delay measurements

Mechanisms of LEDBAT++
1)Slower than Reno
2)Multiplicative decrease
3)Modified slow start
4)Initial and periodic slowdown
5)Use of Round Trip Time instead of one-way delay



Our Implementations - 
Reference2 -> Git Repo - https://github.com/silviov/TCP-LEDBAT

1) We have made 'Reference2' repository to be compatible with kernel versions i.e. 5.3.x and 
   below which was only supported till 3.3.x.

2) 