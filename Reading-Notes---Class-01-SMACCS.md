----------------------------------------------------------------------------------------------------------------------------     
                                                      Floats
----------------------------------------------------------------------------------------------------------------------------

Float is a CSS positioning property. You can think of it as text moving around an image. 

#sidebar {
  float: right;			
}


There are four values of float. Those are left, right, none, and inherit. 

Left - moves left 
Right - moves right
None - is default it doesnt do anything
Inherit - It assumes the float value from the parent

Floats are mostly used for moving text around an image but can be used to help position things as well. 

One important tip to remember is removing a float or using clear. 
Clear is the sister property of float and is used to move things down past the float. 

#footer {
  clear: both;			
}

Clear is useful if you have an item you need to reset or break away from the float in a sense. 

Clear has four values. Both, right, left, none (inherit works on some browsers) 
Both - clears floats on both sides
Right - clears float on right
Left - clears float on left
None - used to remove a clear value from a cascade. 


this clears floats after this block. 
.clearfix:after { 
   content: "."; 
   visibility: hidden; 
   display: block; 
   height: 0; 
   clear: both;
}
