+self and myself 

Self and Myself are two pseudo variables that would confuse you in the beginning. These two pseudo variables help us in interacting across species.  For us to remember, follow this crude rule. The length of `self` is four (4) characters while the length of `myself` is six (6) characters. That is, the length of `self` is shorter than the length of `myself`. That is, the reach of `self` is shorter than `myself`. 

Consider this example:

`> species aa{`
`> 	int a;`
`> 	init{`
`> 		ask bb{`
`> 			myself.a<-self.k;`
`> 		}`
`> 	}`
`> 	aspect d{`
`> 		draw shape color:#green;`
`> 	}`
`> }`

`> species bb{`
`> 	int k<-0;`
`> 	aspect d{`
`> 		draw shape color:#red;`
`> 	}`
`> }`
