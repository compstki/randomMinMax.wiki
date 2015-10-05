* the main purpose of objects in this class is to **store** data values
* there are also some _simple methods_ to create a value, display a value and also to return a value

code

    import java.util.Random;    
    import javax.swing.JOptionPane; 
These are two module libraries, a module library is pre-written, pre-tested and pre-compiled code.
Programmers can link ready-made modules to their own programs, this allows extra features without extra work.
java.util.random helps with random numbers
import javax.swing.JOptionPane helps with user interface features such as dialog boxes.

    public class DATA {
    
    }
This code names the class and marks the start and end of the definition. All other code is contained inside the curly brackets { }.

    private Random randomGenerator = new Random();
    private int randomNumber;

* declare an object which can make random number values
* declare an integer variable _randomNumber_ to store a random number


    public DATA() {
        // two alternative ways to set up a value, random number or keyboard entry
        // makeData();
        // enterData();
    }

The constructor method is used whenever a new DATA() call is made. The constructor has the same name as the class.
This constructor has two (commented out) calls to other methods inside the DATA class. makeData will use a random number generator while enterData will ask the user to enter values via the keyboard. Only one should be uncommented at a time. They provide alternatives for demonstration purposes.
