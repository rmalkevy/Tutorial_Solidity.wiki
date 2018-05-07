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

`require` - a function that is built into Solidity and allows you to stop the code execution and make changes to the blockchain if the conditions specified in it are not met. If (_to != Address (0)) == true, then the code will run further. If it is false, the throwing mechanism will work.

`emit Transfer (...)` is an event that we have not yet written. Events are used to report certain operations. There are some programs that are able to catch and show their message to the user. For example - electronic wallets are able to catch events and show them to the user. 
`msg.sender` is the user who calls the function. `msg` is an object that is built into Solidity. Works as a global variable. 

Implementation of `event Transfer`.
In the events, there is only a signature without realization.

```js
event Transfer(address indexed _from, address indexed _to, uint256 _value);
```

Now our contract with the basic functionality looks like this.

```js
contract MalCoin {
    mapping(address => uint256) balances;
    uint256 totalSupply_;

    event Transfer(address indexed _from, address indexed _to, uint256 _value);

    function totalSupply() public view returns (uint256) {
    	return totalSupply_;
    }

    function transfer(address _to, uint256 _value) public returns (bool) {
    	require(_to != address(0));
    	require(_value <= balances[msg.sender]);

    	balances[msg.sender] = balances[msg.sender] - _value;
    	balances[_to] = balances[_to] + _value;
    	emit Transfer(msg.sender, _to, _value);
    	return true;
    }

    function balanceOf(address _owner) public view returns (uint256) {
    	return balances[_owner];
    }
}
```

### Fourth step

Fill the contract with a full functionality that meets the ERC20 standard. There are situations when you need to allow other users or contracts to use your token balance. To do this, we create a mapping that stores information about how many tokens one user has allowed to use for another user.

```js
mapping (address => mapping (address => uint256)) internal allowed;
```

This mapping looks odd. But with the help of it you can do the following:

```js
address public user = 0xdd870fa1b7c4700f2bd7f44238821c26f7392148
address public user1 = 0xca35b7d915458ef540ade6068dfe2f44e8fa733c
address public user2 = 0x14723a09acff6d2a60dcdf7aa4aff308fddc160c
address public someContract = 0x4b0897b0513fdc7c541b6d9d7e929c4e5364d2db

allowed[user][user1] = 1000;
allowed[user][user2] = 20000;
allowed[user][someContract] = 100000;
```

As you can see, the user allowed user1 to use 1000 tokens, and user2 - 20000, and someContract - 100000.

Now I am going to write a function that will set a token limit.

```js
function approve(address _spender, uint256 _value) public returns (bool) {
    // setting token limit
    allowed[msg.sender][_spender] = _value;
    // event about setting of token limit
    emit Approval(msg.sender, _spender, _value);
    return true;
}
```

Implementation of `event Approval`.

```js
event Approval(address indexed owner, address indexed spender, uint256 value);
```

With the `transfer` function, we can only transfer the tokens from `msg.sender` to the recipient. Now, with the help of the `allowed` variable, we will write a function that can transfer the tokens from any address to another.

```js
function transferFrom(address _from, address _to, uint256 _value) public returns (bool) {
    require(_to != address(0));
    require(_value <= balances[_from]);
    //  Here we check if _from gave to the msg.sender permission to send tokens
    require(_value <= allowed[_from][msg.sender]);

    balances[_from] = balances[_from] - _value;
    balances[_to] = balances[_to] + _value;

    // Decrease the amount of tokens allowed for use
    allowed[_from][msg.sender] = allowed[_from][msg.sender] - _value;
    emit Transfer(_from, _to, _value);
    return true;
}
```

In order to see how many tokens are allowed to use for a single user, we will write the `allowance` function.

```js
function allowance(address _owner, address _spender) public view returns (uint256) {
    return allowed[_owner][_spender];
}
```

In order to increase or decrease the `Approval`, we will write additional two functions.

