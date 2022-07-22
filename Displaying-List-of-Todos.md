## Displaying List of Todos 

Firstly we hardcode a list of todos in the constructor in the form of an array. So we have todos array with 3 items in it. 
``` js 
class ListTodoComponent extends Component{
    constructor(props){
        super(props);
        this.state =
            {todos:
                    [
                        {id : 1, description : 'have roti'},
                        {id : 2, description : 'have ramen'},
                        {id : 3, description : 'have sushi'}
                  ]
            }
    }
    render(){
        return(
            <div>
                <h1>List Todos</h1>
                <table>
                    <thead>
                    <tr>
                    <th> id </th>
                        <th> description </th>
                    </tr>
                    </thead>
                    <tbody>
                    {this.state.todos.map (
                            todo =>
                                <tr>
                                    <td> {todo.id}</td>
                                   <td> {todo.description}</td>
                                </tr>
                                    )
                    }

                    </tbody>
                </table>
            </div>
        );
    }
}

```
When we need to display the items one by one, we need to use some sort of foreach or map function to go through every item in the loop. 
We can use map for this case. 
We create a basic blueprint for a table and then for every item in a table we embed a js object. 

``` js 
                    {this.state.todos.map (
                            todo =>
                                <tr>
                                    <td> {todo.id}</td>
                                   <td> {todo.description}</td>
                                </tr>
                                    )
                    }

```
So we take this.state.todos and map it such a way that every todo (it is just a variable you can name it anything like x), you execute the following render. 

## Other points to Remember 
* Always make sure you have a Header , Footer and a Body components in the web page. 
* If you want to import bootstrap css via url then create a new stylesheet and import url using 
  `` @import url(https://url.css); ``
and import this stylesheet in app.js
