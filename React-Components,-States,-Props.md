## React 
react dom - is used to launch the react app onto the web browser
react scripts - is used to run, build and test the app

## Components : 
Split differ UI components so that it can work individually 
App.js is the root component. 
Other elements which is part of the component : 
* View 
* Logic 
* Styling
* State - Internal Data Store 
* Props - Pass data

- A component is a react class 
- So when you create a new class and extends it with components it becomes a component. 
- Once you have a component you have to have a render() function 

``` js
class App extends Component {
    render(){
        return(
            <div className = "App">
            My hello World
            <FirstComponent />
        );
    }

}
```
``` js
class FirstComponent  extends Component {
    render(){
        return(
            <div className = "FirstComponent">
            This is my FirstComponent 
            </div>
        );
    }

}
```
## Notes
* Including html inside a javascript is called jsx 
* A component can be included as <ComponentName \>

Previously we did a class component. Instead of having a whole class dedicated as a component, if you want something small you can use a function component. 
* So a function component only has a function definition and a return. 
``` js
function SecondComponent(){
    return(
        <div className={SecondComponent}>
            This is SecondComponent
        </div>
    );
}
```
* How does a jsx gets converted into javascript - it is done by Babel. Babel can convert js script code into lower versions of Javascript. 
* <> </> is a React Fragment - which is similar to div but it basically you have not specified a class name. 
* To render a react component start with an upper case letter. 

---------------
# Button onclick 
When you define a method you just pass a reference to the method by just calling just with the method name without the (). 
You don't invoke the function. 
-----------------

* When you have to use states you MUST define the components as a class component and not a Function component. 
-----------------

# States 
1. Define the initial State in a constructor 
2. State => initialise the value
3. Update the state in the appropriate function

So to implement a functionality where we have a button and pressing the button we incremenent the number. 
- We need a button onClick to call a function which performs the incremenent.
- Upon the button click we want the value in the span class to change. For this to happen 
  we need to display the new counter value 

  So we create the function inside the class, and then setState 

``` js
import React, {Component} from "react";
import './Counter.css'

class Counter extends Component{
    // First you initialise the state 
    // the counter value inside the state is set to 0 at the start 
    // The bind helps use a method object. Here increment is a method inside the class
    // and in js we do not invoke the entire methods , we just call a reference of it 
    // so to call it as a reference we need to bind the increment function inside the constructor, therefore the program constructor is familar with the methods used in this component class. 

    // To remove binding use lambda expressions 
        constructor(){
                super();
                this.state = {
                        counter :0
                }
                this.increment = this.increment.bind(this)
        }
        increment(){
             //  this.state.counter++; Wrong way of doing it
                this.setState({
                        counter : this.state.counter+1
                })
        }
        render(){
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+1</button>
                <span className = 'count'>{this.state.counter}</span>
            </div>
        );
        }
}
export default Counter;
```
-------------------
* To remove the bind and then have it as a lambda expression 
  ``` js
          increment = () => {
             //  this.state.counter++; Wrong way of doing it
                this.setState({
                        counter : this.state.counter+1
                })
        }

  ```

## DOM and Virtual DOM 

When opened in a browser, the counter gets updated because of an internal javasript. 
The display is with the help of html and css, but the js node does the calculation and sends the data as to what data should be displayed.
Each of the elements is a node in the DOM. 
To modify a DOM is very hard (Document Object Model).

React uses VirtualDOM - React representation of DOM in memory. 
If you have two versions of states and then it creates a virtual dom for these two states, finds out only the difference of nodes between the two and then it update those difference nodes in the DOM. 
---------------------
* let is block scoped 
* Another way to introduce a css element - inline css in jsx is : 
  ```js 
   render(){
                const style = {fontSize : "50px", padding : "15px 30px" }
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+1</button>
                <span className = 'count'
                style = {style}
                >{this.state.counter}</span>
            </div>
        );
        }
  ```
  ## Properties or Props
  * Props are basically field names. If you have a component called ``Car``, then you can define brand as one of its props. 
  * In this case you are just using ``by`` because you want to increment using the value specified ``by``.
  
  ``` js
App.js 
 <div className = "App">
            <Counter by = "1"/>
            <Counter by = "5"/>
            <Counter by = "10"/>
</div>

Counter.js
 <button onClick = {this.increment}>+{this.props.by}</button>


  So basically you are using by property to increment. The right way of doing it is below 

The render return is purely for UI purposes. So when you say 
``` <button onClick = {this.increment}>+{this.props.by}</button>``` This means that the property by value will be displayed on the button along with a + sign. Notice the close of brackets. 
 ```js

        render(){
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+{this.props.by}</button>
                <span className = 'count'>{this.state.counter}</span>
            </div>
        );
        }

  ```

The actual increment happens in the increment function. The logic is as simple as adding this.state.counter with prop.by value instead of hardcoded 1 value like before. 
 ```js

        increment = () => {
             //  this.state.counter++; Wrong way of doing it
                this.setState({
                        counter : this.state.counter+this.props.by
                })
        }

// app.js
App.js 
 <div className = "App">
            <Counter by = {1}/>
            <Counter by = {5}/>
            <Counter by = {10}/>
</div>
```
  
  Make sure you pass in as a js object as it is an integer. A js object is always enclosed within { } . 

  * Can set default values to props. So like instead of setting <Counter by={1}> you can set default value of the prop to be 1 by :
  
```js
  import React, {Component} from "react";
