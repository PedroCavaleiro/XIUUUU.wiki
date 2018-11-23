The initialization of the class is really simple as you need the entity name and key, the key must be an hexadecimal string and the key must be an 256bit key.

To initialize the class follow this example

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            //Assuming that the args[0] contains the entity name and args[1] contains the 256 hexadecimal key
            taClient = new TAClient(args[0], args[1]);
        }
    }
And we have the TAClient initialized.

### Safely initialize the the TAClient

TAClient as a validation on initialization and it will produce exceptions on initialization. Those exceptions are `InvalidKeyException` witch contains a message inside with the error, those messages can be:

* Non hexadecimal key
* Key is not 256bit long

So this is an example on how to safely initialize the TAClient

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            //Assuming that the args[0] contains the entity name and args[1] contains the 256 hexadecimal key
            try {
                taClient = new TAClient(args[0], args[1]);
            } catch (InvalidKeyException ex) {
                Console.WriteLine(ex.Message);
            }
        }
    }
