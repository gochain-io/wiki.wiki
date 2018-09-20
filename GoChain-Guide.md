
***
## Deploying a Smart Contract

## Resources
1. [MyEtherWallet](https://www.myetherwallet.com/)
2. [VS Code](https://code.visualstudio.com/)
3. [VS Code Solidity Extension](https://marketplace.visualstudio.com/items?itemName=JuanBlanco.solidity)
***
## Deploying
### Sample Solidity Code

* To get started, copy the code sample below and paste into VS Code in a new file called mytoken.sol

```
pragma solidity ^0.4.20;

contract MyToken {
    /* This creates an array with all balances */
    mapping (address => uint256) public balanceOf;

    /* Initializes contract with initial supply tokens to the creator of the contract */
    function MyToken(
        uint256 initialSupply
        ) public {
        balanceOf[msg.sender] = initialSupply;              // Give the creator all initial tokens
    }

    /* Send coins */
    function transfer(address _to, uint256 _value) public returns (bool success) {
        require(balanceOf[msg.sender] >= _value);           // Check if the sender has enough
        require(balanceOf[_to] + _value >= balanceOf[_to]); // Check for overflows
        balanceOf[msg.sender] -= _value;                    // Subtract from the sender
        balanceOf[_to] += _value;                           // Add the same to the recipient
        return true;
    }
}
```
***
### Compile the code
1. Compile the code by clicking on 'compile' or pressing F5
2. This will create a few files in a bin/ directory, open MyToken.bin. This contains your contract bytecode, which you’ll use below.
***

