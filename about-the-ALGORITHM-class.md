## Purpose  
* The ALGORITHM class implements the **find minimum** _standard algorithm_.  
* It uses an array of DATA class objects to store a list of number values.  

### the class  
> All properties and methods are contained within the class block.  

    public class ALGORITHM  {
    
    }

### dataList property
> Declare an _array variable_ which can store `DATA` objects.  
> `dataList` is the name of the _variable_.  
> Each element or item will be a `DATA` object, the `[ ]` means that there will be multiple objects.

    private DATA[] dataList;

### constructor  
> The _constructor method_ is used when a new ALGORITHM object is made.  
> A 20 element array is assigned to the variable `dataList`.  
> Each element has the type `DATA`.  
> Note: the elements will be **empty** at this point as no `new DATA` objects have been created yet. Like a car park marked out with 20 bays which are the right size for a car but no cars are yet parked.  

    public ALGORITHM()  {
        // set the size of the array
        dataList = new DATA[20];
    }

### setUpDataList  
> Populates (fills) the 20 elements of array with a new `DATA` object each.  
> `for (int i=0; i<20; i++) { }` sets up a fixed loop (unconditional loop) to repeat 20 times (0-19).  
>> `int i = 0;` defines an integer `i` (index) starting at 0.  
>> `i < 20;` sets the limit for the loop, it checks that the index has not yet reached the limit each time.  
>> `i++` increments or adds 1 to the index at the start of each new loop.  
>> all steps within the `{ }` are executed each repeat of the loop.   

> `dataList[i] = new DATA();` creates a new `DATA` object and stores (assigns) it in the `dataList` array at the position identified by the value of `i` (index).  
>> `dataList[i]` refers to the array at the position indexed by `i`, `i` increases by 1 on each loop so each object is stored in a different array element.  
>> `new DATA()` calls the constructor of the `DATA` class and returns a new `DATA` object ready to be stored

    public void setUpDataList()  {
        // loop for each item in the array
        for (int i=0; i<20; i++) {
            //create a new DATA object and store in next array position
            dataList[i] = new DATA();
        }
    }

### findMinData   
* A standard algorithm to find smallest value in the list,  
* This version tracks the POSITION of smallest value rather than updating the smallest value itself.  

> `public void findMinData() { }` defines the name of the method, the algorithm instructions are within the `{ }`.  
>> (`void` means that this method will not return a value and so is not a function).  

> `int minDataPosition = 0` sets the first array element as the presumed best (minimum) value.  
>> `minDataPosition` will track the **position** in the array of the `DATA` object with the lowest value so far.  

> `for (int i=1; i<20; i++) { }` sets up the loop to index each element from the second `[1]` to the last `[19]`.  
> `if (dataList[i].getData() < dataList[minDataPosition].getData()) { }` compares the value of the next `DATA` object in the array is lower than the lowest value so far.  
>> `dataList[i].getData()` calls the `getData` method of the DATA object in the array element at the current index position to return the value.  
>>> `dataList[i]` refers to the `DATA` object stored in the array element indexed by `i`.  
>>> `.getData()` calls the `getData` method in the `DATA` object, it is a function and returns the value.  

>> `dataList[minDataPosition].getData()` calls the `getData` method of the `DATA` object in the array element at the `minDataPosition` to return the value.  
>>> `dataList[minDataPosition]` refers to the `DATA` object with the lowest value so far by using the `minDataPosition` variable.  

> `minDataPosition = i` update the position of the `DATA` object with the lowest value to the current index.  
> `System.out.print("Position is:" + minDataPosition + " , Value is:");` displays the position as part of a result.  
> `dataList[minDataPosition].displayData();` calls the `displayData` method in the `DATA` object with the lowest value.
> `System.out.println();` displays a final new line.  

    public void findMinData()  {
        int minDataPosition = 0;
        for (int i=1; i<20; i++) {
            if (dataList[i].getData() < dataList[minDataPosition].getData()) {
                minDataPosition = i;
            }
        }
        System.out.print("Position is:" + minDataPosition + " , Value is:");
        dataList[minDataPosition].displayData();
        System.out.println();
    }