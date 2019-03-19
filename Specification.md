# Specification

This page contain a specification of the **loadbalancing-worker**.

It describe the following :
 - the worker interface
 - the load balancing algorithm definition interface
 - the load checking interface (load ping-pong)

The first section define the vocabulary used in this specification.


## Terminology

*( not well defined yet )*

Terms to define :  
'Main', 'Worker', 'Endpoint', 'Server', 'Activation/Deactivation', 'Load Balancing Loop',
'Action', 'Worker State'.


## Worker Interface

This section describe the worker interface. That is, the set of action messages
the worker is able to handle, what parameters should be passed as input with each
message, what kind of operation the worker should perform in response to each
message and what are the data that are returned as output for each message.

### Message Format

To communicate with the worker the client must send an object containing a 'message'
part and optionally an 'input' part.  
The message tell the worker which action to execute.  
The input is a set of data the worker will need to perform the action.

Here is an example of how the client can communicate with the worker :
```js
worker.postMessage({
  msg: 'message',
  args: {
    value1: 42,
    value2: 'hello world !'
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
  msg: 'init',
  config: {
    servers: [                                  // Mandatory
      'http://foo.com',
      'http://bar.com',
      'http://baz.org'
    ],
    loadBalancingScript: './load-balancing.js', // Mandatory
    interval: 3000                              // Optional
  }
});
```

### Activation

**> Message :** `'start'`  
**> Description :**
Start load balancing loop.
If a load balancing loop is already running then do nothing.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the load balancing loop has been successfully started or not.

### Deactivation

**> Message :** `'stop'`  
**> Description :**
Stop the load balancing loop execution.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the load balancing loop has been successfully stopped or not.

### Get Activation State

**> Message :** `'is-active?'`  
**> Description :**
Return the activation state of the worker.
The worker is active when the load balancing loop is running.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the load balancing loop is running or not.

### Get Server

**> Message :** `'get-server'`  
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
If a load balancing loop is running then stop it before terminating execution.  
**> Input :** *(none)*  
**> Output :** *(none)*


## Load Balancing Algorithm Definition

To define a load balancing algorithm you have to create javascript file that will
contain your implementation.  
You have full control on the load balancing algorithm, that is you can implement
any algorithm you want.  
The only constraint is that the file you pass to the worker as *'loadBalancingScript'*
must contain a function named **loadBalancing**, and that function must have the 
following signature :
```ts
public loadBalancing(servers: string[]): Promise<string>;
```
