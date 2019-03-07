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

### Context

Imagine you have an app up and running on the web and this app use a back-end service to manage some data.  
Now imagine that you are able to deploy multiple instances of that back-end service on different servers
or at least that you can span multiple instances that are accessible from different endpoints.  
Such a situation could be illustrated by the picture below.

[[/images/schema-1.png | Schema 1]]
