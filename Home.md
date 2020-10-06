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
 **This function returns the _value being pushed_**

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

* Scaling of Vectors:
  1. To a particular number:<br>
    `Vector2D.setMag(constant, vector_object);`
  2. With a vector:<br>
    `Vector2D.mul(vector_object, vector_object);`
  3. With a constant:<br>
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

* Dot Product of Vectors:<br>
    `Vector2D.dot(vector_object, vector_object);`

* Magnitude of Vector:<br>
    `Vector2D.magnitude(vector_object);`

* Normalization of Vectors:<br>
    `Vector2D.normalize(vector_object);`

* Limit the size of a Vector:<br>
    `Vector2D.limit(constant_limit, vector_object);`

* Distance between two Vectors:<br>
    `Vector2D.distance(vector_object, vector_object);`

* Angle between two Vectors:<br>
    `Vector2D.angleBetween(vector_object, vector_object);`

***

## Shapes.js

des...

* Create a new Shapes object and provide canvas context interface as an argument.<br>
  `let s = new Shapes(canvas_context);`

  For example:<br>
    `const ctx = document.querySelector('canvas').getContext('2d');`<br>
    `let s = new Shapes(ctx);`

* Lines:<br>
  `s.line(start_x, start_y, end_x, end_y);`

  For example:<br>
    `s.line(0, 0, 10, 10);`<br>
    `s.fill('gray');`


* Box:<br>
  `s.box(start_x, start_y, width, height);`

  For example:<br>
    `s.box(0, 0, 10, 10);`<br>
    `s.stroke('black');//to make a stroked box`<br>
    `s.fill('red'); //to make a filled box`


* Circle:<br>
  `s.circle(start_x, start_y, radii);`

  For example:<br>
    `s.circle(10, 10, 10);`<br>
    `s.stroke('black');//to make a stroked ball`<br>
    `s.fill('red'); //to make a filled ball`

* Triangle:<br>
  1. Equilateral:
    `s.eqiTri(length, start_x, start_y, rotate_angle);`
    
    **rotate is not mandatory and it's default value is 0.**
    For example:<br>
      `s.eqiTri(10, 10, 10, 10);`<br>
      `s.stroke('black');//to make a stroked triangle`<br>
      `s.fill('red'); //to make a filled triangle`


* Ellipse:<br>
  `s.ellipse(start_x, start_y, radius_x, radius_y, startangle, endangle, rotate, anticlock);`

  **rotate and anticlock are not mandatory and there default values are 0 and false respectively.**

  For example:<br>
    `s.ellipse(10, 10, 10, 10, Math.PI*2, Math.PI*2);`<br>
    `s.stroke('black');//to make a stroked ellipse`<br>
    `s.fill('red'); //to make a filled ellipse`

                                          +++++++++++++end++++++++++++++++