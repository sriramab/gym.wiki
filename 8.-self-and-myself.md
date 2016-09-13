+self and myself 

Self and Myself are two pseudo variables that would confuse you in the beginning. These two pseudo variables help us in interacting across species.  For us to remember, follow this crude rule. The length of `self` is four (4) characters while the length of `myself` is six (6) characters. That is, the length of `self` is shorter than the length of `myself`. That is, the reach of `self` is shorter than `myself`. 

Consider this example:  

There are two species aa and bb. Both have an integer variable a and b resp. a is not assigned, but b is assigned value of 0. Now I want to access the variable b of species bb in species aa, and also assign the value of b (of species bb) to value of a ( of species a) 

Remember our crude rule? longer/ shorter? Now look carefully, inside the ask block, `self` will have the shortest reach and `myself` will have the farthest reach. Within ask, `self` reaches ask first and then outside of ask. But our ask, that is reached first by `self`, refers to bb. So, `self` refers to bb. And therefore `myself` refers to the farthest that is the species in which in which we have the ask block. In this case, `self` refers to bb and `myself` refers to aa. Therefore when we use the . (dot) operator, `myself` gives access to variable a of species aa and `self` gives access to k of species bb.
That is all.

```
species aa{  
	int a;  
	init{  
		ask bb{  
			myself.a<-self.k;  
		}  
	}  
	aspect d{  
		draw shape color:#green;  
	}  
}  

species bb{  
	int b<-0;  
	aspect d{  
		draw shape color:#red;  
	}  
}
```
