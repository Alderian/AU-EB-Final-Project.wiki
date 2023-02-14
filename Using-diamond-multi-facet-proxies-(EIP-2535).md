# Using diamond multi-facet proxies

_to build an organic upgradeable project_

## The problem

I presented this project called **VC Unicorn Grow Club**. But the project turns too big! It has different modules and complex logic.
Of course, it can be broken down into smaller pieces, but,

- How to organize and connect them?
- How to maintain and upgrade?
- How to avoid high gas costs?

## The Solution

We dive into a way to organize the problem into separate parts and yet let them work together as a single contract.

_I assume you already know how proxy upgradeable contracts work and how they manage storage slots._

### EIP-2535: Diamonds, Multi-Facet Proxy

The implementation allows a single proxy to manage multiple smart contracts at the same time. All functions are run by the same proxy, so they share the same state.

When the diamond contract receives a function call, it performs a look-up on what contract function it maps to and then performs a delegate call on that function. This allows separating and grouping functionality in different contracts that can be replaced at any time with much ease.

Because they share storage, they can interact with each other without adding gas costs.

Also, already implemented Libraries and contracts can be used as add-ons. It's highly encouraged and lowers gas costs too.

### Storage system

The one thing that is key to understanding is that facets read and write to a diamond proxy contract’s storage, not to their contract storage.

Storage is shared between all facets, so you need to assure there is no collision, It uses a variation of the way proxies work with storage, each facet "claims" a slot by using its key.

This makes it easy to reuse existing libraries and faceted contracts and it's also cost-efficient.

### Drawbacks

This implementation is relatively new, so It's not battle-tested. Still, there are some products out there that have very good audits.

Websites like **Etherscan** or even **Dune Analytics** don't support diamond contracts natively yet. There is **Louper** that provides an interface for accessing and viewing all diamond functions. there are extensions you can add to your contracts to make them accessible on **Etherscan**, also, plugins to use with hardhat and other useful tools to manage facet upgrades, etc

There is no easy way of viewing events and inner transactions, but some tools are in the way.

## Examples

Let's dive into some examples to better understand how diamonds work.

### Using remix

We start by showing how storage and function selector works with a very simple example using remix

