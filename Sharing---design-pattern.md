### Brief
![image](https://user-images.githubusercontent.com/10722490/138222935-e7f86bc3-6ca0-46b5-b874-827d3e617c6e.png)


### Singleton

**What**

The Singleton Pattern limits the number of instances of a particular object to just one. This single instance is called the singleton.
Ensure that a class has only one instance and provide a global access point to access it

**Diagram**

![image](https://user-images.githubusercontent.com/10722490/137830316-7b092b4b-d49e-48fb-a1c7-abae69883da0.png)

**Example**

We can define a DB class, in charge of to connect with the database, and export only one db instance. This is very classic example

### State

**What**
The state mode allows an object to change its behavior when its internal state changes, and the object appears to modify its class

**Diagram**

![image](https://user-images.githubusercontent.com/10722490/138020747-ef8a867c-a618-4c4e-aef6-5a74ae08657e.png)

**Example**

Assume I have an order state,  the state involves draft, pending, approved, rejected ,canceled .etc. 

what's the next state of draft is ? It must be pending.

what's the  next state of pending is  ? It could be canceled | approved | rejected 

So the state pattern design can help me to implement a series state changes flow.


### Command
**What**

The Command pattern encapsulates actions as objects. Command objects allow for loosely coupled systems by separating the objects that issue a request from the objects that actually process the request. These requests are called events and the code that processes the requests are called event handlers.

**Diagram**

![image](https://user-images.githubusercontent.com/10722490/138059910-315e0964-f2f0-4d8b-ab68-1978941f38c4.png)

**Example**

The classic case of command pattern is redux action process. we can define an action in redux, and provide an action creator function to generate a action object, the dispatch with the action object.


### Observer
**What**

The Observer pattern offers a subscription model in which objects subscribe to an event and get notified when the event occurs. This pattern is the cornerstone of event driven programming, including JavaScript. The Observer pattern facilitates good object-oriented design and promotes loose coupling.

**Diagram**

![image](https://user-images.githubusercontent.com/10722490/137861220-41c836bc-6fc3-4ddd-a7c5-c97ae1144760.png)

**Example**

The classic case of observer pattern is redux state process. when reducer function changes the state.  The render function in relevant UI will be triggered and render with new state

### Façade

**What**

It is a simple pattern. We can put complex functionality behind a Facade. Just need to expose a necessary API or function to use.

**Diagram**

![3](https://user-images.githubusercontent.com/10722490/137674243-c4280f7d-8fc0-425c-8fed-24e818b6316d.png)


![WeChat Screenshot_20211018133021](https://user-images.githubusercontent.com/10722490/137674186-f3671eae-01bf-4e76-99de-31cc17293297.png)
