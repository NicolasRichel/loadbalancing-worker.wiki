# Specification

This page contain a specification of the **loadbalancing-worker**.

It describe the following :
 - the worker interface
 - the load balancing algorithm definition interface
 - the load checking interface (load ping-pong)

The first section define the vocabulary used in this specification.


## Terminology

**Main :**  
The main javascript thread in which the client code is executed.  
It is the the script that will create the worker and communicate with it.

**Worker :**  
The worker script which is executed in his own thread (parallel to the main one).
In a more abstract way the worker can be seen as an object that have an internal
state, and with which it is possible to interact through a set of predefined messages
that constitute the worker API.

**Worker Configuration :**  
A set of properties the worker use to do his job.  
Basically this include the list of available endpoints and the load balancing
script to use.

**Worker State :** (or *Worker Internal State*)  
A set of properties that hold information about the current state of the worker.  
This basically include a boolean indicating the activation state of the worker,
that is whether the load balancing loop is running or not.

**Action :**  
A function or method that is used by the worker to modify its state.  
Ideally the worker state should only be manipulated through action call.  
In other words worker actions are the set of tasks the worker is able to perform.

**Activation :**  
Action that consist in starting the load balancing loop.  
After this action has been successfully performed the worker is said *'active'*.

**Deactivation :**  
This is the inverse of activation, i.e. action of stopping the load balancing loop.  
After this action has been successfully performed the worker is said *'inactive'* or *'idle'*.

**Load Balancing Loop :**  
A timed loop whose each iteration constitute a complete load balancing cycle.  
This loop can be running (the worker is *active*) or not (the worker is *idle*).

**Load Balancing Cycle :**  
A complete iteration of the load balancing loop.

**Server :**  
A physical or virtual machine on the network that can host several endpoints.

**Endpoint :**  
A network endpoint that it is possible to communicate with via an URL.


## Worker Interface (Worker API)

This section describe the worker interface. That is, the set of action messages
the worker is able to handle, what parameters should be passed as input with each
message, what kind of operation the worker should perform in response to each
message and what are the data that are returned as output for each message.

### Message Format

To communicate with the worker the client must send an object containing a *'message'*
part and optionally an *'input'* part.  
The message tell the worker which action to execute.  
The input is a set of data the worker will need to perform the action.

Here is the definition of the object that should be sent to the worker :
```ts
{
  action: string,  // Message part
  args?: any       // Input part
}
```

Below is an example of how the client can communicate with the worker :
```js
worker.postMessage({
  action: 'message',
  args: {
    obj: {
      value1: 42,
      value2: 'hello world !'
    }
  }
});
```

### Initialization

**> Message :** `'init'`  
**> Description :**
Initialize worker state with a configuration object.
If a the worker is active then deactivate it.  
**> Input :**
A configuration object. This object must contain at least a list of endpoints
and the path to a load balancing algorithm definition.  
**> Output :**
A boolean value indicating whether the worker has been successfully initialized or not.

**Example**
```js
worker.postMessage({
  action: 'init',
  args: {
    // Mandatory
    servers: [
      'http://foo.com',
      'http://bar.com',
      'http://baz.org'
    ],
    // Mandatory
    loadBalancingScript: './load-balancing.js',
    // Optional
    interval: 3000
  }
});
```

### Activation

**> Message :** `'start'`  
**> Description :**
Activate the worker, i.e. start load balancing loop.
If the worker is already active then do nothing.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the worker has been successfully activated or not.
Return false if the worker was already activated.

### Deactivation

**> Message :** `'stop'`  
**> Description :**
Deactivate the worker, i.e. stop the load balancing loop.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the worker has been successfully deactivated or not.
Return false if the worker was already deactivated.

### Get Activation State

**> Message :** `'is-active?'`  
**> Description :**
Return the activation state of the worker.
The worker is active when the load balancing loop is running.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the worker is active or not.

### Get Endpoint

**> Message :** `'get-endpoint'`  
**> Description :**
Get the endpoint to which the request should be sent.  
**> Input :** *(none)*  
**> Output :**
If the worker is active return an endpoint of the list that was given on initialization.
If the worker is not active return `null`.

### Destroy

**> Message :** `'destroy'`  
**> Description :**
Terminate worker execution.
If the worker is active then stop it before terminating execution.  
**> Input :** *(none)*  
**> Output :** *(none)*


## Load Balancing Algorithm Definition

To define a load balancing algorithm you have to create a javascript file that will
contain your implementation.  
You have full control on the load balancing algorithm, i.e. you can implement
any algorithm you want.  
The only constraint is that the file you pass to the worker as *'loadBalancingScript'*
must contain a function named **loadBalancing**, and that function must have the 
following signature :
```ts
public loadBalancing(endpoints: string[]): Promise<string>;
```


## Load Checking

*( not written yet )*
