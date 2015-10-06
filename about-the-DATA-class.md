## Purpose
The main purpose of objects in this class is to **store** data values
There are also some _simple methods_ to create a value, display a value and also to return a value
Usually several objects (of class DATA) will be created and stored in an array to allow a list of items to be used in a program

### import
    import java.util.Random;    
    import javax.swing.JOptionPane; 
> These are two module libraries, a module library is pre-written, pre-tested and pre-compiled code.  
> Programmers can link ready-made modules to their own programs, this allows extra features without extra work.  
> _java.util.random_ helps with random numbers  
> _import javax.swing.JOptionPane_ helps with user interface features such as dialog boxes.     

### class
    public class DATA {
    
    }
> This code names the class and marks the start and end of the definition.  
> All other code is contained inside the curly brackets { }.  

### random
    private Random randomGenerator = new Random();
    private int randomNumber;

> _Random randomGenerator = new Random()_ Declare an object which can make random number values  
> _private int randomNumber_ declare an integer variable _randomNumber_ to store a random number, this is the key data value for the DATA object.  

### constructor
    public DATA() {
    makeData();
    enterData();
    }

> The constructor method is used whenever a _new DATA()_ call is made. The constructor has the same name as the class.
> This constructor has two (commented out) calls to other methods inside the DATA class.  
> _makeData_ will use a random number generator while _enterData_ will ask the user to enter values via the keyboard.  
> Only one should be uncommented at a time. They provide alternatives for demonstration purposes.

### makeData
    public void makeData()    {
        randomNumber = randomGenerator.nextInt(100);
    }
This method calls the _nextInt_ method in _randomGenerator_ which returns a random value in the range 0-99  

### enterData
    public void enterData() {
        randomNumber = Integer.parseInt(JOptionPane.showInputDialog("Enter a number ;"));
        while ((randomNumber < 0) || (randomNumber > 100)) {
            randomNumber = Integer.parseInt(JOptionPane.showInputDialog("Error, enter a number ;"));
        }
    }
> This _input validation_ method prompts the user to enter a number, the conditional loop tests whether the number is out of range.  
> If so an error message is displayed and the user must re-key the value. The code converts the type of the user data from String to integer since randomNumber is an int.   
* _JOptionPane.showInputDialog("Enter a number ;")_ displays a dialog box with a text box, an OK button and a cancel button. 
* It returns a String containing the text typed by the user.
* _Integer.parseInt( )_ converts a String value to a twos-complement integer value.  
* _((randomNumber < 0) || (randomNumber > 100))_ is a complex condition, there are two comparisons each of which will result in TRUE or FALSE. The || means OR, so either of the two sub-conditions will make the complex condition true.

### getData
    public int getData()    {
        return randomNumber;
    }

> This is a function method since it returns a value.  
> It is a typical get method which returns the current value of the object's data when requested.  
> Usually an object of another class (ALGORITHM for example) requests the value.  
> Note that the type of the method matches the type of the value being returned.