--------------------------------------------------------------------------------------------------------------------------
                                                Flex
--------------------------------------------------------------------------------------------------------------------------

Very important this will help center all of your text. Just dump this in your file and makes sure to add the class id as centeredwords 
 .centeredWords {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

Better way to align things???? WHAT WHY DIDNT WE KNOW THIS???

this defines a flex container it can be inline or block and it affects all of its children. 
.container {
  display: flex; /* or inline-flex */
}


Flex direction defines the main axis which means the direction flex items are placed in the flex container. Flex is a single direction layout concept. Its very good for vertical columns or horizontal rows! 
.container {
  flex-direction: row | row-reverse | column | column-reverse;
}

row (default): left to right in ltr; right to left in rtl
row-reverse: right to left in ltr; left to right in rtl
column: same as row but top to bottom
column-reverse: same as row-reverse but bottom to top


Flex wrap this changes the flow of flex and makes things wrap around things. 
.container{
  flex-wrap: nowrap | wrap | wrap-reverse;
}

nowrap (default): all flex items will be on one line
wrap: flex items will wrap onto multiple lines, from top to bottom.
wrap-reverse: flex items will wrap onto multiple lines from bottom to top.


Flex flow is shorthand for the other flex properties 
flex-flow: <‘flex-direction’> || <‘flex-wrap’>

Justify content is really cool it defines the alignment along the main axis. You can use it to move around and distribute free space when needed. Its really good to customize the look of your flex and fix overflow if there is any.

.container {
  justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;
}


(so many commands some of these dont work in all browsers. Safest are flex-start, flex-end, and center) 
flex-start (default): items are packed toward the start of the flex-direction.
flex-end: items are packed toward the end of the flex-direction.
start: items are packed toward the start of the writing-mode direction.
end: items are packed toward the end of the writing-mode direction.
left: items are packed toward left edge of the container, unless that doesn't make sense with the flex-direction, then it behaves like start.
right: items are packed toward right edge of the container, unless that doesn't make sense with the flex-direction, then it behaves like start.
center: items are centered along the line
space-between: items are evenly distributed in the line; first item is on the start line, last item on the end line
space-around: items are evenly distributed in the line with equal space around them. Note that visually the spaces aren't equal, since all the items have equal space on both sides. The first item will have one unit of space against the container edge, but two units of space between the next item because that next item has its own spacing that applies.
space-evenly: items are distributed so that the spacing between any two items (and the space to the edges) is equal.

Align items 

stretch (default): stretch to fill the container (still respect min-width/max-width)
flex-start / start / self-start: items are placed at the start of the cross axis. The difference between these is subtle, and is about respecting the flex-direction rules or the writing-mode rules.
flex-end / end / self-end: items are placed at the end of the cross axis. The difference again is subtle and is about respecting flex-direction rules vs. writing-mode rules.
center: items are centered in the cross-axis
baseline: items are aligned such as their baselines align