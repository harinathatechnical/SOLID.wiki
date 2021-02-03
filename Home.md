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

SOLID principles are the set of principles first given by Robert.C.Martin. The SOLID principle as the name given its a set of principles that allows building a SOLID software system (i.e. Application, Application Module), if one implement software according to this set of principles.
SOLID software system means it allows to build a system that is

	* Easy to maintain
* 	Easy to extend
* 	Easy to understand
* 	Easy to implement
* 	Easy to explain

SOLID principles are related to the design and maintenance of software systems. Most of the developer mix SOLID principles with OOD principles and Design patterns. Below image that removes the confusion of OOD principles and Design patterns

1. 	OOD Principle (Abstraction, Encapsulation, Inheritance, Polymorphism)
1. 	SOLID principle
1. 	Software Design Patterns (GOF patterns, Dependency injection & patterns)
1. 	Martin Flower’s Enterprise Application Architectures Pattern (additional but required)
1. 	Domain-Driven Design Architecture (additional but required)

S.O.L.I.D is an acronym for
1.	Single Responsibility Principle
The principle is related to Designing a software module, classes, or functions that should perform only one task. So this principle is about Creation.
2.	Open/Close Principle
The principle is applied after 1 (Single Responsibility Principle), again this principle is related to the Designing module, class, or function. But it about closing the already designed thing for modification but the opening designed thing for extension i.e. extending functionality. So this principle is about extension.
3.	Liskov Substitution Principle
Principle is related to substitution of child in place of its parent. So principle is about relationship i.e. inheritance.
4.	Interface Segregation Principle
Principle is related to designing of interfaces as one of the basic rules of designing says depends on abstraction. The principle is about design the interface in such a way, so that client of the interface not force to implement not required things. So principle is about efficient interface design.
5.	Dependency Inversion Principle
Principle is related to designing decoupling modules, classes of software system. This principle mostly applied after 4 (Interface Segregation principle) because the interface is one form of abstraction and this principle is related to Details (module/class) should depend on abstraction, and abstraction should not depend on detail. So this principle is about creating loosely coupled system.
Following describes each principle is detail

**## Single Responsibility Principle**
The Single Responsibility Principle is a SOLID principle defined by Robert C. Martin. In principle it says that an implementation (class / function) should perform only one task or implementation and it (class / function) should be changed for only one reason.

So in simple words it says that whatever the developer implements (class / function) in code during development should perform only one task and developer should only have one reason to change the implementation (class / function).


In programming, in other words, when developing code as in the following, the Order class is not 
    Public class OrderManager  
    {  
      Public List < string > ValidateOrder()  
      {  
         //Code for validation    
      }  

       Public bool SaveOrder(OrderInfo order)   
       {  
          //Code for saving order    
       }  

       Public void NotifyCustomer()  
       {  
          //Code for notification     
　     }  
     }

  The preceding order class has the following responsibility:
1. 	ValidateOrder: Validating an order placed by the customer and return an error message if any
1. 	SaveOrder: Saving an order placed by the customer and returns true/false
1. 	NotifyCustomer: Notifies the customer order is placed

Method not following the principle.

    public int SumOfAllCustomerOrder(int customerId)  
   {  
      int sum = 0;  
      var query = "Select * from order where customerid = " + customerid;;  
      //query orders    
      foreach(Order in OrderCollection)   
      {  
         If(Order.Items.Count > 5)  
         Sum += Order.Price;  
      }  
     return sum;  
   }


The preceding method has the following responsibility:
1. 	The method first all the orders
1. 	It went through all orders in the collection and does some of that

