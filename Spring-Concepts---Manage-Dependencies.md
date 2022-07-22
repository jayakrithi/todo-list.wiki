## Spring to Manage Dependencies

There are three main Spring dependcies : 
Spring Core, Context and Beans - From SpringBoot Starter. This is usually built into your automation tool - like Maven or Gradle. 

Some questions we need to be able to tell Spring
1. What are the Beans
2. What are the Dependencies of a bean 
3. Where to search for the beans

### @Component 
@Component is used to tell Spring Framework that this particular bean or node is a component, therefore manage it. (When you specify component, Spring understands it and monitors or manages it).
Now with @Component you have specified the Beans the Spring Framework has to follow, Now you need to focus on specifying what are theh Dependencies within that Bean, what does the Framework need to specifically look at ??

### @Autowired
This is used to specify the dependencies.

Now where to search for the Beans : Its all in the same package. So it needs to perform a component scan to understand if we have all the beans we have specified in the framework. And SpringBoot will automatically scan the packages. 

### Application Context 
- Enables following features : 
  - EnableAutoConfiguration : Enables Spring framework mechanisms
  - ComponentScan : enable @Component scan on the package where the application is located
  - Configuration : allow to register extra beans in the context or import additional configuration classes

Basically to run the main driver code : we run a SpringApplication.run 
This run method returns a ApplicationContext back. 

So basically so far we had :

```java
@SpringBootApplication
public class SpringInStepsApplication{

    public static void main(String[] args){

        //BinarySearchImpl binarySearchImpl = new BinarySearchImpl(new BubbleSortAlgorithm());
        
        // NOW instead of running the above, we use the Spring framework to run the Speing application and all its beans

        ApplicationContext applicationContext = SpringApplication.run(SpringInStepsApplication.class,args);
        applicationContext.getBeans(BinarySearchImpl.class);
    }
}
```
So the `` applicationContext.getBeans(BinarySearchImpl.class); `` will be able to typically generate a object of the type BinarySearchImpl. So we can add to an object to get the results. 

```java
@Component
public class BinarySearchImpl{

    @Autowired
    private SortAlgorithm sortAlgorithm;
    public BinarySearchImpl(SortAlgorithm sortAlgorithm){
        super();
        this.sortAlgorithm = sortAlgorithm;
    }
    public int binarySearch(int[] numbers, int target){
        int sortedArray = sortAlgorithm.sort(numbers);
        // Search for target
    }
}

@SpringBootApplication
public class SpringInStepsApplication{

    public static void main(String[] args){

        //BinarySearchImpl binarySearchImpl = new BinarySearchImpl(new BubbleSortAlgorithm());
        
        // NOW instead of running the above, we use the Spring framework to run the Speing application and all its beans

        ApplicationContext applicationContext = SpringApplication.run(SpringInStepsApplication.class,args);
        BinarySearchImpl binarySearchImpl = applicationContext.getBeans(BinarySearchImpl.class);
        int results = binarySearchImpl.binarySearch(new int{2,9,4,2,4,7,3,4}, 3);
    }
}
```
Have a closer look. We haven't really called BubbleSort anywhere ? This is basically because, as you have the BubbleSort under the SortAlgorithm interface and this SortAlgorithm interface object which is called inside the component is Autowired which means it is the dependencies. So whatever class (hopefully one in this case) has implemented this interface, Spring will automatically drive the code. 