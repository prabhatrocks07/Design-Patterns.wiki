## Introduction

* A design pattern is a well-described solution to a common software problem.
* provides industry standard approach to solve a recurring problem.
* It leads to faster development and new members of team understand it easily.
* Java Design Patterns are divided into three categories:
   - Creational
   - Structural
   - Behavioral

## Creational Design Patterns

Creational design patterns provide solution to instantiate an object in the best
possible way for specific situations.

There are five creational design patterns:

1. Singleton Pattern
2. Factory Pattern
3. Abstract Factory Pattern
4. Builder Pattern
5. Prototype Pattern

## 1. Singleton Pattern

* Singleton pattern restricts the instantiation of a class and ensures that only one instance of the class exists in the java virtual machine. 
* It must provide a global access point to get the instance of the class.
* It is used for logging, driver objects, caching and thread pool.
* It is also used in other design patterns like Abstract Factory, Builder, Prototype, Facade etc. 
* It is used in core java classes also, for example java.lang.Runtime, java.awt.Desktop.

To implement Singleton pattern, we have different approaches but all of them have following common concepts.

* Private constructor to restrict instantiation of the class from other classes.
* Private static variable of the same class that is the only instance of the class.
* Public static method that returns the instance of the class, this is the global access point for outer world to get the instance of the singleton class.

### A. Eager Initialization

* The instance of Singleton Class is created at the time of class loading.
* This is the easiest method to create a singleton class but it has a drawback that instance is created even though client application might not be using it.

>    public class EagerInitializedSingleton {

>         private static final EagerInitializedSingleton instance = new EagerInitializedSingleton();

>         //private constructor to avoid client applications to use constructor
>         private EagerInitializedSingleton(){
		
>         }
	
>          public static EagerInitializedSingleton getInstance() {
>		return instance;
>	   }
>      }


**Note:** 
* If singleton class is not using a lot of resources, this is the approach to use. 
          
* But in most of the scenarios, Singleton classes are created for resources such as File System, Database  connections etc and we should avoid the instantiation until unless client calls the getInstance method. 
         
* Also this method doesn’t provide any options for exception handling.