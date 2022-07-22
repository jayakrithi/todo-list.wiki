# Controllers 

## RestController 
To tell the spring framework that the current controller which is defined as a java class is a Restcontroller you say it using ``@Rest Controller`` bean.
Therefore this class is capable of handling http methods and status codes. 

## RequestMapping 
Request mapping is used to tell the spring framework that the current function of method does a request mapping (such as a GET or a POST). 
Example : 
``` js 
@RequestMapping(method=Request.method.GET, path="/hello-world")
public String helloworld(){

}
```
The request mapping can be further simplified: for instance we can use GetMapping for GET methods. 

``` js 
@GetMapping(path="/hello-world")
public String helloworld(){
}
```
Then to check whether its running - you can just run the Spring application. Notice that you don't need to call this class instance anywhere as you have already defined this class as a bean therefore it will know this class is a RestController bean.

We can also return an entire Bean in a Get Method. 
To do that you just have to have a bean with getters and setters in it. If you don't have get and set methods then it might end up with a 500 internal server error. 

``` js 
// Inside RestController 
@GetMapping(path="/hello-world-bean")
public HelloWorldBean(){
    return new HelloWorldBean("This is Helloworld");
}

// HelloWorldBean.java
class HelloWorldBean{
    private String message;
    constructor(String message){
        this.message = message;
    }
    public void setMessage(String message){
        this.message = message;
    }
    public String getMessage(){
        return Message
    }
@Override 
public String toString(){
    return String.format("HelloWorldBean [message =%s]", message);
}
}
```
You will be displayed a json with the message you passed in from the controller side.  
``` json 
{"message":"Hello World"}
```

### Get Method using params 
So far we have tried using : 
   GET :  /users/  - which gets all the users 
   * to get one specific user 
    GET : /users/{id}

You don't really need a new method in the class. All you need to make sure is that your class takes in an argument as part of the constructor : 

``` js 
    @GetMapping(path = "/hello-world-bean/path-variable/{name}")
    public HelloWorldBean helloWorldBeanPath(@PathVariable String name){
        return new HelloWorldBean(String.format("It works! %s",name));
    }
```
SO here you are defining the ``{name}`` which takes in the params of whatever you pass in, and then runs the HelloWorldBean instance with the name. 
Also notice that this function defined the controller takes in an argument which has an annotation of ``@PathVariable``. 


