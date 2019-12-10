Functions_GUI class represent a collection of Complex_Function, the class can draw the functions of a graph.

boolean add(function e): add function to the collection.

boolean addAll: add a collection of functions.

void clear(): remove all functions.

boolean contains(Object o): check if contains an object o in it.

boolean containsAll: check if a collection is part of this collection.

boolean isEmpty(): check if empty.

Iterator<function> iterator(): return an iterator.

boolean remove(Object o): remove object o from the collection.

boolean removeAll: remove a collection from this collection.

int size(): return the size of the collection.

Object[] toArray(): return an array of the collection.

String toString(): return String of all the functions.

void initFromFile(String file): this function init a new collection of function from a String, it seperate the function with '\n'

void saveToFile(String file): save the collection under the name of the String.

void drawFunctions(int width, int height, Range rx, Range ry, int res): draw the collection, using the parameters given to the function.

void drawFunctions(String json_file): draw the collection using the parameters from the json file.



<img width="654" alt="function" src="https://user-images.githubusercontent.com/53051032/70541268-67804200-1b6f-11ea-890a-3643fb93e4f4.png">
