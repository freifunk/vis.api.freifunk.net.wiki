Page to keep track of small stuff without cluttering issue threads.

# Libraries for interfacing with databases

## MySQL / MariaDB

Rust: https://github.com/blackbeam/rust-mysql-simple

## MongoDB


# Get all the json files

Useful wget command for systematically downloading all the json files
```sh
wget -A json -m -p -E -k -K -np https://api.freifunk.net/data/history/
```
Beyond a certain point, some of these files are compressed. Deal with this later.