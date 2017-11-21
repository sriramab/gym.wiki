1. [How to send an agent to a target based on string matching](https://github.com/sriramab/gym/wiki/examples#how-to-send-an-agent-to-a-target-based-on-string-matching)
2. [How to send an agent to a target and spend some time before leaving the target](https://github.com/sriramab/gym/wiki/examples#how-to-send-an-agent-to-a-target-and-spend-some-time-before-leaving-the-target)

## How to send an agent to a target based on string matching

```
/**
* Name: museum visits
* Author: skbhamidipati
* Description: For Bob Souwer; Match a string name to send agent to a target.
* Tags: Tag1, Tag2, TagN
*/

model museum

global {
	/** Insert the global definitions, variables and actions here */
	init{
		create museum number:2{
		shape <- rectangle(2,5);
	}
	museum[0].title<-"vangough";
	museum[1].title <-"rijks";
	create tourist number:1;
	}
}

species tourist skills:[moving]{
	string my_choice<-one_of(["vangough", "rijks"]);
	point my_target ;
	init{
		ask museum{
			if (self.title = myself.my_choice){
				myself.my_target <- self.location;
			}
		}
	}
	
	reflex visit{
		do goto target:my_target;
	}
	
	aspect a{
		draw triangle(3) color:#red;
		draw my_choice color:#red;
	}

	
}

species museum{
	string title;
	aspect a{
		draw shape color:#gray ;
		draw title color:#gray at: {location.x,location.y-3.0};
	}
	
}
experiment museums type: gui {
	/** Insert here the definition of the input and output of the model */
	output {
		display first{
			species museum aspect:a;
			species tourist aspect:a;
		}
	}
}

```

## How to send an agent to a target and spend some time before leaving the target

```
/**
* Name: shoppingTime
* Author: skbhamidipati
* Description: 
* Tags: Tag1, Tag2, TagN
*/

model shoppingTime

/* Insert your model definition here */

global{
	
	init{
		create shops number:4{
			shape <-rectangle(10,7);
		}
		
		create home number:1{
			shape<-triangle(10);
		}
		create shoppers number:1{
			shape <- circle(1);
		}
		
		
		
	}
	
}


species home{
	
	aspect a{
		draw shape color:#orange;
	}
	
	
}
species shops{
	int opening_time <- 10 ;
	int closing_time <- 50 ;
	aspect a{
		draw shape color:#gray;
		draw (name) color:#white;
	}
}

species shoppers skills:[moving]{
	int shopping_allowance <- 5+rnd(5);
	bool I_go_shopping ;
	shops my_shop;
	int counter <-0;
	init{
		I_go_shopping <-flip(0.8);
		my_shop <- one_of(shops);
	}
	
	
	shops  find_a_shop_to_visit{
		return one_of(shops);
	}
	
	
	
	
	reflex shopping_possible when:I_go_shopping{
		
		do goto target:my_shop;
		
		if  empty([self] inside my_shop){
		write "I am walking to " + my_shop;
			
		}
		
		
		if  !empty([self] inside my_shop){
			write "I am inside "+ my_shop +" shop, now I should spend" + shopping_allowance + " min and go to next shop";
			counter <- counter+1;
			if counter >= shopping_allowance{
				my_shop <- one_of(shops); 
				counter <- 0;
				shopping_allowance <- 5+rnd(5);
			}
		} 
		
		
	}
	
	
	
	
	aspect a{
		draw shape color:#blue;
		draw my_shop color:rgb(#red, 0.2);
		//draw link()
	}
}


experiment shopping{
	output{
		display "first" type:java2D{
			species shops aspect:a;
			species shoppers aspect:a;
			species home aspect:a;
		}
	}
}
```