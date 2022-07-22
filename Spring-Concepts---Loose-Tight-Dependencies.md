## Loose and Tight Coupling 

Understanding Tight Coupling 
Say I have a class which implements BinarySearchImplements 

``` java
public class BinarySearchImpl{
    // Sort an array
    // Search the array 
    // return the result. 
}
```
For sorting an array : there are multiple sorting algorithms that can be used. Say we are using the Bubblesort Algorithm. Then we have a class say 

``` java
public class BubbleSort{
    public int[] sort(int[] numbers){
    }
}
```
When we call this function in the BinarySearchImpl, it becomes.

```java
public class BinarySearchImpl{
    //Sort an array 
    int numbers = {3,8,2,,2,4,7,9,3,5};
    BubbleSort sorting = new BubbleSort();
    int sortedArrays = sorting.sort(numbers);
}

```
You see there is a tight coupling between the BinarSearchImpl. If we have to implement a Quicksort algorithm instead, then we have to change the instance in the BinarySearchImpl. Now see this is changing the way we initialise in the static state of the program, therefore it is very tightly coupled. 

To make it loosely coupled we use interfaces. Therefore it becomes,

```java
//Interface 
public interface SortAlgorithm{
    public int[] sort(int[] numbers);
}

// BubbleSort class
public class BubbleSort implements SortAlgorithm{
    public int[] sort(int[] numbers){
    }
}

public class BinarySearchImpl{
    private SortAlgorithm sortAlgorithm;
    public BinarySearchImpl(SortAlgorithm sortAlgorithm){
        super();
        this.sortAlgorithm = sortAlgorithm;
    }
    int numbers = {3,8,2,,2,4,7,9,3,5};
  //  BubbleSort sorting = new BubbleSort(); NOT REQUIRED
    int sortedArrays = sortAlgorithm.sort(numbers);
}

```
Therefore you can dynamically supply new sorting algorithm and change it easily. 
