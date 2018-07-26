# Introduction
* A decentralized application running on the Ethereum blockchain, to empower real behavioral
change driven by goal setting tied to financial incentivizes.\
* A Pledge contract is a binding agreement you sign with yourself to ensure that you follow through with your intentions, and it does this by utilizing the psychological power of loss aversion and accountability to drive behavior change.
* By asking users to create a Pledge, dApptastic helps users define their goal (whatever it may be), acknowledge what it’ll take to accomplish it, and leverage the power of putting money on the line to turn that goal into a reality.
# Requirements
## Tenents
# Use Cases
1. The user (authenticated or not) can go to the home page to view all ongoing and finished pledges currently on the platform.
2. A user has an ability to create a new pledge after a successful uPort login.
# Tools/Technologies
`Database` - Local blockchain, Ethereum’s Testnet Rinkeby blockchain.\
`Hosting` - IPFS\
`Frontend` - React/Redux/ReduxRouter with Webpack/Babel, [Semantic-UI](https://semantic-ui.com/), [Avataars](https://getavataaars.com/)\
`Domain name` - tbd\
`Package Manager` - NPM, ethPM\
`Programing language` - Solidity 0.4.24\
`Frameworks` - Trufffle\
`Development server` - Node.js, ganache-cli\
`Transaction Signing` - Metamask\
`Authentication` - uPort
# Architecture
# Key Design Decisions
## Contracts
#### 1. Single contact with structs
#### 2. Factory/Child contracts - [IMPLEMENTED]
* Considering this question - 'What are the concerns that contracts are dealing with?'
* Users will have an ability to accept ether to their username; Each pledge will have a certain value tied to it; And keeping it all in one (potentially very complicated) contract seems to create a very nice large honey pot, and is much more difficult to audit.
* If the users hold their money inside their own single pledge contract, then it would be easier to protect the amount, and provide a much more clear way to audit.
* Child contracts are more expensive, but given the reasons above, I believe the implementation will be much more secure and auditable.
## Storing Users
To keep track of pledges that belong to a single authenticated(by uPort) user. 
#### 1. uPort MNID
Originally, I thought this would be a string because I wanted to store the MNID, but as it's a known issue that the EVM doesn't handle string[] well (i.e - can't return string[] from a contract function) - I took the next approach.
#### 2. Metamask address
Usually the address key is a MetaMask address from which the transaction happens. But since many wallet addresses can belong to the same user, this approach didn't make sense in a system where we are using uPort to authenticate.
#### 3. uPort address - [IMPLEMENTED]
I chose the address key here to be the value returned by [MNID.decode()](https://github.com/uport-project/mnid).
I'm thinking of storing the MNID from uPort as the ‘user address’ key, and not the actual wallet address. A pledge could only be modified if and only if the userNetworkSpecificAddress of the current authenticated user matches the userNetworkSpecificAddress of the creator of that Item.
## Storing Checkins
To keep track of what days the user checked in for a given active ongoing pledge.
#### 1. mapping(uint => bool) public checkins saved as storage variable
* Pros: 
  * Takes care of having only unique values by nature
* Con: 
  * Storage var will cost more, and no inherent benefit by having this on-chain
#### 2. uint8[] only containing the days that the user has checked in. Saved along with other attributes as part of a JSON object in an IPFS hash
* Pros: 
  * lower gas costs
* Cons: 
  * Unordered/Unsorted 
  * Possible to have duplicates, as prevention of duplicates would mean looping in the contract, which is not cost-effective.
#### 3. bool[PLEDGE__DAYS_LENGTH] saved along with other attributes as part of a JSON object in an IPFS hash
-Ex: [true, false, false, true, false, false,....]
-Pro: lower gas cost
***

# Cost Analysis
# Tests
# Resources