## Motivation
Redux and React are a wildly popular combination, and for a good reason - suitable for all tasks at hand, keeping your hands untangled when you need to add in or change existing functionality. Manageable state, straightforward data flow, good separation of concerns, functional programming practices - all great! But not all is roses when the deadline is closing in and you're still doing some basic data piping.

In the interest of saving time different tools have emerged attempting to facilitate faster development. From simple abstractions, to code generators, to a variety of more or less complex systems handling some of your redux for you. Code generators could be useful here and there, but they leave a lot of code behind, which is easily broken by an uncareful hand and quickly looses gracefulness. Simple abstractions simply are rarely enough and complex systems - opinionated. Trial and error of different approaches and tools  have lead to a set of core concepts for managing redux that allow for quick product iterations, without losing flexibility in the long term. 

So, what are the main problems that may cause an ambitious green project to stray and into the swamps before it even takes off. The first factor is indirection. Not knowing where to each part of the code belongs. Is it in the action creator, the side effects layer, the REST API agent, middleware, etc. Then comes inconsistency - you write it once here, once - there, just to get it to work initially, then it lives there. Finally - the sheer size of the code. Luckily, with a few proper convention rules in place some of this frustration disappears. But consistency and leaner code base can only be achieved with reasonable abstractions - and they must be extendable to be of any service in the first place.

## Technical Goals
1. Keep things as simple as possible. Start with the leanest defaults and provide ways for extension and overriding.
2. Favor lean system design to allow seamless interoperability with other systems.


## Core Concepts
Models, or data models, in many cases represent a single table in a database, although not necessarily. The backend of an app often provides such models as Users, Blog Posts, Categories, Events, etc. The user can query all Blog Posts, or query just one - they can perform create, read, update and delete (CRUD) operations on those models. ReduxManagerLib provides a run-time generated mechanism for that.

Keeping track of the data related to a model is done by redux, via reducers, actions, selectors, etc. To add predictability to these components a set of conventions is utilized, whose goal is also to keep each component as lean as possible. Conventions make abstractions possible, which in turn create consistency.

* ### Data shape
ReduxManagerLib assumes that you are keeping your [data normalized](https://redux.js.org/recipes/structuringreducers/normalizingstateshape). 
Without normalization of the data
1. the [selectors](https://redux.js.org/recipes/computingderiveddata) need to be custom made. [Read more.](https://hackernoon.com/selectors-in-redux-are-a-must-d6b0637c79b7)
2. the reducers too – for each model, as we will not know the structure of the data beforehand.

* ### Rest Calls
Rest calls are usually executed from [thunks](https://github.com/reduxjs/redux-thunk), [sagas](https://github.com/redux-saga/redux-saga), [epics (redux-observable)](https://redux-observable.js.org/) or [promises inside actions](https://www.npmjs.com/package/redux-promise-middleware).
- Rest Api calls are executed inside functions, and arranged in a module, that the system can work with. There is going to be an interface and test suit to ensure that interface.
- The functions must return promises, as promises can be used inside observables and sagas – and are the simplest to work with. 
- All resolved data returned by the rest api function must be in normalized form, for the system to be able to work with it.
- Error messages occurring in rest calls must come from in rejected promises only. If the need be, an adapter is implemented.
- rest api function arguments are as follows:
	= create(data: [Object]){} 
	= read(); read([id: any]){}
	= update([id: any], data: Object)
	= delete([id: any])


## Examples