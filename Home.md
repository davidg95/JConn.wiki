# JConn

JConn is a TCP networking framework for Java. 

## How to use

For both client and server, import the JConn library into your project. Add the import statement import io.github.davidg95.jconn.*;

### Server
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

The next thing you need to do is in the same class, preferably in the constructor, do the following-

    public Server(){
        JConnServer.start(PORT, this, false);
    }

Where "PORT" is the port number to listen on, "this" is a reference to the class that has the annotations, and "false" is indicating that you do not want log output from JConn. Changing false to true will output debug info from JConn.

The next thing to do is to create a class that implements JConnListener or use the current class. You will then need to override 3 method onReceive(JConnData data), onConnectionDrop(JConnEvent event) and onConnectionReestablish(JConnEvent event)-

    public class Server implements JConnListener{
    
        public void onReceive(JConnData data){
            
        }
    
        public void onConnectionDrop(JConnEvent event){
        
        }
    
        public void onConnectionReestablish(JConnEvent event){
        
        }
    }
### Client
