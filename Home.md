# JConn

JConn is a TCP networking framework for Java. 

## How to use

Import the JConn library into your project. Add the import statement import io.github.davidg95.jconn.*;

You need to choose a main class for handling your different requests. In the class, you need to annotate method using @JConnMethod. For example, say my client sent a message to the server with "TEST" in the request flag, I would have a method annotated as the following:

    @JConnMethod("TEST")
    public void testMethod(){
        
    }

This method will not take any parameters. To accept parameters, you annotated the method parameters using the @JConnParameter annotation-

    @JConnMethod("TEST")
    public void testMethod(@JConnParameter("MESSAGE") String message){
        
    }

This method will not return any reply to the client, to return a reply, simple change your method header to include a return value-

    @JConnMethod("TEST")
    public String testMethod(@JConnParameter("MESSAGE") String message){
        return "Received " + message;
    }

