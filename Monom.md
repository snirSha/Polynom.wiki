Represent a simple "Monom" of form ax^b, where a is a real number and b
is an integer (summed a none negative)

The constructors:

*constructor with two parameters (a and b)

*copy constructor - copy



The functions:

*getters and setters of coefficient (a), and power(b)

*derivative - take the monom and caculate it's derivative

*f(x) - the x is a real number and the function calculate the number of ax^b

*isZero - check and return if the coefficient is zero

*Monom(String s) - get a string and check if it is in the format of ax^b

*helpCheckCoe - a helper function that checks if the string is a normal coefficient (real number)

*checkIfNum - a second helper function that check if the string is a integer (every character is
between 0 to 9)

*add(Monom m) - add one Monom with another if the powers are equals

*substruct(Monom m) - same as add but now we substruct between Monoms

*multipy(Monom d) - multiply one Monom with another (multiply the coefficient and adds the
powers)
*toString - the print function

*equals(Monom m) - check if one Monom equals to another
