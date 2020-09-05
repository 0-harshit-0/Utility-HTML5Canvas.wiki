# Welcome to the Utility-HTML5Canvas wiki!

description

***

## Vector2D.js

Library only provides static function.
I will be using 'v' as a example variable name throughout the guide.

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

