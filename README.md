# Die Hard With a Vengeance brain teaser

The movie "Die Hard With a Vengeance" was broadcasted on TV last week.

I won't comment on the movie, but on this scene where Bruce Willis and Samuel Jackson struggle with two empty jugs, with no other indication than there capacity: one jug is 5 gallons large, and the other is 3 gallons.
They can fill the jugs from a fountain of water, empty them to a sink, or pour some water from one jug into the other.
They are asked to fill the 5 gallons jug with exactly 4 gallons of water.

How can they manage to do that ? With as few moves as possible ?
Is it possible to get other volumes, from 1 to 8 gallons of water as well ?
What about jugs with different capacities ?
What if there are more than two jugs ?

The program here answers all these questions.
It finds the shortest ways to get each of the possible capacities with all the jugs (using brute force).

## Usage

Pass the volume of each jug as parameter.
There can be more than 2 jugs, some jugs can have the same capacity.

## Examples

### From the movie

* Two empty jugs hold 3 gallons and 5 gallons, respectively.
* How to fill one of the jugs with exactly 4 gallons of water ?

```
$ make
$ ./die_hard
Usage: ./die_hard volume [volume]...
$./die_hard 3 5
The volume 1 is reachable in no less than 4 moves:
 {0/3} {0/5} =( ~>3)=> {3/3} {0/5} =(~3~>)=> {0/3} {3/5} =( ~>3)=> {3/3} {3/5} =(~2~>)=> {1/3} {5/5} 
The volume 2 is reachable in no less than 2 moves:
 {0/3} {0/5} =( ~>5)=> {0/3} {5/5} =(~3~>)=> {3/3} {2/5} 
The volume 3 is reachable in no less than 1 moves:
 {0/3} {0/5} =( ~>3)=> {3/3} {0/5} 
The volume 4 is reachable in no less than 6 moves:
 {0/3} {0/5} =( ~>5)=> {0/3} {5/5} =(~3~>)=> {3/3} {2/5} =(3~> )=> {0/3} {2/5} =(~2~>)=> {2/3} {0/5} =( ~>5)=> {2/3} {5/5} =(~1~>)=> {3/3} {4/5} 
The volume 5 is reachable in no less than 1 moves:
 {0/3} {0/5} =( ~>5)=> {0/3} {5/5} 
The volume 6 is reachable in no less than 3 moves:
 {0/3} {0/5} =( ~>3)=> {3/3} {0/5} =(~3~>)=> {0/3} {3/5} =( ~>3)=> {3/3} {3/5} 
The volume 7 is reachable in no less than 5 moves:
 {0/3} {0/5} =( ~>5)=> {0/3} {5/5} =(~3~>)=> {3/3} {2/5} =(3~> )=> {0/3} {2/5} =(~2~>)=> {2/3} {0/5} =( ~>5)=> {2/3} {5/5} 
The volume 8 is reachable in no less than 2 moves:
 {0/3} {0/5} =( ~>3)=> {3/3} {0/5} =( ~>5)=> {3/3} {5/5} 
```

* Answer: The volume 4 is reachable in no less than 6 moves.

### Other examples with three jars

```
$ ./die_hard 7 11 73
...
The volume 82 is reachable in no less than 17 moves:
 {0/7} {0/11} {0/73} =( ~>11)=> {0/7} {11/11} {0/73} =(~7~>)=> {7/7} {4/11} {0/73} =(~7~>)=> {0/7} {4/11} {7/73} =(~4~>)=> {4/7} {0/11} {7/73} =( ~>11)=> {4/7} {11/11} {7/73} =(~3~>)=> {7/7} {8/11} {7/73} =(~7~>)=> {0/7} {8/11} {14/73} =(~7~>)=> {7/7} {1/11} {14/73} =(~7~>)=> {0/7} {1/11} {21/73} =(~1~>)=> {1/7} {0/11} {21/73} =(~11~>)=> {1/7} {11/11} {10/73} =(~6~>)=> {7/7} {5/11} {10/73} =(~7~>)=> {0/7} {5/11} {17/73} =(~5~>)=> {5/7} {0/11} {17/73} =(~11~>)=> {5/7} {11/11} {6/73} =(~2~>)=> {7/7} {9/11} {6/73} =( ~>67)=> {7/7} {9/11} {73/73}
...

$ ./die_hard 3 11 11
...
The volume 7 is reachable in no less than 11 moves:
 {0/3} {0/11} {0/11} =( ~>11)=> {0/3} {0/11} {11/11} =(~3~>)=> {3/3} {0/11} {8/11} =(~3~>)=> {0/3} {3/11} {8/11} =(~3~>)=> {3/3} {3/11} {5/11} =(~3~>)=> {0/3} {5/11} {6/11} =(~3~>)=> {3/3} {2/11} {6/11} =(~3~>)=> {0/3} {2/11} {9/11} =( ~>2)=> {0/3} {2/11} {11/11} =(~3~>)=> {3/3} {2/11} {8/11} =(3~> )=> {0/3} {2/11} {8/11} =(~3~>)=> {3/3} {2/11} {5/11}
...
```
