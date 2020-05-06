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

### Batch experiments

So what is batch? Batch means a group. So when you want to do a group of experiments, use batch mode. Batch mode gives user no control. So your experiment should have a stopping condition. This stopping condition should not be in your model but explicitly in the batch statement (`until`). 

You can control the group of experiments by repeating one experiment multiple times (`repeat`) or one experiment per a set of parameters (`method`)  or both.