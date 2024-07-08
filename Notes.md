Page to keep track of small stuff without cluttering issue threads.

# MongoDB

Using the MongoDB Atlas free service for testing.

# Get all the json files

Useful wget command for systematically downloading all the json files
```sh
wget -A json -m -p -E -k -K -np https://api.freifunk.net/data/history/
```
Beyond a certain point, some of these files are compressed. Deal with this later.

# GraphQL setup

The ordering of these things is [important](https://stackoverflow.com/questions/70574880/unable-to-install-express-graphql).

```sh
npm install express express-graphql graphql mongodb --save
```