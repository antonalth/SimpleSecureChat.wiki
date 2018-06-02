# Client Building
## Dependencies
To build SSC, you first need to get all the depedencies for SSC to run on your system. If you want to build SSC with GUI & CLI you need the following:

    OpenSSL Development files
    SQLite 3 Development files
    Gtk+ 3.2 Development files
    NCurses Development files 

If you do not want GUI functionality you need

    OpenSSL Development files
    SQLite 3 Development files
    NCurses Development files

Getting these dependencies varies across distributions.

### Debian
### With GUI
    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 libgtk-3-dev
### Without GUI
    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 

## Building
### GUI & CLI
To build the GUI/CLI version, run

    make

This builds the binary 'SSCClient'. You have successfully built the Client.

### CLI
To build the CLI version, run

    make cli

This builds the binary 'SSCClient_cli'. You have successfully build the Client.