```js
function increaseApproval(address _spender, uint _addedValue) public returns (bool) {
    allowed[msg.sender][_spender] = allowed[msg.sender][_spender] +_addedValue;
    emit Approval(msg.sender, _spender, allowed[msg.sender][_spender]);
    return true;
}

function decreaseApproval(address _spender, uint _subtractedValue) public returns (bool) {
    uint oldValue = allowed[msg.sender][_spender];
    if (_subtractedValue > oldValue) {
    	allowed[msg.sender][_spender] = 0;
    } else {
    	allowed[msg.sender][_spender] = oldValue - _subtractedValue;
    }
    emit Approval(msg.sender, _spender, allowed[msg.sender][_spender]);
    return true;
}
```

After we have written a smart contract, we will make it more secure. The problem of any numerical variables is that they are allocated a specific number of bits. In Solidity, you can create variables that can store 256 bits. The maximum number that fills in 256 bits is 115792089237316195423570985008687907853269984665640564039457584007913129639935. Do you think that you will never get such numbers because they are too large? But this number is pretty easy to get. Now I'll show it on a simple example:

```js
uint256 public num = 0;
uint256 public max = num - 1;
```

Now the variable max has a number that I mentioned above. Check it out in the remix.

In fact, there are many more problems with numbers that need to be avoided. To do this, I use the SafeMath library for any mathematical operations. It makes the operations reliable and protects the value from overflow.

Together with the SafeMath library, our code will look like this:

```js
pragma solidity ^0.4.21;

library SafeMath {

    function mul(uint256 a, uint256 b) internal pure returns (uint256 c) {
        if (a == 0) {
	    return 0;
	}
        c = a * b;
        assert(c / a == b);
        return c;
    }

    function div(uint256 a, uint256 b) internal pure returns (uint256) {
        // assert(b > 0); // Solidity automatically throws when dividing by 0
        // uint256 c = a / b;
        // assert(a == b * c + a % b); // There is no case in which this doesn't hold
        return a / b;
    }

    function sub(uint256 a, uint256 b) internal pure returns (uint256) {
        assert(b <= a);
        return a - b;
    }

    function add(uint256 a, uint256 b) internal pure returns (uint256 c) {
        c = a + b;
        assert(c >= a);
        return c;
    }
}

contract MalCoin {
    using SafeMath for uint256;

    mapping(address => uint256) balances;
    uint256 totalSupply_;
    mapping (address => mapping (address => uint256)) internal allowed;

    function totalSupply() public view returns (uint256) {
        return totalSupply_;
    }

    function transfer(address _to, uint256 _value) public returns (bool) {
        require(_to != address(0));
        require(_value <= balances[msg.sender]);

        balances[msg.sender] = balances[msg.sender].sub(_value);
        balances[_to] = balances[_to].add(_value);
        emit Transfer(msg.sender, _to, _value);
        return true;
    }

    function balanceOf(address _owner) public view returns (uint256) {
        return balances[_owner];
    }

    function transferFrom(address _from, address _to, uint256 _value) public returns (bool) {
        require(_to != address(0));
        require(_value <= balances[_from]);
        require(_value <= allowed[_from][msg.sender]);

        balances[_from] = balances[_from].sub(_value);
        balances[_to] = balances[_to].add(_value);
        allowed[_from][msg.sender] = allowed[_from][msg.sender].sub(_value);
        emit Transfer(_from, _to, _value);
        return true;
    }

    function approve(address _spender, uint256 _value) public returns (bool) {
        allowed[msg.sender][_spender] = _value;
        emit Approval(msg.sender, _spender, _value);
        return true;
    }

    function allowance(address _owner, address _spender) public view returns (uint256) {
        return allowed[_owner][_spender];
    }

    function increaseApproval(address _spender, uint _addedValue) public returns (bool) {
        allowed[msg.sender][_spender] = allowed[msg.sender][_spender].add(_addedValue);
        emit Approval(msg.sender, _spender, allowed[msg.sender][_spender]);
        return true;
    }

    function decreaseApproval(address _spender, uint _subtractedValue) public returns (bool) {
        uint oldValue = allowed[msg.sender][_spender];
        if (_subtractedValue > oldValue) {
            allowed[msg.sender][_spender] = 0;
        } else {
            allowed[msg.sender][_spender] = oldValue.sub(_subtractedValue);
        }
        emit Approval(msg.sender, _spender, allowed[msg.sender][_spender]);
        return true;
    }
}
```