**Following Single Responsibility Principle**
To make a class or function follow the Single Responsibility Principle, divide the responsibility by creating new classes or functions as in the following.

     Public Class OrderValidator   
     {  
       Public List < string > Validate(Order order)   
       { 
          //code for validation   
       } 
     } 

    Public Class Notifier   
    {  
        Public void Notify(string emailId)   
        { 
          //code for notification    
        }  
    }
        Public Class OrderManager   
        {  
            Private readonly OrderValidator orderValidator;  
            Private readonly Notifier notifier;  
            Public OrderManager(OrderValidator oValidator, Notifier nFier) {  
                orderValidator = oValidator;  
                notifier = nFier;  
            }  

            Public bool SaveOrder(OrderInfo orderInfo)   
            {  
                //Validate order     
                orderValidator.Validate(orderInfo);　　　 
                //code for saving order //this might be call to repository to save order     
                //notify after successful saving  
                notifier.Notify(orderInfo.EmailId);  
            }  

            Public List < OrderInfo > GetOrders(int customerId) 
            { 
                //code for getting order by cusotmerid    
            }
       }

The preceding code shows the three classes that have only a single responsibility to perform.
For the method, it will be like.

    public List < OrderInfo > GetOrder(int customerId)  
    {  
      int sum = 0;  
      var query = "Select * from order where customerid = " + customerid;;  
      //query orders    
      return ordercollection;  
    } 

     public int SumOfAllCustomerOrder(int customerId)   
    {  
        var OrderCollection = GetOrder(customerId);  
        foreach(Order in OrderCollection)   
        {  
           If(Order.Items.Count > 5)  
            Sum += Order.Price;  
        }  
       return sum;  
     }

   Following the Single Responsibility doesn't mean one can create a class with only one method.
   
   **Disadvantages of not following Single Responsibility Principle**

   In programming if the developer creates a class/function that performs more than one task then that always causes problems in providing good quality. 
   The following problems are related to a class performing more than one task:

1. 	It's very difficult for the other developers (in other words developers unfamiliar with the class) to understand the class/function.
1. 	It's difficult for the other developers to maintain the class/function or change the class/function.
1. 	Writing test cases for the class/function also becomes difficult.

   **How to determine if the Single Responsibility Principle has not been followed**

	1. Try to write a one-line description of the class or method, if the description contains words like "And, Or, But or If" then that is a problem. An example of a description of a class as described above that does not follow the single responsibility principle is: “An Order class that performs order saving, notification to the customer and validates the order”.
1. 	A class constructor takes more than three arguments or a method contains too many parameters.
1. 	A class or method as an implementation that is is too long.
1. 	A class that has low cohesion. Read more about cohesion: Cohesion


    ## **Open Closed Principle**

The Open Closed Principle is one of the SOLID principles defined by Robert C. Martin. The principle says “software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification”.

So in simple words it says that an implementation (of a class or function), once created, should be closed for further modification, in other words one should not modify an implementation (of a class or function) of logic and/or functionality. One can do refactoring or resolve errors of implementation (of a class or function) but the implementation (of a class or function) is open for extension, in other words one can extend the implementation (of a class or function) of logic and/or functionality.

Example of not following the principle in Application Development

A bank offers various types of the savings accounts (Salary Saving, Regular Saving and so on) that meet the needs of many types of customers. A bank has differing sets of rules and each savings account type has a different set of rules to calculate interest.
To calculate the interest of an account, developers have developed the following class with methods to calculate interest.

    Public class SavingAccount  
    {  
       //Other method and property and code  
       Public decimal CalculateInterest(AccountType accountType)  
       {  
          If(AccountType=="Regular")  
          {  
            //Calculate interest for regular saving account based on rules and   
            // regulation of bank  
            Interest = balance * 0.4;  
            If(balance < 1000) interest -= balance * 0.2;  
            If(balance < 50000) interest += amount * 0.4;  
           }  
          else if(AccountType=="Salary")  
          {  
            //Calculate interest for saving account based on rules and regulation of   
            //bank  
            Interest = balance * 0.5;  
          }  
       }  
     }

So in the preceding code the SavingAccount class's CalculateInterest method does a calcualtion based on the account type like Salary and Regular.
So the implementation is not following the Open Closed principle because if tomorrow the bank introduces a new SavingAccount type then there is a requirement to modify this method for adding a new case for the new account type. An example is if the bank introduces a “Child Savings Account type” requiring a new condition for calculating the interest for this account type. That means that the method is always open for modification.
One more thing to note here is that the method is also not following the Single Responsibility Principle. Since here the method is doing more than one thing, like calculating interest for more than one type.

