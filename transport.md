#### Count

```
path path_followed <- self goto [target::targetLocation, on::the_graph, return_path:: true];
                
list<geometry> segments <- path_followed.segments;
                loop line over: segments {
                 if (line.perimeter > 0) { //to remove the case where the agent is not moving.
                         road the_road <- road(path_followed agent_from_geometry line);
                         if (line overlaps first(the_road.shape.points)) {
                               ask the_road { // a not "road"

                                   walkers  <- walkers + 1;
                               }
                          }
                      }
            
            } 
```