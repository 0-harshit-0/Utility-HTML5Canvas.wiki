# Welcome to the Utility-HTML5Canvas wiki!

description

***

## Stack.js

By default size of stack is set to 10. But knowing JavaScript's dynamic nature it's size can be stretched to any limit. So, to prevent this an error will be thrown and instruction will be stopped.
I will be using 'myStack' as an example variable.

* Create a new Stack Object:<br>
  `let myStack = new Stack();`

* Create a new Stack Object with size:<br>
  `let myStack = new Stack(size_of_your_choice);`

* Push elements into Stack:<br>
  `myStack.push(value);`<br>
 **This function returns the _stack array_**

* Pop element from Stack:<br>
  `myStack.pop();`<br>
 **This function returns the _popped value_**

* Peek elements of Stack:<br>
  `myStack.peek();`<br>
 **This function also returns the _stack array_**

***

## Vector2D.js

Library only provides static function.
I will be using 'v' as an example variable name.

* Create a new (0,0) vector:<br>
  `let v = new Vector();`

* Create a new vector at (x,y):<br>
  `let v = new Vector(x, y);`

* Addition of Vectors:
  1. add two vector:<br>
    `Vector2D.add(vector_object, vector_object);`
  2. addition of vector and a constant:<br>
    `Vector2D.add(vector_object, constant);`

* Multiplication of Vectors:
  1. multiplying two vector:<br>
    `Vector2D.mul(vector_object, vector_object);`
  2. multiplication of vector and a constant (or scaling a vector):<br>
    `Vector2D.mul(vector_object, constant);`

* Subtraction of Vectors:
  1. Subtract two vector:<br>
    `Vector2D.sub(vector_object, vector_object);`
  2. Subtraction of vector and a constant:<br>
    `Vector2D.sub(vector_object, constant);`

* Division of Vectors:
  1. Divide two vector:<br>
    `Vector2D.div(vector_object, vector_object);`
  2. Division of vector and a constant:<br>
    `Vector2D.div(vector_object, constant);`
