## Purpose  
> The ALGORITHM class implements the **find minimum** _standard algorithm_.  
> It uses an array of DATA class objects to store a list of number values.  

### the class  
> All properties and methods are contained within the class block.  

    public class ALGORITHM  {
    
    }

### dataList property
> Declare an _array variable_ which can store _DATA_ objects.  
> _dataList_ is the name of the _variable_.  
> Each element or item will be a _DATA_ object, the **[ ]** means that there will be multiple objects.

    private DATA[] dataList;

### constructor  
> The _constructor method_ is used when a new ALGORITHM object is made.  
> A 20 element array is assigned to the variable _dataList_.  
> Each element has the type _DATA_.  

    public ALGORITHM()  {
        // set the size of the array
        dataList = new DATA[20];
    }

### setUpDataList  
> populate the array with DATA objects.  
> `for (int i=0; i<20; i++) { }` sets up a fixed loop (unconditional loop) to repeat 20 times (0-19).  
>> `int i = 0;` defines an integer i (index) starting at 0.  
>> `i < 20;` sets the limit for the loop, it checks that the index has not yet reached the limit each time.  
>> `i++` increments or adds 1 to the index at the start of each new loop.  
>> all steps within the `{ }` are executed each repeat of the loop.  
> `dataList[i] = new DATA();` creates a new DATA object and stores (assigns) it in the dataList array at the position identified by the value of i (index).  
>> `dataList[i]` refers to the array at the position indexed by i, i increases by 1 on each loop so a different object is used each time.  
>> `new DATA()` calls the constructor of the DATA class and returns a new DATA object

    public void setUpDataList()  {
        // loop for each item in the array
        for (int i=0; i<20; i++) {
            //create a new DATA object and store in next array position
            dataList[i] = new DATA();
        }
    }

### findMinData   
> standard algorithm to find largest value, tracking POSITION of value  

    public void findMinData()  {
        // choose position of first value
        int minDataPosition = 0;

        // repeat for the REST of the array
        for (int i=1; i<20; i++) {

            //compare current value with best value
            if (dataList[i].getData() < dataList[minDataPosition].getData()) {
                // update the position of the best value
                minDataPosition = i;
            }
        }

        //display results: position and the best (max) value
        System.out.print("Position is:" + minDataPosition + " , Value is:");
        dataList[minDataPosition].displayData();
        System.out.println();
    }

}