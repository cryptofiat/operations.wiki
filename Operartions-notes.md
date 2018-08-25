# External dependencies
- 52.211.157.152 (currently bound to id.euro2.ee) is whitelisted for SK ldap service access
- newrelic account

# Managed services

## account-identity mapper
- maps eeID accounts to eth blockchain accounts
- github repo 
- stores state in MySQL data base on same instance, contains encrypted account keys
- stores certificate revocation list of eeID
- java app with gradle build scripts
- apache:443 acts as proxy to java app:8009 for id requests
- currently accessible under http://id.euro2.ee
- java app:8080 is apparently service the same thing, but should go away in the future

#### additional configuration
- slack hook integration for chat-based monitoring
- CRL setup scripts
- cronjob running CRL update

## wallet server
- currently accessible under http://wallet.euro2.ee
- exposes eth api to http endpoints, forwards client transactions to ethereum node and pays gas fees
- github repo https://github.com/cryptofiat/wallet-server
- java app with gradle build scripts
- java app:8080 handles requests for wallet server
- does not contain state (?)

## wallet client
- currently accessible under http://wallet.euro2.ee
- javascript app, statically served
- github repo https://github.com/cryptofiat/wallet-client
- build environment based on node
- apache:80 handles requests
- legacy python server can go away
- does not persist state 

## sprayer bot server
- currently accessible under http://wallet.euro2.ee
- distributes initial tokens to newly registered accounts upon request
- github repo https://github.com/cryptofiat/sprayer-bot
- does not persist state
- java app:8090 handles request

## transfer info server
- currently accessible under http://wallet.euro2.ee
- decouples and stores transfer information readable only by sender and receiver
- github repo https://github.com/cryptofiat/transfer-info
- referencestore go app:8000 handles requests for transfer info server
- stores state in integrated leveldb under /home/ubuntu/referencestore 

## banking gateway
- currently accessible under http://wallet.euro2.ee, should go to https://teller.euro2.ee
- handles fiat-token conversion with external reserve bank
- github repo https://github.com/cryptofiat/bank-gateway
- app:9001 handles requests for bank interaction
- java app with gradle build scripts
- stores state currently on file system, still in development
