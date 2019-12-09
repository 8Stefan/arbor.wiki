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

![](https://gist.githubusercontent.com/8Stefan/30d21a07bfa606f8a2d848fed90749e2/raw/46cb4e588611db2b2ecd9b61eaab34d45c73b7a9/SameNRGraph.svg)

![](https://gist.githubusercontent.com/8Stefan/628f440aef6fdca2969f6258dbdbb2e6/raw/3574b73d60a184f5f1bf4266c9ffa46f0d13cb8e/SameCPRGraph.svg)

The preliminary goal was to fit all those lines linearly in order to create an appropriate function which would return the expected execution time, given _cpr_ and _nr_ as a final product. After fitting the mentioned data sets and analyzing the linear functions, two things have been observed:
* The slope of the lines has no visible correlation with _cpr_ on _nr_ (on appropriate graphs) - thus, it was concluded that the slope is constant (taken as the mean of the slopes), albeit subject to fluctuations.
* The intersections of the functions with the Y-axis seem to be somewhat equidistant - it was assumed that they are linear with _Log(cpr)_ and _Log(nr)_, appropriately.

In order to tackle Y-axis intersections, their coordinates were plotted against _Log(nr)_ (likewise for _Log(cpr)_:

![](https://gist.githubusercontent.com/8Stefan/fc138ff9d60e7831b6a0c66b3d780c81/raw/2433397e027e57b229429ea0bbca82435855966e/YRanksGraph.svg)