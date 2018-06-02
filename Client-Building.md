# Client Building
## Building Basics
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

## Debian
### With GUI
    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 libgtk-3-dev
### Without GUI
    sudo apt-get install make build-essential git gcc libssl-dev libsqlite3-dev libncurses5-dev libncurses5 sqlite3 

