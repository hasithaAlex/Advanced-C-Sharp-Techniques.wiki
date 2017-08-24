* Languages such as C++, Pascal, and others support the concept of function pointers that permit you to choose which function you want to call at run time.

* Java does not provide any construct with the functionality of a function pointer, but C# does. Through the use of the Delegate class, a delegate instance encapsulates a method that is a callable entity.

* For instance methods, the delegate consists of an instance of the containing class and a method on the instance. 
* For static methods, a callable entity consists of a class and a static method on the class. Thus, a delegate can be used to invoke a function of any object, and delegates are object-oriented, type- safe, and secure.

There are three steps for defining and using delegates:
1.      Declaration
1.      Instantiation
1.      Invocation

* You declare a delegate with the following syntax:
<pre>delegate void Del1();</pre>
This delegate can then be used to reference any function that returns void and does not take any arguments.

* Similarly, to create a delegate for any function that takes a string parameter and returns a long, you would use the following syntax:
<pre>delegate long Del2(string s);</pre>

You could then assign this delegate to any method with this signature, like so:
<pre>
Del2 d;                // declare the delegate variable
d = DoWork;  // set the delegate to refer to the DoWork method
</pre>

Where the signature of DoWork is:
<pre>public static long DoWork(string name)</pre>


<video width="400" controls>
  <source src="https://www.youtube.com/watch?v=ifbYA8hyvjc" type="video/mp4">
  Your browser does not support HTML5 video.
</video>