**How to Implement the Open Closed Principle**

Inheritance is only one way to implement the Open Closed Principle. Because inheritance is only an Object Oriented Design (OOD) basic pillar that allows extension of functionality of an existing class.
To implement the Open Closed Principle one can use interface, an abstract class, abstract methods and virtual methods than inherit them when you want to extend functionality.
So the preceding problem of a Savings Account can be resolved as in the following.

   Interface ISavingAccount  
   {  
     //Other method and property and code  
      decimal CalculateInterest();  
   }  

    Public Class RegularSavingAccount : ISavingAccount  
   {  
       //Other method and property and code related to Regular Saving account  
       Public decimal CalculateInterest()  
      {  
         //Calculate interest for regular saving account based on rules and   
        // regulation of bank  
        Interest = balance * 0.4;  
        If(balance < 1000) interest -= balance * 0.2;  
        If(balance < 50000) interest += amount * 0.4;  
      }  
   }  

  

    Public Class SalarySavingAccount : ISavingAccount  
    {  
       //Other method and property and code related to Salary Saving account`  
         Public decimal CalculateInterest()  
        {  
           //Calculate interest for saving account based on rules and regulation of   
          //bank  
          Interest = balance * 0.5;  
         }  
     }


   In the preceding code two new classes are created, RgularSavingAccount and SalarySavingAccount, which is inherited from IsavingAccount.
So if there is a new account added by the bank then there is no need to modify the logic of exiting classes, just extend the functionality by inheriting an interface.
Finally, the preceding example implements the Open-Closed Principle since there is no need to modify the existing implemented logic and it allows extension for adding new logic.
And the preceding example also implements the Single Responsibility Principle since each class or function is doing only one task.
Note: An interface is created here just as an example. There could be an abstract class of SavingAccount that is implemented by a new savings account type.

   **Disadvantage of not following Open Closed Principle**
	1. Since a class or function always allows the addition of new logic, whenever new logic is added it is always necessary to test for full functionality. That requires the addition of a new test case for the added functionality and might also require the modification of an existing test case that fails because of added functionality.
1. 	It also breaks the Single Responsibility Principle since a class or function might end up doing multiple tasks.
1. 	Class or function maintenance becomes difficult since a class or function can become thousands of lines of code that are difficult to understand.

 **How to Identify not following Single Responsibility Principle**
	A class or function is always open for modification, in other words always allows adding more logic to it. Like in the preceding example.

**## Liskov Substitution Principle**

Liskov Substitution Principle – is one of the SOLID principles defined by Barbara Liskov. The principle is based on the parent-child relationship in other words inheritance features of OOD (Object-Oriented Design). The principle says “When class S is a subtype of class T then an object of type T can be replaced by an object of type S without affecting functionality/correctness of the implementation or program”.

In simple words, it says “Places in implementation (Class/Function) that use a base class, in other words, consume a service of a base class, must work correctly when the base class object is replaced by a child class (derived class) object.”

Example of not following Principle in Application Development
Continuing with bank savings account that is already explained in previous articles about the Open-Closed Principle.

    Interface ISavingAccount  
    {  
       //Other method and property and code  
        bool Withdrwal(decimal amount);  
    }  

  
 
     Public Class RegularSavingAccount : ISavingAccount  
    {  
       //Other method and property and code related to Regular Saving account  
       Public bool Withdrwal ()  
      {  
        Decimal moneyAfterWithdrawal = Balance-amount;  
        if(moneyAfterWithdrawal >= 1000)  
        {  
         //update balance   
          return true;  
        }  
       else  
         return false;  
      }  
    }  

  

     Public Class SalarySavingAccount : ISavingAccount  
     {  
       //Other method and property and code related to Salary Saving account`  
       Public bool Withdrwal ()  
       {  
         Decimal moneyAfterWithdrawal = Balance-amount;  
         if(moneyAfterWithdrawal >= 0)  
         {  
            //update balance   
            return true;  
          }  
        else  
          return false;  
       }  
    }  
 
    Public Class FixDepositSavingAccount : ISavingAccount  
    {  
       //Other method and property and code related to Salary Saving account`  
       Public bool Withdrwal ()  
       {  
          Throw New Excpetion("Not supported by this account type");  
        }  
     }

