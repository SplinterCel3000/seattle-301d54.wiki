Errors in code 

console.log(foo) // Uncaught ReferenceError: foo is not defined

foo = 'Hello' // Uncaught ReferenceError: foo is not defined
let foo

This means that what you are logging wasnt defined.

Fix this by declaring the variable and making sure its in the correct scope. 


var foo= []
foo.length = foo.length -1 // Uncaught RangeError: Invalid array length

This would not run because then length is invalid. Change it to fix the bug. 




Debugging  

One of the biggest ways to debug something is to just console log what your trying to do and read the response. 

Using breakpoints to stop your code will also be a help. Seeing where and when something causes an issue can be very helpful to understanding why your code isnt working. 

Errors are always helpful to a developer. Seeing the error can sometimes be more helpful than seeing the code. Pay close attention to when and where the error is happening. They will give you a short summary and a line that caused the error. USE THAT TO YOUR ADVANTAGE!!!




