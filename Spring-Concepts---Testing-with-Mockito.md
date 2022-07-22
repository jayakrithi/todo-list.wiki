## Mockito
Needed dependencies - JUnit and Mockito Core

Lets take a quick example : 

``` java
public class BusinessImpl{
    private DataService dataService;

    int findGreatest(){
        int greatest = INTEGER.MIN_VALUE;
        int[] data = dataService.retrieveAll();
        // Logic to find the greatest in data[] 
        return greatest;
    }
}

interface DataService{
    int[] retrieveAll();
}
```
Now to write the Unit test
Create a TestClass 

```java

import org.junit.Test;

public class BusinessImplTest{

    @Test
    public void testFindTheGreatestFromALlData(){
        BusinessImpl businessImpl = new BusinessImpl(); // Null Pointer Exception
        businessImpl.findGreatest();
    }

}
```
Currently the above test Code will throw an Null Pointer Exception because DataService object is not initialised to any value.

Therefore we need to create Stub
### Stub
A Stub is a controllable replacement for an existing dependency (or collaborator) in the system. By using a stub, you can test your code without dealing with the dependency directly.

```java
import org.junit.Test;

public class BusinessImplTest{

    @Test
    public void testFindTheGreatestFromALlData(){
        BusinessImpl businessImpl = new BusinessImpl(); // Null Pointer Exception
        int result = businessImpl.findGreatest();
        // assertEquals(Excepted,Actual);
        assertEquals(6,result);
    }

}

class DataServiceStub{

    @Override
    public int[] retrieveAllData(){
        return new int[] {2,3,4,5,6};
    }
}
```
The above type of implementing a test case, we created a new Stub so that DataService object is not intiated in the class, but there is a dependency. 
So here we are using the retrieveAllData function which is override function from the class DataServiceStub, and it returns a specific array. This basically avoids direct dependency. So when businessImpl's findGreatest() function is called, it also initialises the retrieveAllData with the DataServiceStub. That is how it indirectly creates the dependency, but this is still not useful. 
Therefore we use Mockito

Mockito object is a fake object in the system. 

- A Stub object communicates with the class 
- The test is asserted against the outcomes of that class through that stub


- A Mock object communicates with the class 
- The test is asserted against the mock object. 
