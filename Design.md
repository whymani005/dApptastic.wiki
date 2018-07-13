# Introduction
# Requirements
## Tenents
# Use Cases
# Tools/Technologies
# Architecture
# Key Design Decisions
## Storing Users
To keep track of pledges that belong to a single authenticated(by uPort) user. 
### string[] users
Originally, I thought this would be a string because I wanted to store the MNID, but as it's a known issue that the EVM doesn't handle string[] well (i.e - can't return string[] from a contract function) - I took the next approach.
### address[] users
1. Metamask address\
Usually the address key is a MetaMask address from which the transaction happens. But since many wallet addresses can belong to the same user, this approach didn't make sense in a system where we are using uPort to authenticate.
2. uPort MNID\
This is not an address format. So we will have to represent this as a String, and operations with String[] aren't fully operational on EVM, so decided against this.
3. uPort address - [IMPLEMENTED]\
I chose the address key here to be the value returned by [MNID.decode()](https://github.com/uport-project/mnid).
I'm thinking of storing the MNID from uPort as the ‘user address’ key, and not the actual wallet address. A pledge could only be modified if and only if the userNetworkSpecificAddress of the current authenticated user matches the userNetworkSpecificAddress of the creator of that Item.
# Tests
# Resources

