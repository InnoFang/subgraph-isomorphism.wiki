If you want to find a subgraph isomorphism between two graphs in a simpler way, you can use [MatchHelper](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/util/MatchHelper.java)

```
String sourceGraphPath = "...";
String targetGraphPath = "...";

try {
    MatchHelper.testIsomorphismAlgorithm(
        targetGraphPath,
        sourceGraphPath,
        UllmannState.class,
        new GraphDBDataSet(),    // source graph reading strategy
        new GraphDBDataSet(),    // target graph reading strategy
        mapping -> {
            System.out.println(mapping.toString());
            return false;
        }
    );
catch (Exception e) {
    e.printStackTrace();
}
```