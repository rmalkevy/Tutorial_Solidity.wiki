Smart contracts for Ethereum blockchain are written on Solidity. This language was created only for developing smart contracts.

I have been using [Remix](https://remix.ethereum.org/#optimize=false&version=soljson-v0.4.23+commit.124ca40d.js) - Solidity IDE. This environment supports the latest versions of Solidity, a debugger, and other features.

Here we will create a smart contract on the ERC20 standard. It is the most common and allows your token to be supported by any wallets and exchanges. The code used here is taken from Zeppelin library - the safest smart contract library. This will allow you to learn from the best examples.

### First step
Open [Remix](https://remix.ethereum.org/#optimize=false&version=soljson-v0.4.23+commit.124ca40d.js).
In the left corner of the page, you can find a button that creates a new file. Press and give a name to your file. I called it MalCoin.sol.

### Second step
Now I am going to create the contract.

```js
pragma solidity ^0.4.21; // the latest stable version of Solidity

contract MalCoin {
    // we will fill contract during the tutorial
}
```
The word `contract` here is the same as `class` in other programming languages.

### Third step
Filling the contract with the basic functionality.

We need a variable that will keep the balance of each token owner.

```js
mapping(address => uint256) public balances;
```

`address` - the type of data in which you can save the address. This may be the address of the token owner's wallet or the address of another smart contract.

`uint256` is a data type in which only unsigned numbers can be stored. Generally, in Solidity, everything works on `uint` - (unsigned int in C++ and C). It does not have the floating point numbers. `uint256` can be written as `uint`, but for better code reading, I use only `uint256`.

`mapping` is a type of data that works like dictionaries `key => value`.

`public` - a modifier that allows a contract that inherits a MalCoin contract to use this variable. The syntax `address => uint256` means that the `address` is a key and `uint256` is a variable (token owner's balance).


Now, we will create a variable in which the total number of tokens will be stored.

```js
uint256 public totalSupply_;
```

We create a function that will return us the balance of a particular token owner. The syntax of the function is similar to that used in JS.

```js
function balanceOf(address owner) public view returns (uint256) {
    return balances[owner];
}
```

`view` - function modifier. It tells the compiler that this function does not change anything in the blockchain, but simply wants to get value from mapping. This helps optimize the compiler's work and make computing less costly. 

Create a function by which you can get totalSupply_ of the token.

```js
function totalSupply() public view returns (uint256) {
    return totalSupply_;
}
```

As you can see, so far the functionality does not allow us to send tokens to other users. So let's write the `transfer` function.

```js
function transfer(address _to, uint256 _value) public returns (bool) {
    // here we don't allow to throw the tokens at a zero address
    require(_to != address(0));
    // here we check whether the sender has an appropriate number of tokens
    require(_value <= balances[msg.sender]);

    // here we reduce the sender's balance by the appropriate amount
    balances[msg.sender] = balances[msg.sender] - _value;
    // here we increase the payee's balance by the appropriate amount
    balances[_to] = balances[_to] + _value;
    // event about token transfer
    emit Transfer(msg.sender, _to, _value);
    return true;
}
```

This function has a lot new. Let's look at everything in order.

`require` - a function that is built into Solidity and allows you to stop the code execution and make changes to the blockchain if the conditions specified in it are not met. If (_to! = Address (0)) == true, then the code will run further. If it is false, the throwing mechanism will work.
