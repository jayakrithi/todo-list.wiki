# Session Storage 

Session storage helps retrieve origin information. Say a user authenticates in a website, after authenticating - you can retrieve the username in the sessionstorage. 

``` js 
class Authentication {
    registerUserLogin(username, password){
        console.log('Authentication successful');
        sessionStorage.setItem('AuthenticatedUsername', username);
    }
}

export default new Authentication();
```
So here you are setting a storage item for the current session by saying 
`` sessionStorage.setItem('variableName', value);``
Notice that you are exporting it as ``export default new Authentiction()`` , so you are basically exporting it as an instance

* For React Components we export them directly. 
* But for Helper services we need to export it as a new instance. 

There is also something called Local Storage. But we use Session Storage instead , because data items in Local storage must be manually deleted and session storage items has an expiration date as soon as the session time closes. - Security reasons , if you have logged in for a while and you have your details stored in local storage - then its a vulnerability. 

* We need to specify that upon logout the sessionStorage must clear itself - and to do that - we specify another function inside the Authentication file called logout which removes the key item. 
    ``` js 
        logout(){
            sessionStorage.removeItem('variableName');
        }

    ```
* Remember when you are using the browser - for the change to occur - you will need to close and reopen the session-Storage tab. 