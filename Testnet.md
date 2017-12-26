Deployed in ethereum rinkeby network

1. find contract addresses [here](https://github.com/nionis/purpose/blob/master/build/addresses-rinkeby.json)
2. find contract abi [here](https://github.com/nionis/purpose/blob/master/build/contracts)

-----------------------

## How to

### Get rinkeby ether
[tutorial](https://gist.github.com/cryptogoth/10a98e8078cfd69f7ca892ddbdcf26bc)

### Interact with contracts
1. go to https://www.myetherwallet.com/#contracts
2. on the right click the rinkeby network
3. enter contract address, and below its abi

Make sure you switch to rinkeby network and not the main network or else u spend real ether!

### Pitfalls
* [Not checksummed](https://myetherwallet.github.io/knowledge-base/addresses/not-checksummed-shows-when-i-enter-an-address.html)
> this happens when u enter address in myetherwallet and it contains small case letters
To fix this I do this: https://www.etherscan.io/address/(contract address), this then will load a page and on the left u can pick the address with capitals

* Where is abi?
> here is an [example](https://github.com/nionis/purpose/blob/master/build/contracts/Burner.json), find where is says abi:[...] and copy it, ofcourse on launch we will have nice UI and u wont need to do this manually, however this is how its done