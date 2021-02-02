**What are Cohesion and coupling?**

Cohesion and Coupling deal with the quality of an OO design. Generally, the good OO design should be loosely coupled and highly cohesive. Lot of the design principles, design patterns that have been created are based on the idea of “Loose coupling and high cohesion”.
The aim of the design should be to make the application:
* •	easier to develop
* •	easier to maintain
* •	easier to add new features
* •	less Fragile.

Coupling:
Coupling is the degree to which one class knows about another class. Let us consider two classes class A and class B. If class A knows class B through its interface only i.e it interacts with class B through its API then class A and class B are said to be loosely coupled.
If on the other hand class A apart from interacting with class B by means of its interface also interacts through the non-interface stuff of class B then they are said to be tightly coupled. Suppose the developer changes the class B‘s non-interface part i.e non API stuff then in case of loose coupling class A does not breakdown but tight coupling causes class A to break.
So it's always a good OO design principle to use loose coupling between the classes i.e all interactions between the objects in the OO system should use the APIs. An aspect of good class and API design is that classes should be well encapsulated.
Cohesion:
Cohesion is used to indicate the degree to which a class has a single, well-focused purpose. Coupling is all about how classes interact with each other, on the other hand, cohesion focuses on how the single class is designed. The higher the cohesiveness of the class, the better is the OO design.
Benefits of Higher Cohesion:
•	Highly cohesive classes are much easier to maintain and less frequently changed.
•	Such classes are more usable than others as they are designed with a well-focused purpose.
The Single Responsibility principle aims at creating highly cohesive classes.

Before going into details let me pick some examples (examples in Java): I would like to design a Reader that would help the client classes to get the information from any source specified- be it File System/Web. So the interface would be:
	
     interface Reader
    { 
      public String read();
   
     /**
      * Get the source to read from
      */
       public String getSource();
     }

I would want the user to seamlessly use the API for reading files from the file system or from the web/ web document. The next step would be to create implementations to read from the file system and from the web.

	class FileSystemReader implements Reader
       {
        private String source;
        public FileSystemReader(String source)
        {
         this.source = source;
        }
        @override
        public String getSource()
       {
          return this.source;
       }
        public String read()
       {
         //Read from the source. 
        //The source is a file in the file system.
       }
    }
    
     class HttpReader implements Reader
    {
     private String source;
     public HttpReader(String source)
     {
       this.source = source;
     }
     @override
     public String getSource()
    {
      return this.source;
    }
     public String read()
    {
     //Read from the source. 
     //The source is a document in the web.
    }
   }

One way of using these Interfaces and implementations is- The client classes deciding which Implementation to instantiate based on the format of the source. So it would be something like:
	
    class Client
    { 
     /**
     * This is the consumer of the Reader API
     * @param source Source to read from
     */
    public void performSomeOperation(String source)
    {
      Reader myReader = null;
      if(source contains "http://")
      {
        //its a web document, create a HttpReader
         myReader = new HttpReader(source);
       }
      else
      {
        myReader = new FileReader(source);
      }
       print(myReader.read());
      }
   }

All looks good, the classes interact with each other via the API, but you might feel within that something’s not good. Then there comes another requirement wherein there can be a third source to read from and you would have to change in all the places where ever such a creation was being done. If you miss out on the change someplace then you end up with a broken code, see how fragile your code has become.
Apart from that your client class knows that HttpReader is used for this and FileReader for that, so you are giving away the type related information about the instance you are using, and thereby the client code gets tightly coupled with this type of information. This approach can at times break the Open-Closed Principle because you end up editing the class each time a new implementation of the interface is added. So there should be some way we can shield this creation of instances, of different implementations of the interface, from users of these interfaces. Yes, there are ways and I know by now you must have been waiting to unleash the Factory Method pattern.
So how can the above code be modified to use a Factory

	/**
      * Factory to get the instance of Reader implementation
      */
      class ReaderFactory
      {
       public static getReader(String source)
      {
      if( source contains HTTP)
       {
       return new HttpReader(source);
      }
      else if(someother condition)
      {
       return new SomeReader(source);
     }
     else
     {
       return new FileReader(source);
     } 
     } 
    }
 
    class Client
    {
     /**
     * This is the consumer of the Reader API
     * @param source Source to read from
     */
     public void performSomeOperation(String source)
     {
       Reader myReader = ReaderFacotry.getReader(source);
       print(myReader.read());
     }
    }

See how simple the Client code has become, no type-related noise, the user would not need to know what type of instance is being used and hence keep itself less coupled with the type. The factory method takes care of seeing which implementation to return to the client code based on the pattern in the source string. This way we end up having a less coupled code in terms of the coupling due to exposing the type of information. And now when there comes a new requirement for a new reader for a new source then you know where you have to make the change and the change would be only in one place. You can see that your code is less fragile and also you have eliminated unwanted redundancy from the code.
One thing to keep in mind is that encapsulation is not only data hiding but also hiding the type related information from the user.