import './Counter.css'
import Props from 'prop-types'
class Counter extends Component{
        increment = () => {
             //  this.state.counter++; Wrong way of doing it
                this.setState({
                        counter : this.state.counter+this.props.by
                })
        }
        constructor(){
                super();
                this.state = {
                        counter :0
                }

        }

        render(){
              //  const style = {fontSize : "50px", padding : "15px 30px" }
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+{this.props.by}</button>
                <span className = 'count'>{this.state.counter}</span>
            </div>
        );
        }

}
// To define default prop values. 
Counter.defaultProps = {
    by : 1
}
// Can also assign prop type 
Counter.PropType = {
    by : PropTypes.Number
}

export default Counter;


  ```

  Now that we have a Counter which will take care of the total Count and then we have a CounterButton which will take care of indivdiual state counting (so if 5 is pressed - increment 5). 
  Then we will have to call the increment method from the Counter class inside the increment method of the CounterButton class. This is because the counterButton class can take the previous value of the count and accordingly increment it with whatever value. 

``` js
// The parent class 
class Counter extends Component{
    // Since it extends Component - Counter which is a parent class of CounterButton is 
    // a child class of Component. 
        constructor(){
                super(); // Super constructor - scope broadens to all the component based functions
                // initialise the current state with counter value = 0
                this.state = {
                        counter :0
                }

        }
        // CounterButton is a child class of Counter class. You are passing in the increment Method of 
        // the Counter class (parent) to its child by saying  incrementMethod = {this.increment}; 
        // Here increment is a property and you are passing this.increment
        // Because currently you have three buttons for 1 5 10, the Counter class will take complete responsibility of increment ( which is this.state.counter + this.props.by). 
        render() {
                return (
                    <div className = "App">
                            <CounterButton by = {1} incrementMethod = {this.increment}/>
                            <CounterButton by = {5} incrementMethod = {this.increment}/>
                            <CounterButton by = {10} incrementMethod = {this.increment}/>
                    </div>
                );
        }

     // the complete responsibilty of adding is actually done individually. 
        increment = (by) => {
                console.log(`increment by = ${by}`);
        }
}
// logical Child class from Counter class
class CounterButton extends Component{
        constructor(){
                super(); // component super 
                this.state = {
                        counter :0
                }

        }
    // On buttonClick the increment method is called. {this.props} in the button click line is to display the by value on the button - nothing to do with increment. 
        render(){
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+{this.props.by}</button>
                <span className = 'count'>{this.state.counter}</span>
            </div>
        );
        }
    // This takes responsibilty of counting. Therefore - individually for each of the three buttons, you are able to increment it. 
    // Taking the current state counter value and adding props.by value to it. 
        increment = () => {
            // you are taking the by value passed from the parent class. which property - incrementMethod property. 
                this.props.incrementMethod(this.props.by);
                this.setState({
                        counter : this.state.counter +this.props.by
                })
        }

}

CounterButton.propType = {
        by : propType.number
}
export default Counter;
  ```

After further refactoring 

```js 
class Counter extends Component{
        constructor(){
                super();
                this.state = {
                        counter :0
                }

        }
        render() {
                return (
                    <div className = "App">
                            <CounterButton by = {1} incrementMethod = {this.increment}/>
                            <CounterButton by = {5} incrementMethod = {this.increment}/>
                            <CounterButton by = {10} incrementMethod = {this.increment}/>
                            <span className = 'count'>{this.state.counter}</span>
                    </div>
                );
        }

        increment = (by) => {
          //      console.log(`increment by = ${by}`);
                this.setState({
                        counter : this.state.counter + by
                })
        }
}

class CounterButton extends Component{
        constructor(){
                super();
                this.state = {
                        counter :0
                }

        }

        render(){
        return(
            <div className = "Counter ">
                <h1> Counter </h1>
                <button onClick = {this.increment}>+{this.props.by}</button>
                <span className = 'count'>{this.state.counter}</span>
            </div>
        );
        }
        increment = () => {
                //  this.state.counter++; Wrong way of doing it
                // calling the increment method which is defined inside the parent 
                this.props.incrementMethod(this.props.by);
        }

}

CounterButton.propType = {
        by : propType.number
}
export default Counter;

```
So basically from the child counterButton class you are calling the main counter class increment by saying 
``this.props.incrementMethod(this.props.by);  ``
* another way to write setState instead of having it as : 
 ```js 
         increment = (by) => {
          //      console.log(`increment by = ${by}`);
                this.setState({
                        counter : this.state.counter + by
                })
        }
 ```
we are doing : 
```js
        increment = (by) => {
          //      console.log(`increment by = ${by}`);
                this.setState( (prevState) =>{
                        return {counter : prevState.counter + by}
                })
        }
```

Now the above code can be simplified much further. Because you are just passing in the incrementMethod and decrementMethod props from the parent component, you don't really require seperate functions to perform that. You can just call those important lines in the button OnClick function as 
```js
         render(){
              //  const style = {fontSize : "50px", padding : "15px 30px" }
        return(
            <div className = "Counter ">
                <button onClick = {() => this.props.incrementMethod(this.props.by)}>+{this.props.by}</button>
                <button onClick = {() => this.props.decrementMethod(this.props.by)}>-{this.props.by}</button>
                    {/*<span className = 'count'>{this.state.counter}</span>*/}
            </div>
        );
        }
```
