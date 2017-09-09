Welcome to the operations wiki!
# External dependencies
- 52.211.157.152 is whitelisted for SK ldap service

# Managed services

## Banking gateway
- handles fiat-token conversion with external reserve bank
- github repo https://github.com/cryptofiat/bank-gateway
- java app with gradle build scripts
- currently accessible under http://wallet.euro2.ee:9001
- does not contain state (?)

## account-identity mapper
- maps eeID accounts to eth blockchain accounts
- github repo 
- stores state in MySQL data base on same instance
- stores certificate revocation list of eeID
- slack hook integration for chat-based monitoring
- java app with gradle build scripts
- apache:443 acts as proxy to java app:8009 for id requests
- currently accessible under http://id.euro2.ee
- java app:8080 is some other kind of api, returning 'Ok' on get request

## wallet server
- exposes eth api to http endpoints, forwards client transactions to ethereum node and pays gas fees
- github repo https://github.com/cryptofiat/wallet-server
- java app with gradle build scripts
- currently accessible under http://wallet.euro2.ee
- java app:8080 handles requests

## transfer info server
- decouples and stores transfer information readable only by sender and receiver
- github repo https://github.com/cryptofiat/transfer-info
- currently accessible under http://wallet.euro2.ee
- go app:8000
- uses leveldb for state under /home/ubuntu/referencestore
- go app:8000 
- unnecessary apache vhost on 80
- apache:8080
