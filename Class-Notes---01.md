                                             Functions and arrow functions 
--------------------------------------------------------------------------------------------------------------------------
function Cat(name, color){
  this.name = name
  this.color = color

}
//arrow functions are not a good idea when using a constructor. They will bubble up to whatever is outside of it. Its like moving outside a folder. 
Cat.prototype.sayHi = () => {
  console.log(`hello ${this.name} you are ${this.color}`);
}


var jerry = new Cat('Jerry', 'deep brown');

jerry.sayHi();
//regular function
// function sayHi(){
// stuff goes here 
// }

// arrow function
//var sayHi = () => {
//   stuff goes here
// }
//invokes like a normal function
--------------------------------------------------------------------------------------------------------------------------
                                                       SMACCS
--------------------------------------------------------------------------------------------------------------------------

5 categories 
Base - the default rules 
Layout - general rules for major sections of out document 
Modules - rules that target smaller reusable pieces 
State - rules that are meant for providing styling for different app states 
Theme - rules for general look and feel of the entire site 


Mobile Responsive - a history 
- LETS MAKE IT SMALLER 
- Then lets make 2 websites because reasons?
- Current Solution is responsive web design

Put meta tag in the head
Meta tags <meta name="viewport" content="width=device-width, initial-scale=1">

@media only screen and (max-width:500px){

//put css rules for devices with screens less than 500px (this is an example number) 

}

--------------------------------------------------------------------------------------------------------------------------
                                                         White Boarding
--------------------------------------------------------------------------------------------------------------------------

Step 1 - Problem Domain 
Step 2 - Inputs and Outputs: use examples visual for each one 
Step 3 - Visualization: show the process with visuals arrows and pictures 
Step 4 - Algorithm: In words how do you solve the problem. Bullet points are good
Step 5 - Pseudo Code: Write down what it looks like so anyone can follow it
Step 6 - Code: 
Step 7 - Test code: Use your inputs and outputs and run it through. Act like you are the PC
Step 8 - Efficacy or BigO - Math that is in 401 

Example 

Step 1 - Function takes in array gives new array with all even numbers. Return empty array if no even numbers, return empty if empty array

Step 2 - input: new array of any length  Output: array with only even numbers

Step 3 - pictures pictures 

Step 4 - Write a function to take in array. Iterate through array by index. Evaluate each value, if the value is even add it to the new array. When array is complete, return new array. If there are no even numbers return empty array. If the input array is empty return empty array 

Step 5 - function
         new array 
         for loop
         if array[i]%2 == 0
         push into new array 
         return new array 

Step 6 - function even(arr){
         let new arr = []

         for(let i = 0; i < arr.lenght; i++){
              new arr.push(arr[i]);
         }
         }
              return newarr;
         }
--------------------------------------------------------------------------------------------------------------------------
                                                         For Each
--------------------------------------------------------------------------------------------------------------------------

// const arr = [4, 8, 2];

// for(let i = 0; i < arr.length; i++){
//   console.log(arr[i]);
// }

// arr.forEach((value) => {
//   console.log(value);
// })


// arr.forEach((value, index, array) => {
// 	console.log('value = ', value, 'index = ', index, 'array =', array);
// });


// Example: make an array of numbers that are exactly one larger than the values that currently in an array.

// const myArr = [4, 5, 2, 6];
// const newArr = [];


// myArr.forEach(value => {
//   newArr.push(value + 1);
// })

// console.log(newArr);
// console.log(newArr);
////////////////////////


// CHALLENGE: WRITE A FUNCTION CALLED CALLBACK THAT TAKES IN AN NUMBER AND AN ARRAY. IF THE NUMBER IS DIVISIBLE BY 2, IT POPS A VALUE OFF OF THE ARRAY.

const bob = (number, array) => {
  if(number % 2 === 0){
    array.pop();
  }
}


// CHALLENGE: WRITE A FUNCTION THAT ITERATES OVER AN ARRAY AND RUNS THE CALLBACK FUNCTION YOU WROTE ABOVE ON EACH VALUE. 

const runCallback = (array, callback) => {
  array.forEach(number => {
    callback(number, array);
  })
}

const arr = [1, 2, 3, 4, 5];
runCallback(arr, bob);

console.log(arr);
--------------------------------------------------------------------------------------------------------------------------
                                                         
--------------------------------------------------------------------------------------------------------------------------
// const arr = [4, 8, 2];

// for(let i = 0; i < arr.length; i++){
//   console.log(arr[i]);
// }

// arr.forEach((value) => {
//   console.log(value);
// })


// arr.forEach((value, index, array) => {
// 	console.log('value = ', value, 'index = ', index, 'array =', array);
// });


// Example: make an array of numbers that are exactly one larger than the values that currently in an array.

const myArr = [4, 5, 2, 6];
const newArr = [];


myArr.forEach(value => {
  newArr.push(value + 1);
})

console.log(newArr);
console.log(newArr);
////////////////////////


// CHALLENGE: WRITE A FUNCTION CALLED CALLBACK THAT TAKES IN AN NUMBER AND AN ARRAY. IF THE NUMBER IS DIVISIBLE BY 2, IT POPS A VALUE OFF OF THE ARRAY.








// CHALLENGE: WRITE A FUNCTION THAT ITERATES OVER AN ARRAY AND RUNS THE CALLBACK FUNCTION YOU WROTE ABOVE ON EACH VALUE. 





--------------------------------------------------------------------------------------------------------------------------
                                                         
--------------------------------------------------------------------------------------------------------------------------
// function Cat(name, color){
//   this.name = name
//   this.color = color

// }
// //arrow functions are not a good idea when using a constructor. They will bubble up to whatever is outside of it. Its like moving outside a folder. 
// Cat.prototype.sayHi = function(){ // <-- this works
// // Cat.prototype.sayHi = () => { <-- this doesnt
//   console.log(`hello ${this.name} you are ${this.color}`);
// }


// var jerry = new Cat('Jerry', 'deep brown');

// jerry.sayHi();
//regular function
// function sayHi(){
// stuff goes here 
// }

// arrow function
//var sayHi = () => {
//   stuff goes here
// }
//invokes like a normal 

// let = use if you reasign
// const = use if you arent going to change


// const arr = [4, 8, 2];

// // for(let i = 0; i < arr.lenght; i++){
// //   console.log(arr[i]);
// // }

// // arr.forEach((value) => {
// //   console.log(value);
// //   })

// arr.forEach((value, index, array) => {
//   console.log('value =', value, 'index =', index, 'array =', array);
// })


// for loop
//          if array[i]%2 == 0
//          push into new array 
//          return new array 

 
const callback = (number, array) => {
  if(number % 2 === 0){
    array.pop();
  }
}



const runCallback = (array, callback) => {
  array.forEach(number => {
    callback(number, array);
  })
}

const arr = [1,2,3,4,5];
runCallback(arr, callback)

console.log(arr);
// if arr[i]%2 == 0{
//   arr.pop[i]
// }
// else{

// }
// myArr.forEach(value => {
//   newArr.push(value + 1);
// })

// console.log(newArr);
// console.log(newArr);
////////////////////////


// CHALLENGE: WRITE A FUNCTION CALLED CALLBACK THAT TAKES IN AN NUMBER AND AN ARRAY. IF THE NUMBER IS DIVISIBLE BY 2, IT POPS A VALUE OFF OF THE ARRAY.








// CHALLENGE: WRITE A FUNCTION THAT ITERATES OVER AN ARRAY AND RUNS THE CALLBACK FUNCTION YOU WROTE ABOVE ON EACH VALUE. 
