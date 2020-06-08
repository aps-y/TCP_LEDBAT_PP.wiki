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

Reference2 -> Git Repo - https://github.com/silviov/TCP-LEDBAT

Our Implementations - 

1) Added new global variables ledbat_pp_constant_num, ledbat_pp_constant_den, and min_cwnd

2) Updated struct ledbat - added new variables first_ss, next_slowdown, slowdown_start

3) Added a new state to enum tcp_ledbat_state - LEDBAT_SLOWDOWN

4) Implemented a modified slow_start function - tcp_ledbat_slow_start()

5) Made the necessary changes in cwnd calculations.

6) Implemented slowdown phase for TCP-LEDBAT++


-> Using the function tcp_in_slow_start() to check if tcp will go into slow start or not.


