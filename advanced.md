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

### Inline looping using `collect`

replace c with your species

```
        graph g;
        point a;
        list<agent> c;
        list distance1;
        using topology(g){
            distance1<-c collect (self distance_to a);
        }

```