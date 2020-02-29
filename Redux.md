## What is Redux

A Predictable State Container for JS Apps.

It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. On top of that, it provides a great developer experience, such as live code editing combined with a time traveling debugger.

You can use Redux together with React, or with any other view library. It is tiny (2kB, including dependencies), but has a large ecosystem of addons available.

## Three principles of Redux
**1. Single source of truth** 
The state of the entire application is stored in an object/ state tree within a single store. The single state tree makes it easier to keep track of changes over time and debug or inspect the application.

**2. State is read-only**
The only way to change the state is to trigger an action. An action is a plain JS object describing the change. Just like state is the minimal representation of data, the action is the minimal representation of the change to that data. 

**3. Changes are made with pure functions
In order to specify how the state tree is transformed by actions, you need pure functions. Pure functions are those whose return value depends solely on the values of their arguments.


## Components of Redux
- Action – It’s an object that describes what happened.
- Reducer –  It is a place to determine how the state will change.
- Store – State/ Object tree of the entire application is saved in the Store.
- View – Simply displays the data provided by the Store.

## Differences of Redux and Flux architectures

                   Flux 				
1. The Store contains state and change logic           
2. There are multiple stores		                
3. All the stores are disconnected and flat		
4. Has singleton dispatcher				
5. React components subscribe to the store		
6. State is mutable	

		   Redux
1. Store and change logic are separate
2. There is only one store
3. Single store with hierarchical reducers
4. No concept of dispatcher
5. Container components utilize connect
6. State is immutable