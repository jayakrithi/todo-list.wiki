# Todo Management Application 

## Login 

### UI 
In the UI , you just have a render so far. 
To remember : 
* Closely observe how you have done the render - you have an empty react fragment which acts as a parent div. Whenever it comes to jsx files you need a parent div tag outside. 
* As you already have a parent tag - react fragment : then you can start typing down whatever you want inside. 
* Notice that for username you have input Type as text 
* and for Password you have input type as password - to hide characters. 
* Whenever you have a chance for users to type something - you need a input tag. 

``` js
class LoginComponent extends Component{
    render(){
        return(
            <>
            UserName: <input type ="text" name = "Username" />
            Password: <input type ="password" name = "password" />
            <button>Login</button>
            </>
        );
    }
}
```

When you want to add a value for username :
``` js 
UserName: <input type ="text" name = "Username" value = 'user123@email.com' />
```
You will NOT be able to change the user123 value in the input field of username. 
 It will give you an error - `` Failed Prop type : provided a 'value' without onChange , therefore it will be only read-only. If you want the field to be mutable then have an onChange or have it as a default prop value ``

 Instead when you add a onChange function : 

 ``` js 
    render(){
        return(
            <>
            UserName: <input type ="text" name = "Username" value = {this.state.username} onChange={this.handleUsernameChange}/>
                Password: <input type ="password" name = "password" value = {this.state.password}/>
                <button>Login</button>
            </>
        );
    }

    handleUsernameChange = (event) => {
        console.log(event.target.value)
    }
 ```
 You are calling ``handleUsernameChange`` which takes in an event and returns a console log. 
 Event will give you the entire response back - all you need is just the data - so you just say event.target.value. 

 Now you get what is exactly changed with event.target.value. 
 So you will have to update the input field with it - how do you do it . 
 So you see that the value in the input field is actually the state value - you are basically taking the username value from the state and rendering it. This state username value is first initialised at the constructor . Now to change it upon OnChange function - you are calling the setState function inside teh handleUsernameChange. And then you set the state username value to the target value. 

 ``` js 
    handleUsernameChange = (event) => {
        console.log(event.target.value)
        this.setState({
            username : event.target.value
        })
    }
 ```

 * Controlled Component means the entire UI will change for change in state. 

To implement a login success or invalid login message at the top , there are two ways of doing it : 

``` js 
    constructor(props){
        super(props);
        this.state =  {
            username : 'user123@email.com',
            password : '',
            hasLoginFailed : false,
            showSuccessLogin : false
        }
    }
function ValidCredentials(props){
    if(props.hasLoginFailed){
        return (
            <div>Invalid Credentials</div>
        );
    }
    else  {
        return  (
            <div>Login Successful</div>
        );
    }
}
   render(){
        return(
            <>
            <ValidCredentials hasLoginFailed = true showSuccessLogin = false />
            userName: <input type ="text" name = "username" value = {this.state.username} onChange={this.handleChange}/>
                password: <input type ="password" name = "password" value = {this.state.password} onChange={this.handleChange}/>
                <button onClick={this.loginClicked}>Login</button>
            </>
        );
    }

```
Instead of having it as seperate function you can finish it with two lines without the use of a function 

 ``` js 
   render(){
        return(
            <>
                {this.state.hasLoginFailed && <div>Invalid Credentials</div>}
                {this.state.showSuccessLogin && <div>Login Successful</div>}
            userName: <input type ="text" name = "username" value = {this.state.username} onChange={this.handleChange}/>
                password: <input type ="password" name = "password" value = {this.state.password} onChange={this.handleChange}/>
                <button onClick={this.loginClicked}>Login</button>
            </>
        );
    }
 ```    
 When you say {} this becomes a jsx element so you can define html tags inside it. 

 ## Router 
 Navigate to React-Router