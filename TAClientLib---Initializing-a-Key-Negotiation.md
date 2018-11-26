So the objective is to negotiate a symmetric cipher key using a Trust Agent, we already know how to initialize the class `TAClient`, connect to the server and request the online entities, now let's see how to negotiate the key.

It's very simple for both the received or the sender.

For the sender

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            // Assuming that the class has been already initialized
            // The connection has been established
            // All the events are being handled
            // We already have the name of an online entity to witch we will negotiate the key
            
            try {
                // The second parameter contains the port on witch our "messenger" is listening, 
                // this is now outside the scope of this library
                taClient.RequestKey("entity to connect to", 12345);	
            }//....
            // I recomend to use the same catches explained above
            // as the same errors can occurr
        }
    }

For the receiver it's even easier, just handle the event.

View the section [Handle all Events](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Handle-all-Events) to see how to handle the events.