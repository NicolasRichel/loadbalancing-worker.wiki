# Specification

This page contain a specification of the **loadbalancing-worker**.

It describe the following :
 - the worker interface
 - the load balancing algorithm definition interface
 - the load checking interface (load ping-pong)

The first section define the vocabulary used in this specification.


## Terminology


## Worker Interface

This section describe the worker interface. That is, the set of action messages
the worker is able to handle, what parameters should be passed as input with each
message, what kind of operation the worker should perform in response to each
message and what are the data that are returned as output for each message.

### Initialization

**> Message :** `'init'`  
**> Description :**
Initialize worker state with a configuration object.
If a the worker is active then deactivate it.  
**> Input :**
A configuration object. This object must contain at least a list of endpoints
and the path to a load balancing algorithm definition.  
**> Output :**
A boolean value indicating whether the worker has been successfully initialzed or not.

#### Activation

**> Message :** `'start'`  
**> Description :**
Start load balancing loop.
If a load balancing loop is already running then do nothing.  
**> Input :** *(none)*  
**> Output :**
A boolean value indicating whether the load balancing loop has been successfully started or not.

#### Deactivation

**> Message :** `'stop'`  
**> Description :**
Stop the load balancing loop execution.  
**> Input :** *(none)*  
**> Output :**
A boolean value indocating whether the load balancing loop has been successfully stopped or not.

#### Get Activation State

**> Message :** `'is-active?'`  
**> Description :**  
**> Input :** *(none)*  
**> Output :**

#### Get Server

**> Message :** `'get-server'`  
**> Description :**  
**> Input :** *(none)*  
**> Output :**

#### Destroy

**> Message :** `'destroy'`  
**> Description :**  
**> Input :** *(none)*  
**> Output :**
