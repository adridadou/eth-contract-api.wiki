To see an example of how to map a smart contract, you can have a look at https://github.com/adridadou/eth-contract-api/blob/develop/src/test/java/org/adridadou/TestnetConnectionTest.java

# EthereumFacadeProvider
This interface represents the provider to your access to an Ethereum network.
It has two functions:
* EthereumFacade create(final ECKey key)
* ECKey getKey(final String id, final String password)

The idea is to make it easier to get your key and create your ethereum network connection. 
For example, for Morden and Main net, the function getKey will take your keystore file name as id and the password.
But for Ether.camp testnet, you only have to give an id for the private key, no password is needed (it will be ignored)

