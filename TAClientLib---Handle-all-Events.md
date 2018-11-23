There's only a handful of events and only two of them have parameters here's how to handle those events

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            // Assuming that the class has been already initialized
            taClient.Connected += TaClient_Connected;                   // The connection to the client was stablished
            taClient.Kicked += TaClient_Kicked;                         // The server kicked the client
            taClient.Disconnected += TaClient_Disconnected;             // The connection to the server was closed by the server
            taClient.EntityListReceived += TaClient_EntityListReceived; // The list with the online entities was received
            taClient.KeyReceived += TaClient_KeyReceived;               // The key was successfully negotiated
        }

        // Remember that C# methods should have the first letter as uppercase
        // Not mandatory but recommended
        static void TaClient_Connected() {
            Console.WriteLine("Client Connected");
        }
        
        static void TaClient_Kicked() {
            Console.WriteLine("Client Kicked");
        }

        static void TaClient_Disconnected() {
            Console.WriteLine("Server disconnected");
        }

        static void TaClient_EntityListReceived(List<string, string> e) {
             // The connected entities are received as a list of tuples
             // The tuples contain the entity name and ip
            foreach ((string, string) entity in e)
                Console.WriteLine(string.Format("Entity: {0} IP: {1}", entity.Item1, entity.Item2));
        }
        
        static void TaClient_KeyReceived(byte[] key, IPAddress remoteIP, int remotePORT) {
            // Now we have the key the IP and Port on witch the entity is waiting for us to connect to
        }
    }

Every single event needed is now handled.