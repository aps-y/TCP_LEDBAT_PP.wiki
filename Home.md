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


Our Implementations - 
Reference - https://github.com/silviov/TCP-LEDBAT

1) We have made 