First, open [Remix](https://remix.ethereum.org/) and create a new blank workspace and create a new solidity file `VCDiamon.sol` with the following code:

```solidity
// VCDiamond.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.8;

// (1) import SolidStateDiamond reference Diamond proxy implementation from Solidstate library
import "@solidstate/contracts/proxy/diamond/SolidStateDiamond.sol";

// (2) Inherit all the Diamond proxy functions
contract VCDiamond is SolidStateDiamond {}
```

Here in `(1)` we are using [Solidstate library](https://github.com/solidstate-network/solidstate-solidity) that remix imports directly. We are then making our contract extend SolidStateDiamond in `(2)` as a Diamond proxy implementation.

Then, go to the **compiler** tab and ensure you are using version `0.8.8` of the solidity compiler, and compile the code. there might show some warnings, but no errors.

Once compiled, go to the **deploy** tab and select `injected provider - Metamask` on **Environment**. Metamask should pop up, you need to select your testing wallet (ensure you have **Goerli network** selected)

Now, ensure **VCDiamond - VCDiamond.sol** is selected in **Contract** and hit the **Deploy** button. Metamask should pop up and you will pay some gas to deploy your diamond proxy contract. After that, copy the contract address.

Now, you need to verify the contract to work on it later.

> If you don't have it active, you first need to add the **Etherscan contract verification** plugin and activate it, to do that, go to the plugin panel, search for the plugin, and activate it. Once you activate the plugin, select the **Etherscan - contract verification** tab and you will have to add your etherscan key. This can be easily done on [Etherscan site](https://etherscan.io/) by registering a user and getting an API Key. You will need to enter the key to activate the plugin. Once the key is saved, click the home button to continue.

In the **Etherscan - contract verification** tab, select `VCDiamond` contract, leave **contract arguments** clear, and paste your **contract address**. Then click on **Verify contract**.

If you want, you can check our already deployed test contract at [0x05aA6Fe2DACbF4d8D4fa9EA4935aa73aD6e313F2](https://goerli.etherscan.io/address/0x05aA6Fe2DACbF4d8D4fa9EA4935aa73aD6e313F2)

Now, we go to [Louper](https://louper.dev/), a tool specifically built to manage diamond proxies deployment, to add, remove or upgrade facets.

We paste the contract address in the **Search** field and select the **Goerli network** and search. And because it is verified, we will see that it's an `upgradeable` contract and all the available methods that are included in the `SolidStateDiamond` class that we implemented.

Now we are ready to add a new facet. We go back to remix and add a new file called `MessageFacet.sol` with the following code. This will be a simple function to learn.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.8;

contract MessageFacet {
    // (1) Declare a constant to determine the slot to be used by this facet
    bytes32 internal constant NAMESPACE = keccak256("massage-facet.storage");

    // (2) Layout our storage with the variables we are going to use with this facet
    // In this case, we only want to store a message
    struct Storage {
        string message;
    }

    // (3) Retrieval function to get the storage from the defined slot
    function getStorage() internal pure returns (Storage storage s) {
        bytes32 ns = NAMESPACE;
        // (3.1) Set the slot position to reference the storage we want to manage with this facet
        assembly {
            s.slot := ns
        }
    }

    // (4) Setter function to store the message in our storage
    function setMessage(string calldata _message) external {
        // (4.1) Get storage
        Storage storage s = getStorage();
        // (4.2) Set the message value
        s.message = _message;
    }

    // (5) Getter function to read our message from storage
    function getMessage() external view returns (string memory) {
        return getStorage().message;
    }
}
```

Here we have two methods, `setMessage` and `getMessage` that writes and read from the storage. the storage is resolved in the `getStorage` function that resolves the slot where the facet stores data in the proxy contract. This way, the proxy doesn't need to know the particular slot, just calls the setter and getter functions to access stored data.

Remember you are using the proxy contract storage, so you need to store data in a way that it doesn't collide with other facets. We cannot have declared variables in facet, we need to store and read data using this specific way.

Now, ensure the contract is compiled in the **compile** tab and then go to de **deploy** tab, ensure MessageFacet is selected and deploy it and copy the address. You will need to verify the contract in the **Etherscan - contract verification** tab. ensure `MessageFacet` is selected and paste the contract address

We deployed the contract at [0x9bDE456bc0A445E1addFe2877df4497e02cA6fE0](https://goerli.etherscan.io/address/0x9bDE456bc0A445E1addFe2877df4497e02cA6fE0)

Now, we go to [Louper](https://louper.dev/) and on the diamond page we've been to before, select the **Upgrade facet** button. this allows us to add, remove or update facets to our diamond. Connect your wallet. remember to use the same wallet and Goerli network. When connected, paste the facet contract address and **Fetch facet info** to ensure it's the desired contract. This will show the getter and setter functions. You can select one, but we will select both functions, and click on **Add facet**, Metamask will pop up to sign the transaction. This calls the `diamondCut` function in the diamond contract to add the function calls to the proxy. You can see the transaction we did for this sample here https://goerli.etherscan.io/tx/0x54f686593841b4138d94ba1d4e3e8a29bb2b8a19c9af1d9bbfad3010099403b4

Now, we can test the facet methods. The interface shows both the getter and setter on the right side of the screen in a MessageFacet square. At the bottom you can hit the **write** button and select `setMessage` and enter a message, for instance, we put `Peace, Love and Web3`, and hit **execute**

This calls the `setMessage` function on the diamond contract (not the facet) and the proxy will do the `delegateCall` to the configured facet. You can see our test transaction here and verify that the contract we called is the proxy and not the facet: https://goerli.etherscan.io/tx/0x3e5739bdf3cf997b4a5926c80f1ef7d93c46c9be75e8ee7a9b2f3aa1ee751736.

You can close the form to continue.

Now, we can read the stored message, just select **read** below the **MessageFacet** square, select `getMessage`and execute. This will call the diamond proxy and inside will find the method on the facet and `delegateCall` the function. This returns our message. As this is a `view` function, it doesn't need a transaction.

Now we will turn our message code into a library to make it reusable and we will show how to use it from two facets

First, rename `MessageFacet.sol` into `MessageLibrary.sol` with this content, and change the contract definition, just change `contract MessageFacet` to `library MessageLibrary`, And make all functions internal. The code should look like this:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.8;

library MessageLibrary {
    // (1) Declare a constant to determine the slot to be used by this facet
    bytes32 internal constant NAMESPACE = keccak256("massage-facet.storage");

    // (2) Layout our storage with the variables we are going to use with this facet
    // In this case, we only want to store a message
    struct Storage {
        string message;
    }

    // (3) Retrieval function to get the storage from the defined slot
    function getStorage() internal pure returns (Storage storage s) {
        bytes32 ns = NAMESPACE;
        // (3.1) Set the slot position to reference the storage we want to manage with this facet
        assembly {
            s.slot := ns
        }
    }

    // (4) Setter function to store the message in our storage
    function setMessage(string calldata _message) internal {
        // (4.1) Get storage
        Storage storage s = getStorage();
        // (4.2) Set the message value
        s.message = _message;
    }

    // (5) Getter function to read our message from storage
    function getMessage() internal view returns (string memory) {
        return getStorage().message;
    }
}
```

Now we create 2 files, `MessageWriteFacet.sol` and `MessageReadFacet.sol`, and put this code:

```solidity
// MessageWriteFacet.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.8;

// (1) We import the library. This will put the library content that is used by this contract into the deployed contract
import "./MessageLibrary.sol";

contract MessageWriteFacet {
    // (2) Setter function to store the message in our storage
    function setMessage(string calldata _message) external {
        // (2.1) call library function
        MessageLibrary.setMessage(_message);
    }
}
```

```solidity
// MessageReadFacet.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.8;

// (1) We import the library. This will put the library content that is used by this contract into the deployed contract
import "./MessageLibrary.sol";

contract MessageReadFacet {
    // (2) getter function to read the message in our storage
    function getMessage() external view returns (string memory) {
        // (2.1) call library function
        return MessageLibrary.getMessage();
    }
}
```

Now, compile the 3 files, you will only deploy and verify the last two files `MessageWriteFacet.sol` and `MessageReadFacet.sol`, and then, go to [Louper](https://louper.dev/) to register them to your diamond proxy as you did with the previous one. You can deploy the diamond contract again so you don't lose the previous sample, but you can try and unregister `MessageFacet` and register de new ones, this way you are doing an upgrade to your diamond.

You can see the deployed write and the read contracts here:

- MessageReadFacet --> [0x536De715eCa47A1c6da6a72CA040BfAdAc7018b5](https://goerli.etherscan.io/address/0x536De715eCa47A1c6da6a72CA040BfAdAc7018b5)
- MessageWriteFacet --> [0xB2E233452c59e0F8EeC84D73dEb1f93f0d7A1065](https://goerli.etherscan.io/address/0xB2E233452c59e0F8EeC84D73dEb1f93f0d7A1065)

You can test the same way as before, you will see that you will have 2 facets configured, each with one function call

Here is the Louper url or `VCDiamond` contract: https://louper.dev/diamond/0x05aA6Fe2DACbF4d8D4fa9EA4935aa73aD6e313F2?network=goerli

### Using hardhat with some plugins

TBD

## Arquitecture

![Architecture](resources/Architecture.png)

All the facets with all the project functionality are accessed from one proxy contract. Everything stored in the same proxy storage permits us to upgrade or replace any facet and have it all together in one place

## Conclusions

Diamonds address our main problems about having all the different modules and functionality well organized, easy to maintain, and easy to upgrade.

Being a new technology is not a threat because our project will take time to see the light, and we will be adding any update on the EIP to our project, and this should be easy to do.

## References

- Nick Mudge, "EIP-2535: Diamonds, Multi-Facet Proxy," Ethereum Improvement Proposals, no. 2535, February 2020. [Online serial]. Available: https://eips.ethereum.org/EIPS/eip-2535.
- Nick Mudge implementations. https://github.com/mudgen/Diamond
- https://github.com/mudgen/awesome-diamonds
- https://info.diamonds/
