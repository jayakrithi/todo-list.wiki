# Routing 

* Need to download React-router using 
  ``` 
  npm add react-router-dom 
  ```
  * Import the following 
    * Browser Router 
    * Route

React-router 6 version has element as an option which should contain js script of calling the component 
``` js 
import {BrowserRouter as Router, Routes, Route } from "react-router-dom";
class TodoApp extends Component {
    render(){
        return(
        <div className='TodoApp'>
            <Router>
                <Routes>
                <Route path = "/" element = {<LoginComponent />}></Route>
                <Route path = "/login" element = {<LoginComponent />}></Route>
                <Route path = "/welcome" element = {<WelcomeComponent />}></Route>
                </Routes>
            </Router>
            {/*<LoginComponent />*/}
            {/*<WelcomeComponent />*/}
        </div>
    );
    }
}
```

## To navigate from Login page to Welcome page upon login button press
In previous react router dom version 5 you could use props.history.push 
But since this is react dom version 6 we will have to use navigate option. 
useNavigate is a function in reactrouter dom which navigates to the path specfied. 

So you could have : 
``` js 
// WithNavigation.jsx
import { useNavigate } from "react-router-dom";

function withNavigation(Component) {
    return props => <Component {...props} navigate={useNavigate()} />;
}

export default withNavigation

//Todo.js
import withNavigation from "./WithNavigation";

class TodoApp extends Component {
    render(){
        const LoginComponentWithNavigation = withNavigation(LoginComponent);
        const WelcomeComponentWithNavigation = withNavigation(WelcomeComponent);
        return(
        <div className='TodoApp'>
            <Router>
                <Routes>
                    <Route path="/login" element={<LoginComponentWithNavigation />} />
                    <Route path="/login" element={<LoginComponentWithNavigation />} />
                <Route path = "/welcome" element = {<WelcomeComponentWithNavigation />}></Route>
                </Routes>
            </Router>
        </div>
    );
    }
}


// Login.jsx

    loginClicked = () => {
        if(this.state.username === 'user123@email.com' && this.state.password === 'dummy'){
            this.props.navigate(`/welcome`)
        } else {
            this.setState({hasLoginFailed: true})
            this.setState({showSuccessLogin: false})
            console.log('Invalid');
        }
    }
```
Notice that 
* useNavigate is a function defined in react router dom - but it can only be used like a reference and not invoked straightaway as a function. So you cannot say ``useNavigate('\welcome')``. 
* So instead what you can usually do is have a let variable defined ot useNavigate and then use the variable. 

``` js 
let navigate = useNavigate()
this.props.navigate('\login',{replace: true })
```
* If using replace: true, the navigation will replace the current entry in the history stack instead of adding a new one.

In our example what we instead did was we created a new functional component called WithNavigation.jsx, where you are returning props such a way that it wraps a Component with all its props {by using spread annotation - ...} and then defining a variable called navigate and referencing it to useNavigate. 

So basically when you call this function withNavigation, it basically wraps the Component with a navigation feature you just implemented. 
So by saying 

``` js 
const LoginComponentWithNavigation = withNavigation(LoginComponent);
```
You are taking the Login Component - wrapping all its props by saying {...props}, and then saying navigate = UseNavigate() to create a reference. 
``` js 
function withNavigation(Component) {
    return props => <Component {...props} navigate={useNavigate()} />;
}
```
So instead of calling LoginComponent, you call this const which LoginComponent but wrapped up with Navigation feature. 

Then you can use the navigate function 
``` js 
            this.props.navigate(`/welcome`)
```

Notice that you are using this.props - because you have wrapped the component with navigate property, you can use this.props now. That was the aim. 

### Error Handling 
When you type a wrong URL should show Error page 
For that the previous react router dom version 5 used to use <Switch> which used to render only one router at a time. Basically use it like 

``` js 
              <Switch>
                    <Route path="/login" element={<LoginComponentWithNavigation />} />
                    <Route path="/login" element={<LoginComponentWithNavigation />} />
                <Route path = "/welcome" element = {<WelcomeComponentWithNavigation />}></Route>
                <Route path = "*" element = {<ErrorComponent />}> </Route>
            </Switch>

```
But for version 6 you don't need to use switch. You can just say : 

``` js 
    <Route path = "*" element = {<ErrorComponent />}> </Route>
```

### Adding params on the wekcome page 
Welcome Component is different to Login and TodoApp. 
So to add username in welcome page as `` Welcome Username ``

We first add the username as a params in the url by saying 
``` js 
 <Route path = "/welcome/:name" element = {<WelcomeComponentWithParams />} ></Route>
```
Then we again wrap the WelcomeComponent with Params function. This new function is defined in WithParams.jsx file. Very similar to navigate you are just adding a new variable which is why you are creating this functional component. You are basically wrapping the class component with some functionality to use Params. 

``` js 
import { useParams } from "react-router-dom";

function withParams(Component) {
    return props => <Component {...props} params={useParams()} />;
}

export default withParams
```

Make sure to change the navigate to include the username in the url 
``` js 
this.props.navigate(`\welcome\${this.state.username}`)
```
And also change the welcome page heading to include the username. 
``` js 
<div>
  Welcome {this.props.params.name}
</div>
```
Notice again you can now define params as a this.props. 
You get name from what you define in the url. So since we said `welcome\:name`

## Other Notes to Remember : 
* When you want to have a hyperlink to route it to a different URL you can either do it by refreshing the entire page or by not refreshing the entire page but directly routing and calling the new UI according to the new url. 
* When you need to refresh the entire page you need to use : 
    `` <a href = "/todos"> Link in here </a> ``
    This is standard normal hyperlink which will refresh the entire page. This is unecessary and also will overload the web server if it is only a single page web application and you have alot to render. 

* Therefore use Link from React router. 
  `` <Link to = "/todos"> here </Link> ``  