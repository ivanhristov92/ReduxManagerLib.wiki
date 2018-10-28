## Motivation
Redux and React are a wildly popular combination, and for a good reason - suitable for all tasks at hand, keeping your hands untangled when you need to add in or change existing functionality. Manageable state, straightforward data flow, good separation of concerns, functional programming practices - all great! But not all is roses when the deadline is closing in and you're still doing some basic data piping.

In the interest of saving time different tools have emerged attempting to facilitate faster development. From simple abstractions, to code generators, to a variety of more or less complex systems handling some of your redux for you. Code generators could be useful here and there, but they leave a lot of code behind, which is easily broken by an uncareful hand and quickly looses gracefulness. Simple abstractions simply are rarely enough and complex systems - opinionated. Trial and error of different approaches and tools  have lead to a set of core concepts for managing redux that allow for quick product iterations, without losing flexibility in the long term. 

So, what are the main problems that may cause an ambitious green project to stray and into the swamps before it even takes off. The first factor is indirection. Not knowing where to each part of the code belongs. Is it in the action creator, the side effects layer, the REST API agent, middleware, etc. Then comes inconsistency - you write it once here, once - there, just to get it to work initially, then it lives there. Finally - the sheer size of the code. Luckily, with a few proper convention rules in place some of this frustration disappears. But consistency and leaner code base can only be achieved with reasonable abstractions - and they must be extendable to be of any service in the first place.

## Technical Goals
1. Keep things as simple as possible. Start with the leanest defaults and provide ways for extension and overriding.
2. Favor lean system design to allow seamless interoperability with other systems.


## Core Concepts
**Models**, or data models, in many cases represent a single table in a database, although not necessarily. The backend of an app often provides such models as Users, Blog Posts, Categories, Events, etc. The user can query all Blog Posts, or query just one - they can perform create, read, update and delete (CRUD) operations on those models. ReduxManagerLib provides a run-time generated mechanism for that.

Keeping track of the data related to a model is done by redux, via reducers, actions, selectors, etc. To add predictability to these components a set of **conventions** is utilized, whose goal is also to keep each component as lean as possible. Conventions make abstractions possible, which in turn create consistency. These conventions and their associated redux components are called "layers" or "modules" throught ReduxManagerLib. 

* ### Data shape
ReduxManagerLib assumes that you are keeping your [data normalized](https://redux.js.org/recipes/structuringreducers/normalizingstateshape). 
Without normalization of the data
1. the [selectors](https://redux.js.org/recipes/computingderiveddata) need to be custom made. [Read more.](https://hackernoon.com/selectors-in-redux-are-a-must-d6b0637c79b7)
2. the reducers too – for each model, as we will not know the structure of the data beforehand.

* ### Rest Calls
Rest calls are usually executed from [thunks](https://github.com/reduxjs/redux-thunk), [sagas](https://github.com/redux-saga/redux-saga), [epics (redux-observable)](https://redux-observable.js.org/) or [promises inside actions](https://www.npmjs.com/package/redux-promise-middleware) - mechanisms that allow asynchronous execution and isolate [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science)), leaving the rest of the application relatively [pure](https://en.wikipedia.org/wiki/Pure_function).
That being said, rest calls often involve data transformation as per the needs of the application, such as deserialization, renaming/omitting properties, normalization, etc. This is why, by executing all of these operations withing the Rest Api Layer, a lot of burden falls off of the rest of the application, making it leaner and simpler.

* ### Naming
Any naming convention will do, as long as it is kept consistent, and ideally, intuitive for as many developers as possible. The following are implemented in ReduxManagerLib:

1. models – any non-empty string (“ModelName”), preferably in [pascal case](https://en.wiktionary.org/wiki/Pascal_case)

2. action types – ModelName/SOME_ACTION__STATE
Start with the model name, followed by a forward slash and then the actual action. The "actual action" is in capital letters, words are separated with underscores, and states ("SUCCESS" or "FAILURE") are attached in the end, preceded by a double underscore.

3. action creators – MyModel.create()
Action creators are named as foolows: create, read, update, delete

4. selectors – all selectors begin with “get” and the size of the selection is denoted with "one", "some" or "all". They are all in [camel case](https://en.wikipedia.org/wiki/Camel_case).

* ### Actions
The structure of actions used by default in ReduxManagerLib is inspired by the [standard flux action](https://github.com/redux-utilities/flux-standard-action). It includes 'type', 'payload' and 'error' as properties. 'meta' is considered for future addition. In contrast with the 'standard flux action', the ones that have an 'error' property actually carry the error, rather than a boolean flag.

* ### Error Handling
**Custom error types** - There are types of errors. Errors occurring during module initialization, and errors occurring during operation, later. Errors occurring during module initialization are not handled, they are thrown to help the developer correct their mistakes. They are instances of ModuleInitializationError.

Errors which take place during the operation of the module are caught and emitted globally. They don't crash the app and provide meaningful messages and details for the developer to find the error efficiently (UnexpectedRuntimeError).

**400/500-ish responses** from the server are only rejected promises.

**Reducer errors** - errors inside the reducer return the last state, plus an error property, that keeps the error. In addition, by default, the error is emitted globally.

**Selector errors** - run-time errors inside selectors get caught and emitted globally. A default value is returned.

_All modules/layers are configurable in terms of error handling, a custom handler can be passed during initialization time._


## Examples

**Configuration** - here is how a simple configuration could look, if we imagine we want to make a Blog Post model:

![blog-post-code](https://raw.githubusercontent.com/ivanhristov92/ReduxManagerLib/master/images/code.png)

**We need to connect the reducer and we are ready!**

_Note that rest api calls are imported from a custom file called "blog-post-rest-api.js". We need to configure this "layer", so that our ReduxManagerLib can do actual communication with the backend._

**Rest API communicator** - Here is an example of a  **simple "rest api" communicator** for our BlogPost model:

![](https://raw.githubusercontent.com/ivanhristov92/ReduxManagerLib/master/images/code2.png)

_The only necessary transformation here is the **normalization**. All the rest is there to illustrate where you can do more of it._

In this example [normalizr](https://github.com/paularmstrong/normalizr) is the library of choice for normalizing and transforming the data before that. This is the go-to library for this kind of things, when dealing with redux.

Also, [superagent](https://github.com/visionmedia/superagent) is used for AJAX requests.

**Connecting with React** - as usual:

![](https://raw.githubusercontent.com/ivanhristov92/ReduxManagerLib/master/images/code3.png)

FOR A COMPLETE DEMO CHECKOUT THE DEMOS REPOSITORY: https://github.com/ivanhristov92/ReduxManagerLibDemos
