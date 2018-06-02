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
### NOTE: By default SSC is configured to work well, changing these settings will change SSC. It is recommended to backup the settings.h file before changing anything.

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

    #define PRIV_KEY "rsaprivatekey.pem"

This setting determines the name SSC looks to for your private key. By default if it is not found SSC will genererate a new private key to use at that file name.

### KEYSIZE

    #define KEYSIZE 2048

This setting determines the keysize (in bits) of your public/private keypair. The higher this setting is, the more secure your public key. It needs to be either 1024 / 2048 / 4096 / 8128.

### DB_FNAME

    #define DB_FNAME "sscdb.db"

This setting changes the name SSC looks for the Sqlite Database. If SSC does not find a DB at that location, it will generate a new DB at that location.

### SSC_UPDATE_THREAD

    #define SSC_UPDATE_THREAD

This is a toggle-able setting. If defined, SSC will spawn an update thread to retrieve new messsages from the server. If commented out, the function ssc_cli_msg_upd() in headers/cli.c will do the updates at a set interval. By default it is defined.

### SSC_UDPATE_INTERVAL

    #define SSC_UPDATE_INTERVAL 1000

This setting is only applicable if SSC_UPDATE_THREAD is defined. It defines the interval between updates in ms. The larger this number, the longer it takes to update. A recommeneded value is 1000ms (1s).