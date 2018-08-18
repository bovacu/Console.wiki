# Commands and examples
## var -var_name- -var_value- , -var_name- -var_value- , ...
This commands stores a symbolic variable with a numeric value

    jmath var x 14, y 5, z x

## a() m() d()
a() adds all numbers inside the function, m() multiplies all the numbers inside the function and d() divides them
These commands can be used one inside the others. Each number to add, multiply or divide must be separeted by :

    jmath a(3 : m(4 : 5) : d(6 : -3))

This is just an example, can be mixed as you like. This ops can be used too with var

    jmath var x a(3 : m(4 : 5)), y a(x : -1)

## defined integral
This function is written like this jmath -method- -a- -b- (-n-) -equation-
Must choose between Trapezoid method (written as 'trap' for the command) or Trapezoid with iteration ('trapIter'). 
-a- is the top number of the defined integral and -b- is the bottom number.
-n- is the number of iterations if trapIter is chosen.
The equation MUST be written as a combination of the operands a() m() d().
The variable to use MUST be x.

The next integral should be written like this:
![61](https://user-images.githubusercontent.com/36163709/44300355-15763600-a306-11e8-9e32-6b85c5790c1f.gif)

    jmath defined integral trap 1 -1 a(m(3 : x : x : x) : m(-1 : x : x) : x : -1)
    jmath defined integral trapIter 1 -1 10 a(m(3 : x : x : x) : m(-1 : x : x) : x : -1)

## linearEq
![matrix](https://user-images.githubusercontent.com/36163709/44300394-96cdc880-a306-11e8-908c-58f430b2d849.png)

    jmath linearEq x y z solve x - y +5z = -6 | 3x + 3y - z = 10 | x + 3y + 2z = 5