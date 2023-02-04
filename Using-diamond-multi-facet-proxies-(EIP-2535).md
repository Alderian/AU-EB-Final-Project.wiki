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

Websites like **Etherscan** or even **Dune Analytics** don't support diamond contracts natively yet. There is **Louper** that provides an interface for accessing and viewing all diamond functions. there are extensions you can add to your contracts to make them accessible on Etherscan, also, plugins to use with hardhat and other useful tools to manage facet upgrades, etc

There is no easy way of viewing events and inner transactions, but some tools are in the way.

## Examples

Let's dive into some examples to better understand how diamonds work.

### Using remix

We start by showing how storage and function accessors work with a very simple example using remix
Create a project with

### Using hardhat with some plugins

## Arquitecture

![Architecture](../resources/Architecture.png)

All the facets with all the project functionality are accessed from one proxy contract. Everything stored in the same proxy storage permits us to upgrade or replace any facet and have it all together in one place

## Conclusions

Diamonds address our main problems about having all the different modules and functionality well organized, easy to maintain, and easy to upgrade.

Being a new technology is not a threat because our project will take time to see the light, and we will be adding any update on the EIP to our project, and this should be easy to do.

## References

- Nick Mudge, "EIP-2535: Diamonds, Multi-Facet Proxy," Ethereum Improvement Proposals, no. 2535, February 2020. [Online serial]. Available: https://eips.ethereum.org/EIPS/eip-2535.
- Nick Mudge implementations. https://github.com/mudgen/Diamond
- https://github.com/mudgen/awesome-diamonds
