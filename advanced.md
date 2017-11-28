### Topology

```
float distance <- distance_to ( agent, agent ) using topology(my_graph);
```

or 

```
float dist <- 0.0;
using topology(my_graph) {
    dist <- (self.location distance_to target.location);
}
```