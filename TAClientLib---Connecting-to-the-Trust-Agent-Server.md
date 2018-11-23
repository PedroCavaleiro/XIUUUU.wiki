Connecting to the Trust Agent Server is fairly easy, but you must handle the proper exceptions and there are quite a few.

In this example is shown how to connect to the server handling all possible exceptions

    using TAClientLib
    
    class Program {
        TAClient taClient;
        static void Main(string[] args) {
            // Assuming that the class has been already initialized
            try {
                // The port must be an int
                taClient.AttemptConnect("server ip", 12345);
            } catch (ClientRejectedException cre) {
                Console.WriteLine(cre.Message); // Prints the specific reason for this exception
            } catch (ConnectionFailedException) {
                // We do not declare a variable because there's never a message in this exception
                Console.WriteLine("Connection failed");
            } catch (HMACFailedException hmacfe) {
                // This Exception not only provides a standard message saying that the HMAC is not valid
                // but also contains the original HMAC and the Computed as HEX strings
                Console.WriteLine("HMAC Validation Failed!");
                Console.WriteLine(string.Format("Original HMAC: {0}\nComputed HMAC: {1}", hmacfe.ReceivedHMAC, hmacfe.ComputedHMAC));
            } catch (Exception ex) {
                // As there are other exception that aren't specific they can must be handled
                // by the generic "Exception" type
                Console.WriteLine(ex.Message);
            }
        }
    }