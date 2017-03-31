# FLUX (the react architecture used to build our app, not 'flux' our app)

"Flux is an architecture that Facebook uses internally when working with React. It is not a framework or a library. It is simply a new kind of architecture that complements React and the concept of Unidirectional Data Flow."

[Official Facebook documentation about Flux architecture](https://github.com/facebook/flux/tree/master/examples/flux-concepts)

## Actions and Services

When the user interact with a Component (Click on the logout button for example), it trigger an **action**.

Some actions require us to interact with the server (When submitting a message in the chat for exemple, we send the message to the server). 
So the component don't trigger an action directly. Instead, it call a service which will send the message to the server, and if the response is a success, the service will trigger an action. 

- Without need to communicate with the server : *Component -> action*
- With the need to communicate with the server : *Component -> service -> action*

A **service** is really simple : it contains *Http* or *webSocket* requests to communicate with the server. 
On error, it call the error callback, and on success it trigger an action to continue the data flow.

An **action** will update **Stores**, and can do other things like redirect the user. 

## Actions, Dispatcher and Stores

To update **Stores**, an **action** will dispatch an event. Each event has a **type** and each **Stores** are listening certain types of events from the dispatcher.
When the store is updated, it emits an event to the components which are reading data in this Store : "Hey my data have been updated, take them !".
 
## Example : login / logout

Imagine there is a component which display **login** if the user isn't logged, and **logout** in the other case. 

### login

The user clicks on login. We need to communicate with the server (to get a valid JWT). So in the component, click on the login button will call a method in the AuthService to get a JWT from the server. 
The server responds with a JWT. So now, the service trigger an action in AuthActions (login for example). First, this action will save the JWT in the localStorage. Then, it needs to tell the Stores that the user is now authenticated, because the view is updated only when the stores are updated. To do this, we use a dispatcher : 
```
AppDispatcher.dispatch({
    type: 'LOGIN',
    jwt
});
```
It will dispatch the "LOGIN" action to all the Stores witch are listening "AppDispatcher". 

AuthStore is listening the "LOGIN" event : 
```
_setJWT(jwt) {
    this._jwt = jwt;
    this.emitChange();
}

_handleActions(action) {
    switch(action.type) {
        case "LOGIN":
            this._setJWT(jwtDecode(action.jwt));
            break;
        case "LOGOUT":
            this._setJWT(null);
            break;
    }
}
```

the _setJWT method update the JWT payload in the store, and emit an event. This event is catched by the components which are listening the store changes : 

```
componentDidMount() {
    // listen the store changes
    AuthStore.addChangeListener(this._onAuthStoreChange.bind(this));
}

_onAuthStoreChange() {
    this.setState({ user: AuthStore.jwt });
}
``` 

Then the component update his state.

### logout

When the user clicks on "logout", it trigger an action directly, because we don't need to tell it to the server. In the logout action, we remove the JWT from the localStorage, and dispatch the logout event. The store catched it and set the jwt to null. Then, the component update his state.

## Flux and real time

You can init a store (request the data) by calling the service directly in the component. But what if you use this store in many component ? It will make a request each time a component using this store is mounted, and each component will be re-rendered !

To avoid this, write an **_init** method which fill the Store and listen socket events.

Example with TeamStore :
```
    /**
     * init the store : get the existing teams and
     * listen to webSocket events about Team model
     */
    _init() {
        // fill the teams attribute
        TeamService.getTeams((error, result) => {   
            if (error) {
                console.log("get teams error : ", err);
            } else {
                this.teams = result;
            }
        });
        // listen model changes
        io.socket.on('team', this._handleTeamEvents);
    }
```

For example, you can call this method :
- After an action ("SAVE_JWT" for example, see TeamStore)
- From a component, on componentDidMount

In the components which read data from this store, you just have to listen changes to update the component state.
