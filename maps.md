# Maps in GAMA

```php
map<int,float> map_if <- [1::1.1, 2::1.2, 3::1.3, 4::1.4];
```

## How to read the keys, values and pairs

```php
write map_if.keys; 
1,2,3,4
write map_if.values;
1.1,1.2,1.3,1.4
write map_if.pairs;
[1::1.1, 2::1.2, 3::1.3, 4::1.4]
```
## How to pick a key based on a value

Given : 

```php
		map<int,list<int>> m <- [1::[1,2,3,4], 2::[2,2,4,8]];
```
		

Here are some examples:
- if you want to get the key corresponding to the value with the max element you can write something like : 


		
```php
		write (m.pairs with_max_of(each.value max_of(each))).key;
```

- if you want the key corresponding to the value with the maximum 4th element (i.e. last one), you can use : 
```php 		
write (m.pairs with_max_of(last(each.value))).key;
``` 
- if you want to get a list of agents,  whose (map)values will satisfy a condition

```php
map<buildings, int> bm <- [buildings[1]::4, buildings[8]::2, buildings[3]::3];
write bm.keys where (each > 2); // this will not work
write bm.keys where (bm[each] > 2); this will work 
```

## How to count list items for each unique item in a map

```php
 [1,1,2,3,3,3,3,4] group_by(each);
returns =  [1::[1,1],2::[2] , 3::[3,3,3,3], ... ])

```

And you can count the length of each of these list :
```php
map<int,list<int>> m <- [1,1,2,3,3,3,3,4] group_by(each);
write m.values accumulate(length(each))
```

# Lists in GAMA
