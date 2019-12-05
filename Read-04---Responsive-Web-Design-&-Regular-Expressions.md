Grids Grids Grids 

Grid-column-start and grid-column-end are lines of code that help CSS elements over in a row and grid fashion. 

For example in the code we were writing we could move the water over the carrots by changing the values in the grid-column-start or end. 
 

this moves it forward 
#water {
  grid-column-start: 1;
grid-column-end: 5;
}


this moves it backwards

#water {
  grid-column-start: 5;
grid-column-end: 2;
}

Negative numbers start moving things from the right side instead of left
#water {
  grid-column-start: 1;
grid-column-end: -2;
}

this moves the water from the start position 1 time. 
you can use this to move directly control what direction and how many spaces you need without taking over the whole row. 
#water {
  grid-column-start: 2;
grid-column-end: span 2
}

By far this seems like the one with the most control. You can choose exactly what vertical grid line you want to start and end at. 

#water {
grid-column: 4 / 6;
}

This controls the vertical starting position 
#water {
grid-row-start: 3
}

 Short hand to set multiple vertical points 
#water {
grid-row: 3/6
}

You can use both to set the exact spot you want on horizontal and vertical. 
#poison {
grid-column: 2;
grid-row: 5; 
}
#water {
grid-column: 2/6;
grid-row: 1/6
}


A short hand version of all of this is like so. You can combine all of it on one line to keep the code short and clean. The order is  grid-row-start, grid-column-start, grid-row-end, followed by grid-column-end.
#water {
grid-area: 1/2/4/6
}

By default, all grid items have an order of 0, but this can be set to any positive or negative value, similar to z-index.
This is really useful to move around things that you may need to come after a different element. 

.water {
  order: 0;
}

#poison {
order: 1
}
You can also use negatives to swap the order. This would make the poison come before the water. 
.water {
  order: 0;
}

.poison {
order: -1
}

this command can change how many grids we have. 
grid-template-columns: 50% 

If you take the above command and instead of a percent you add 5fr for example it can split the grids into fractions. 


