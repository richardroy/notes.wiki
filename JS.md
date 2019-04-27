### Variables
var - var is scoped to the function. If you declare var outside a function it will become global. Not recommended to use a var.
let - let is block scoped. let is meant to be used only when you want to reassign the variable.
const - const is block scoped. You should use this as the default.

### Arrow Functions
They are a shorthand way to declare a function.
The things to note are the arguments variable will not be available in an arrow function.
The arrow function changes the context of 'this' it will adopt the context of the parent where as if you use the standard `function() {}` format it will become
```javascript
box.addEventListener('click', function() {
  //this will be within the context of box
})
box.addEventListener('click', () => {
  //this will be within the context of the parent.
})
```

### Destructing
##### Object
extract properties form an object or array.  
const { firstName, lastName } = this.user;  
// take firstName, but assign it to first  
const { first:firstName, last:lastName } = this.user;  
// assign to diff key, with default value if needed  
const { first:firstName = 'Not Provided', last:lastName } = this.user;  
  
##### Array
const team = ['Richard', 'Ben', 'Shaun', 'Tim'];  
const [ captain, ...players ] = team;  


### Loops
const team = ['Chunk', 'Brisket', 'Shank', 'Short Rib'];  

//Standard
for(let i = 0; i < players.length; 

// Can't use break or continue
cuts.forEach( cut => {
  console.log(cut);
})

//just gets the index, not the value.
//if you add additional functionality to the prototype, it'll iterate over it as well.
for (const index in cuts) {
  console.log(cuts[index]);
}

//Works for all datatypes except Objects.
//Works with break and continue
//Will not include additional functionality thats been added to the prototype 
for (const cut of cuts) {
  console.log(cuts)
}
//To access the index at the same time.
for (const [index, cut] of cuts.entries()) {
  console.log(`${cut} is the ${i} item`);
}

argument is not an array, but is an iterator, can use for (arg of arguments)

//Objects can be used if you get keys,
for(const prop of Object.keys(apple)) {
  const value = apple[prop];
  console.log(prop, value);
}

### Arrays
//need more basic, add start/end/index, remove start/end/index, length etc

Convert a node list to an array.
const people = document.querySelectorAll('.people p')  
const peopleArray = Array.from(people, person => {
  console.log(person)
  return person.textContent;
})
//Will create an array from a list of values.
Array.of(1,2,3,4,5)

//will return once it meets the requirement
//returns undefined if nothing is found.
Array.find(object => object.key === 'value we are looking for')
//returns the index or -1
Array.findIndex(object => object.key === 'value we are looking for')

//will break when a true condition and return true, else false
Array.some(object => object.key === 'value we are looking for')
//will check each array entry, returns true or false
Array.every(object => object.key === 'value we are looking for')

### Spread Operator

