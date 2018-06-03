# Server Keypair Generation
### Dependencies
You need the openssl binary. This can be installed by running

    sudo apt-get install openssl
    sudo dnf install openssl

### Generating the Keypair
To generate the keypair run

    openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem

### Modifing the settings
After generating the key you need to modify the server settings file 'server/headers/settings.h' to match your keypair. This means modifying SSCS_CERTFILE, SSCS_KEYFILE & SSCS_KEYFILE_PW as described [[here]](https://github.com/kping0/SimpleSecureChat/wiki/Server-Configuration#sscs_certfile).

### Distribution to clients
Your clients (people using your server) need to have the public keyfile (in this case cert.pem) and need to be have configured correctly[[here]](https://github.com/kping0/SimpleSecureChat/wiki/Client-Configuration#_use_default_server) .