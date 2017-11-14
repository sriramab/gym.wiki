1. [How to send an agent to a target based on string matching](https://github.com/sriramab/gym/wiki/exmaples)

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