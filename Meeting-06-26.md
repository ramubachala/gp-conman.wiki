[ES6 high level bullet points](https://ponyfoo.com/articles/es6)

[Do not set state directly](https://reactjs.org/docs/state-and-lifecycle.html)

# flux high level

Dispatcher – dispatches to every listener. 

Store (Model) – Doesn’t have setters. 
              Only action digestion. (__onDispatch). Registers with dispatcher.
	Lets other listeners (views) know that something has changed.

Views – Add listeners into Store to know when something changes.
	Let dispatcher know (dispatch) when user does something.
               Webpage. React. 
