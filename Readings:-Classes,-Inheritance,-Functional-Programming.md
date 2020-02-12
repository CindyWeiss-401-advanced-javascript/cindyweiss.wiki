# Functional Programming:
Functional programming means programming with a distinction between pure code and impure code.

The important thing to remember in functional programming is 
* Pure code has no side effects. It’s referentially transparent. It means the same results every time you run it & Pure functions return a value solely based on what was passed into it and it doesn’t modify values outside of its scope.

* Impure code contains (and often relies on) side effects, so running it twice is different from running it once.

### Therefore, a pure function can never mutate data, produce no side effects and can be easily reused. 

# Objects and Inheritance:
JavaScript objects use prototype-based inheritance, where when methods or properties are attached to object’s prototype they become available for use on that object and its descendants.
 
### This does not change when using "classes"
When you use class and extends keywords internally JavaScript will still use prototype-based inheritance. It just simplifies the syntax (this is often called “Syntactic Sugar”)and thus is often easier to use by the developer.

# Errors:
* Error messages are super important tools for debugging broken code. 
* It is important to not forget that errors will happen in production. 
* Writing good error messages is critical for finding and fixing bugs in deployed applications.

### Error Cheat Sheet


* **Error**	         _generic error_
* **ReferenceError**     _an attempt was made to access a variable that is not defined_
* **SyntaxError**	 _the javascript is not valid_
* **TypeError**	         _a provided argument was no the allowable type_
* **SystemError**	 _a Node.js error that occurs when a system error has occurred_