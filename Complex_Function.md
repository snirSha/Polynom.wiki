Complex_Function class represent two functions and a arithmetic action between them, for exemple:
function_1 = 5x^3
function_2 = Times(4, 2x)
function_3 = Plus(function_1, function_2)
so function_3 will be: (4*2x) + (5x^3).

Constructors:
ComplexFunction(): initialize an empty Complex_Function, use only for initFromString.

ComplexFunction(function f): put f in left and right is null, Operation will be None.

ComplexFunction(Operation p , function f1, function f2): left = f1, right = f2, Operation = p

ComplexFunction(String str, function p1, function p2):
same as the contructor above except the Operation that recive String and turn it to Operation.

Functions:
f(double x): calculate the value of the function in the x point.

initFromString(String s):
recive String and turn it to ComplexFunction.

function copy(): deep copy of the values.

math function: add the math function to the Complex_Function with another function (plus, mul, minus, divide, max, min, comp).

String toString(): return a String of the Complex_Function.

boolean equals(Object obj): check if equals to obj, it is very hard to check if the functions are equals for all x's, so we check if they are equal in a certain range.