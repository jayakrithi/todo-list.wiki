## Spring 

There are three layers 

WebServices ; Angular ; Struts ; Spring MVC ; MVC :      Web Layer
Velocity    ; JSF     ; Freemarker; JSP/EL/JSTL; View

                                               Spring ; Business Layer
                   JDBC; Spring Data; iBatis; Hibernate   Data Layer

* Web is dependent on Business and Business is dependent on Data Layer
  
#### Dependency 
Let say, a class called Compelx Business service class, uses the sort algorithm. Therefore this class depends on the sort algorithm and the sort algorithm is a dependency of the complex business service. 
```java
public class ComplexBusinessService{
    SortAlgorithm sortAlgorithm = new BubbleSortAlgorithm();
}

public class BubbleSortAlgorithm implements SortAlgorithm{}
```
So the current code is implementing bubblesort algorithm. 

But now if we need to change the sorting algorithm from bubble sort to quicksort algorithm then ??
First lets take a look at how our code is tightly coupled. 

The complexBusiness service class is directly creating an instance of Bubble sort algorithm. Therefore complexBusiness service is tightly coupled with Bubblesort algorithm.

How to remove the tight coupling. 
Instead of instantiating the bubblesort algorithm straightaway we can rather create it in a constructor. 

```java
public class ComplexBusinessService{
    SortAlgorithm sortAlgorithm ;

    public ComplexBusinessService(SortAlgorithm sortAlgorithm){
        this.sortAlgorithm = sortAlgorithm; 
    }
}

public class BubbleSortAlgorithm implements SortAlgorithm{}
```
Now How is this helpful. 
Now since we have generalised it, the ComplexBusinessService class is ready to take in algorithm and do the job with the following lines of code 

```java
SortAlgorithm sortAlgorithm = new BubbleSortAlgorithm();
ComplexBusinessService businessService = new ComplexBusinessService(sortAlgorithm);
```
Therefore this is loosely coupled programming. 

The spring framework instantiates the objects and populates the dependencies. 
So the spring framework would typically do the above code.

Some Terms : 
* Beans
* Automwiring
* Dependencies
* Iversion of Control 
* IOC Container
* Application Context. 

# Downloading spring 
* When you download spring starter package and mention its dependencies such as web, developer tools, jpa and so on, it will defined under dependices in the pom.xml