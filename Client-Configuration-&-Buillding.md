# Client
Information on configuring and building the client
## Configuring Basics
Most of the configuration for the client can be done by editing the settings.h file (located at 'client/headers/settings.h'). The actual settings are represented as #define statements like the following:

    #define DEBUG

Some settings are toggle-able so you can toggle them by uncommenting them/commenting them out like so:

Toggle Off:

    //#define DEBUG

Toggle On:

    #define DEBUG

Now that the basics are out of the way lets look at the actual settings.

## Configuration Settings
### DEBUG

    //#define DEBUG

Uncommenting this will result in alot of debug information being printed to STDOUT, useful for developing but unneccessary for actual builds. By default it is commented out.

### _USE_DEFAULT_SERVER

    #define _USE_DEFAULT_SERVER

    #ifdef _USE_DEFAULT_SERVER
	  #include "../default/default_server.h"
    #else
	  #define HOST_NAME "127.0.0.1"
	  #define HOST_PORT "5050"
	  #define HOST_CERT "public.pem"
    #endif /* _USE_DEFAULT_SERVER */

This setting determines if it should use the default server hosted by the developers of SSC or a custom server. If commented out, you need to specify your custom server ip,port and certificate file in the HOST_NAME, HOST_PORT, and HOST_CERT definitions.

### PUB_KEY

    #define PUB_KEY "rsapublickey.pem"

This setting determines the name SSC looks to for your public key. By default if it is not found SSC will genererate a new public key to use at that file name.

### PRIV_KEY
