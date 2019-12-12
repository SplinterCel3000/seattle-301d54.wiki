Functional programming - its a paradigm which is a style of building the structure and elements of computer programs. 

Pure functions - It returns the same result if given the same arguments and it does not cause any observable side effects 

if the function reads external files its not pure

Any function that relies on a random number generator cant be pure 

Observable side effects examples 

Modifying the global 

let counter = 1;

function increaseCounter(value) {
  counter = value + 1;
}

increaseCounter(counter);
console.log(counter); // 2

Benefits of a pure function 

its easier to test. 
