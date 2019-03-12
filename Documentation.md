# Documentation

## Introduction

This page contain the general documentation of the project.  
It is intended to provide an overview of its purpose as well as some technical information.


## Purpose of this project

The **loadbalancing-worker** aim at providing a basic block that you can easily set up in your 
application to implement some load balancing logic.
It is a small project that do not pretend to be a replacement for some far more mature framework
(and/or package, library...) that incorporate load balancing features.
Nor it pretend to be as efficient as such frameworks.

The goal is to allow developers to make their apps "load balancing ready" by just adding a couple
of javascript files in their client source code and (optionally) a bit of code on the server side.


## Working principle

### 1) Context

Imagine you have an app up and running on the web and this app use a back-end service to manage some data.  
Now imagine that you are able to deploy multiple instances of that back-end service on different servers
or at least that you can span multiple instances that are accessible from different endpoints.  
Such a situation could be illustrated by the picture below.

[[/images/schema-1.png | Schema 1]]

This is the typical use case of the *loadbalancing-worker*.

### 2) Use Case

The first idea behind this project is to put a
[web worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
in your client-side application that will perform some scheduled checks in the
background in order to balance load on your different endpoints.  
Thus any time the main app need to send a request to the back-end it just has
to ask the lodbalancing-worker in order to know which endpoint the request should
be sent to.  
This mechanism is depicted on the next schema.

[[/images/schema-2.png | Schema 2]]

 - **(1)** The client ask the worker to which endpoint its request should be sent.
 - **(2)** The worker respond to the client by giving it the address of an endpoint.
 - **(3)** The client send its request to the given endpoint.

**Note :** on the previous schema the client app is called *"Main"*, this is to refer
to the fact that the app is running in the **main** thread as opposed to the **worker**,
which is running in its own thread.

### 3) The Worker

#### Initialization

To be able to balance load between endpoints, the worker need to know the list of
available endpoints. This is the minimal information required for the worker to do
his job. Therefore when the client start the worker it must perform some initialization
step during which it must communicate at least a list of endpoints to the worker.

Optionally the client could also pass the worker some extra configuration to set
its internal state (see the *Worker in depth* section below for more detail).

#### Load Balancing Loop

Once the worker is started and initialized it is ready to start a **load balancing loop**.

On each iteration of the load balancing loop the worker will perform some load balancing
calculations. Based on the result of these calculations the worker will tell the client
to point to one endpoint or the other.  
The load balancing logic is meant to be fully customizable, so it's up to the develpers
to provide an implementation fo it.

Howeover it could be interesting to describe how an iteration of the load balancing loop
would typically takes place.

Basically the worker need to get information about the current load of each endpoint. To
do so it can send a particular request to each endpoint in order to get the needed load
information back (see figure below).

[[/images/schema-3.png | Schema 3]]

The can then proceed with some computations based on loads information.

#### Load ping-pong

In an attempt to formalize the communication between the worker and the endpoints we can
define a kind of protocol that would be used by endpoints to share their load information
with the worker. Let's call it "load ping-pong".  
The principle is very simple :
 - **(1)** The worker ask for load information by sending a **load-ping** request to the endpoint
 - **(2)** The endpoint respond with a **load-pong** response that contain load information

[[/images/schema-4.png | Schema 4]]

#### Lifecycle overview

[[/images/schema-5.png | Schema 5]]

 - **(0)** Worker creation
 - **(1)** Worker initialization
 - **(2)** Start load balancing loop
 - **(3)** Load checking (Scheduled background task)
 - **(4)** Ask for an endpoint
 - **(5)** Send request to endpoint
 - **(6)** Destroy the worker
