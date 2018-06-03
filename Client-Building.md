# Client Building
## GUI & CLI Build
### Dependencies
To build the GUI&CLI version of SSC you need:

    OpenSSL Development files
    SQLite 3 Development files
    Gtk+ 3.2 Development files
    NCurses Development files 
Getting these dependencies varies across distributions.

### Debian
    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 libgtk-3-dev

### Building
To build the GUI/CLI version, run

    make

This builds the binary 'SSCClient'. You have successfully built the Client.

## CLI Build
### Dependencies
To build the CLI version of SSC you need:

    OpenSSL Development files
    SQLite 3 Development files
    NCurses Development files

Getting these dependencies varies across distributions.

### Debian

    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 

### Building
To build the CLI version, run

    make cli

This builds the binary 'SSCClient_cli'. You have successfully build the Client.
