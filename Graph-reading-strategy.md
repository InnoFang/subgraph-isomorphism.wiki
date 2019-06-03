## Choosing a graph reading strategy

This project include 4 graph reading strategy:

 + [EmailEuCoreDataSet](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/graph/datasets/EmailEuCoreDataSet.java) : read and load [email-Eu-core](https://snap.stanford.edu/data/email-Eu-core.html) data set.
 + [GraphDBDataSet](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/graph/datasets/GraphDBDataSet.java) : read and load [GraphDB](https://github.com/InnoFang/subgraph-isomorphism/tree/master/datasets/graphDB) data set
 + [UnweightedDiGraphDataSet](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/graph/datasets/UnweightedDiGraphDataSet.java) : read and load [Unweighted Digraph](https://github.com/InnoFang/subgraph-isomorphism/tree/master/datasets/unweighted-digraph) data set
 + [UnweightedGraphDBDataSet](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/graph/datasets/UnweightedGraphDBDataSet.java) : read and load unweighted GraphDB data set

Of course you an customize the graph reading strategy, strategy can be implemented according to the format of data set. This can be accomplished by implementing the load method of [DataSetStrategy](https://github.com/InnoFang/subgraph-isomorphism/blob/master/src/main/java/io/github/innofang/graph/datasets/DataSetStrategy.java).

```
public class CustomDataSet implements DataSetStrategy {
    @Override
    public List<Graph> load(String filePath) throws IOException {
        // ... 
    }
}
```

And the usage of strategy are as follow:

```
// specify the graph reading strategy
GraphReader reader = new GraphReader(); 
try {
    List<Graph> sourceGraphs = graphReader.read(sourceGraphFilePath);
    List<Graph> targetGraphs = graphReader.read(targetGraphFilePath);        
    
    // the following code ...
} catch (IOException e) {
    e.printStackTrace();
}
```