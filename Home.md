                               Polynom-Project

Authors
Snir Shaharabani 204040687

Omer Kalif 311123780




About the project
There are two main classes:

Monom class - Represent a simple "Monom" of shape ax^b, where a is a real number and b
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



Polynom class – Represents a simple “Polynom” of shape a1x^b1 + a2x^b2 + ……+ anx^bn.
Where a1,...an are real numbers and b1,…bn are integers.

The data structure we use is ArrayList of Monoms.

The constructors:

*default constructor – initialize the ArrayList with zero Monoms

The functions:

*Polynom(String s) – get a string and check if it in the format of polynom

*f(x) - the x is a real number and the function calculate the number of a1x^b1 + a2x^b2 +…..

*add(Polynom_able p1) - add one polynom with another

*add(Monom m) - add monom to the polynom

*substruct(Monom m1) – substruct the Monom from the Polynom

*substruct(Polynom_able p1) – substruct one polynom with another

*multiply(Polynom_able p1) – multiply one polynom with another

*multiply(Monom m1) – multiply polynom with monom m1

*equals(Polynom_able p1) – checks if polynom one equals with another

*isZero() – checks if the polynom equals zero for any x

*root(double x0, double x1, double eps) - Check if the Polynom is crossing the x line, if so
returns the value of x that make the Polynom cross it

*copy() - Copy the Polynom to other Polynom

*derivative() - return the derivative Polynom

*area(double x0, double x1, double eps) - calculate the area between the function and the x line

*iteretor() - creating iterator

*toString() – the print function

*remove_Zeroes() – removes monoms that equals to zero
Sources:
*https://en.wikipedia.org/wiki/Riemann_integral

*https://docs.oracle.com/javase/7/docs/api/java/util/Iterator.html

*https://www.geeksforgeeks.org

*https://stackoverflow.com

*https://github.com https://www.java-forums.org