In the preceding code the IsavingAccount interface is implemented by a different kind of savings account of the bank, like Regular, Salary and FixDeposit savings account.
But as per the banking rules, a FixDeposit savings account doesn't provide a withdrawal facility whereas another bank account might provide a withdrawal facility.
So the developer might write code to raise an exception when an attempt is made to withdraw from a FixDeposit savings account.
Now consider the following method in a class calling a withdrawal by casting the actual object to the parent class type.

   Public class AccountManager  
   {  
     Public bool WithdrawFromAccount(IsavingAccount account)  
    {  
      account.Withdraw(amount);  
     }  
   }

   The following code calls the method,
    
    //works ok  
     AccountManager.WidhdrawFromAccount(new RegularSavingAccount());  
    //works ok  
     AccountManager.WidhdrawFromAccount(new SalarySavingAccount());  
    //throws exception as withdrawal is not supported  
    AccountManager.WidhdrawFromAccount(new FixDepositSavingAccount());

Violation of Liskov Substitution Rule
So the preceding code breaks the Liskov Substitution rule since the inherited FixDepositSavingAccount class is modifying the functionality of the withdrawal. Because the savings account should provide functionality to withdraw an amount without throwing any error.

  ** How to stop violating the rule**
To stop violating the rule one must verify the inheritance tree, in other words child classes inherited from the parent class should not break the functionality when the child class object replaces the parent class object.
So the class must inherit from the proper parent class in such a way that when the child class replaces the parent, it doesn't break the actual functionality provided by the parent class.

**Note**
It's not always true that one must make changes in the inheritance tree but making changes at the class and method level also resolves problems. To get such kind of example click on the link: Object Menter (Square and rectangle example).


   Interface ISavingAccount  
   {}  

    Public Class SavingAccountWithWithdrawal : ISavingAccount  
    {  
      Public virtual bool Withdrwal () {}  
    }  

    Public Class SavingAccountWithoutWithdrawal : ISavingAccount  
    {  

    }  

    Public Class RegularSavingAccount : SavingAccountWithWithdrawal  
    {   

      Public bool Withdrwal ()  
     { 
      //implementation  
      }  
    }  

    Public Class SalarySavingAccount : SavingAccountWithWithdrawal  
   {   
     Public bool Withdrwal ()  
     {//implementation  
    }  
   }  

    Public Class FixDepositSavingAccount : SavingAccountWithoutWithdrawal  
    {  

    }
Now using it:

    Public class AccountManager  
    {  

       Public bool WithdrawFromAccount(SavingAccountWithWithdrawal account)  
      {  
         account.Withdraw(amount);  
      }   
    }

Now the following code to call method:

   //works ok  
    AccountManager.WidhdrawFromAccount(new RegularSavingAccount());  
   //works ok  
    AccountManager.WidhdrawFromAccount(new SalarySavingAccount());  
   //compiler gives error   
   AccountManager.WidhdrawFromAccount(new FixDepositSavingAccount());

**Disadvantage of not following the Liskov Substitution Principle**
•	Developed code throws a run time error or exception or also might not work as expected and that leads to program failure or incorrect results.
•	The preceding discussion shows an example of throwing an exeption by a child class for a not supported method.
•	Read link: Object Mentor that shows an example (square and rectangle example) of giving incorrect results when not following the principle.
So the biggest advantage of not following this rule is: it causes problems at runtime rather than causes application failure or incorrect results.

