We have two algorithm states:
 + [UllmannState](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/lib/UllmannState.java)
 + [VF2State](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/lib/VF2State.java)

Pass `sourceGraph` and `targetGraph` through constructors.

Also if you have ability to extend the [State](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/lib/State.java) to implement another subgraph isomorphism alogrithm, welcome make a pull request!

```
...
for (Graph targetGraph : targetGraphs) {
    for (Graph sourceGraph : sourceGraphs) {
       // choosing an algorithm state
       State state = new UllmannState(sourceGraph, targetGraph);

       // the following code ...
   }
}
...
```