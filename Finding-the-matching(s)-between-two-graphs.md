## Finding the first matching

```
Matcher.match(state, new Matcher.Visitor() {
    @Override
    public boolean visit(HashMap<Integer, Integer> mapping) {
        // mapping is the result of isomorphism
        return true;
    }
})
```

Also, if you want to use lambda to refine above code

```
Matcher.match(state, mapping -> {
    // mapping is the result of isomorphism
    return true;
})
```

## Finding all the matchings

```
Matcher.match(state, new Matcher.Visitor() {
    @Override
    public boolean visit(HashMap<Integer, Integer> mapping) {
        // mapping is the result of isomorphism
        return false;
    }
})
```
