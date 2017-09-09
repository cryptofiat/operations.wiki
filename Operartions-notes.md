# External dependencies
- 52.211.157.152 is whitelisted for SK ldap service access
- newrelic account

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
- java app with gradle build scripts
- apache:443 acts as proxy to java app:8009 for id requests
- currently accessible under http://id.euro2.ee
- java app:8080 is apparently service the same thing, but should go away in the future

#### additional configuration
- slack hook integration for chat-based monitoring
- CRL setup scripts
- cronjob running CRL update

## wallet server
- exposes eth api to http endpoints, forwards client transactions to ethereum node and pays gas fees
- github repo https://github.com/cryptofiat/wallet-server
- java app with gradle build scripts
- currently accessible under http://wallet.euro2.ee
- java app:8080 handles requests for wallet server

## wallet client
- javascript app
- github repo https://github.com/cryptofiat/wallet-client
- build environment based on node
- currently accessible under http://wallet.euro2.ee
- apache:80 handles requests
- legacy python server can go away

#### additional configuration
- circle-ci integration

#### todo
- needs ssl 

## transfer info server
- decouples and stores transfer information readable only by sender and receiver
- github repo https://github.com/cryptofiat/transfer-info
- currently accessible under http://wallet.euro2.ee
- referencestore go app:8000 handles requests for transfer info server
- stores state in integrated leveldb under /home/ubuntu/referencestore 
- apache:8080 handles (?)
