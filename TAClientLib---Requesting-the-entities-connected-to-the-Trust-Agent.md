We must know witch entities are online in order to negotiate a key with them this is how it can be achieved.

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            // Assuming that the class has been already initialized
            // The connection has been established
            // All the events are being handled
           
            try {
                taClient.RequestConnectedEntities();	
            }//....
            // I recomend to use the same catches explained above
            // as the same errors can occurr
        }
    }

The event `EntityListReceived` will be fired when the server sends the response. 

View the section [Handle all Events](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Handle-all-Events) to see how to handle the events.