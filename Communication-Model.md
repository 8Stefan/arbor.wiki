## The linear model
First, a number of benchmark tests was dry-ran, with the following parameters:
* name: "test"
* num-cells-per-rank: _cpr_
* num-ranks: _nr_
* num-synapses: 1000
* duration: 100
* min-delay: 10
* spike-frequency: 100
* realtime-ratio: 0.1

The parameters _cpr_ and _nr_ take values from the sets (1, 4, 10, 40, 100, 400, 1000, 4000, 10000) and (100, 250, 1000, 2500, 10000), respectively, which yields a total of 9*5=45 tests. The times _t_ all the programs spent in the **walkspikes** process were measured and a graph _t(nr\*cpr)_ was plotted. From this graph, the data sets corresponding to test runs with the same _cpr_ were identified and the process was repeated for those with same _nr_, with the following results:

![](https://dm2302files.storage.live.com/y4p9si2u10mIB2p_dVGgbndV0XvVOT9Xn4n53j1_6MoYjbYlcqA0wYfI-Gw64DSdpW35zzBuuNMSRCbNnC9zX8Y8N190VPcj4-C33IqQFYN6IbA1ekgXgki-2zXSiyXFD6u4OZLLECsxdnw5L6gdLudU3mOZy9B4qEy_L0hxeUWKJiEGsm2CaCXD0rUop80w8nzQ3sLZYYSU6lVjsKaPHP7uiXQssJjl3JZsIrPzlBjr6o/SameCPRGraph.svg?psid=1&width=2493&height=2048)