**## Interface Segregation Principle**

The Interface Segregation Principle is one of the SOLID principles defined by Robert C. Martin. It is one of the rules of software development that says to always code according to a contract, in other words an interface, not against the implementation, in other words a concrete class, because coding against an interface provides advantages like flexibility, loose coupling, testable code and so on. This principle is related to creating an interface for implementation.
The principle says “Client (class implementation interface) should not force to implement Interface that they don't use.” In simple words the principle is saying, do not design a big fat interface that forces the client to implement a method that is not required by it, instead design a small interface. So by doing this class only implement the required set of interface(s).
If there is big fat interface then break it into a set of small interfaces with the related method(s) in it. It's similar to normalizing our database like normalizing database from 1NF to 3NF where a big table is broken into tables with related columns.

**Example of ISP in Application Development**
Here is an example of a banking customer for a bank with the following types of customers:
1.	Corporate customer: For corporate people.
2.	Retail customer: For individual, daily banking.
3.	Potential customer: They are just a bank customer that does not yet hold a product of the bank and it is just a record that is different from corporate and retail.
The developer of a system defines an interface for a customer as in the following that doesn't follow the ISP rule.

It looks OK at first glance but it's a big fat interface for the customer with problem since it forces the client class to implement methods that are not required.
1.	A potential customer as described that does not hold any product is forced to implement a product property.
2.	A potential customer and a retail customer both are forced to have a Customer Structure property but in a real scenario a Corporate customer has a Customer Structure that describes a customer hierarchy.
3.	A potential customer and a retail customer both are forced to implement a BusinessType but that just belongs to a corporate customer.
4.	A corporate customer and a potential customer are forced to implement an Occupation property that is just a blog to a retail customer.
A solution to the preceding problem is to split the fat interface into meaningful parts, in other words small interfaces, so the customer type only implements the interface that is required by it.

**Disadvantages**
1.	Deliver big fat interface that forces the client to implement a method that is not required.
2.	The client ends up implementing a usefuless method, in other words a method that has no meaning to the client. This decreases the readability of the code and also confuses the developer using the client code.
3.	The client interface ends up violating SRP sometime since it might perform some action that is not related to it.

**## Dependency Inversion Principle**

The Dependency Inversion Principle is one of the SOLID principles defined by Robert C. Martin. This principle is about dependencies among the components (such as two modules, two classes) of the software.
The principle says that high-level modules should depend on abstraction, not on the details, of low level modules, in other words not the implementation of the low level module. Abstraction should not depend on details. Details should depend on abstraction. In simple words the principle says that there should not be a tight coupling among components (in other words two modules, two classes) of software and to avoid that, the components should depend on abstraction, in other words a contract (interface or abstract class).

    Public Class Customer  
    {  
       CustomerRepository CustomerRepository;  
       Public Customer  
       {  
          CustomerRepository = new CustomerRpository();  
       }  

       Public bool Save()  
       {  
         CustomerRepository.Save();  
       }   
    }  

    Public class CustomerRepository  
    {  
      Public bool Save(dattype data)  
      {  
              //Sql Connection object and Save data in Sql server   
       }  
    }

The preceding code is tightly coupled because the current repository deals with the SQL server. So if the requirement is to use an Oracle server then there is modification required for the Customer class.
So to avoid that, make the customer class depend on abstraction. The following is an image of a class diagram where the customer depends on abstraction and supports both SQL and Oracle servers.

Note: Here is an example of the class but the same goes for the modules designed in software because dependency inversion is about providing a set of abstraction policies on which the details depend and the policy that provides flexibility in the software system.
Disadvantages Application modules become tightly coupled, that means:
a.	The testability of the module becomes difficult.
b.	Parallel development of the module becomes difficult.
c.	Many changes are required when there is modification in the module and when there are changes in the module it depends on.
Note: Dependency Injection is not the same as Dependency Inversion because Dependency Inversion is about defining an abstraction policy for the software module whereas Dependency Injection is a set of patterns to supply dependency.


