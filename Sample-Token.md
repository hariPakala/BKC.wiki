
1) Create a new folder 'learnSol'
```javascript
      learnSol $:- truffle init 
```
   Truffle initialize creates a folder structure with a set components as below.

```javascript
 '|-- learnSol',
  '    |-- package-lock.json',
  '    |-- truffle.js',
  '    |-- contracts',
  '    |   |-- ConvertLib.sol',
  '    |   |-- MetaCoin.sol',
  '    |   |-- Migrations.sol',
  '    |-- migrations',
  '    |   |-- 1_initial_migration.js',
  '    |   |-- 2_deploy_contracts.js',
  '    |-- test',
  '        |-- TestMetacoin.sol',
  '        |-- metacoin.js',
 
```

2) Create a new file owned.sol in contracts folders and copy the below code.

```javascript

pragma solidity >=0.4.21;

contract owned {
        address public owner;

        function owned() public {
            owner = msg.sender;
        }

        modifier onlyOwner {
            require(msg.sender == owner);
            _;
        }
}
```
3) Create new file named mortal.sol with the below content

```javascript
import "owned.sol";
contract mortal is owned {
    function kill() public onlyOwner {
        selfdestruct(owner);
    }
}

```
4) Create a new file named fintechtoken.sol with the below content

```javascript
import "mortal.sol";
import "owned.sol";
contract FintechTok  is owned,mortal {
    string public name;
    string public symbol;
    uint256 public _tokenSupply;

    mapping (address => uint256) public balanceOf;
    event Transfer(address indexed from, address indexed to, uint256 value);

    function FintechTok(
        uint256 InitialSupply,
        string memory TokenName,
        string memory TokenSymbol
    ) public {
        balanceOf[msg.sender] = InitialSupply;
        name = TokenName;
        symbol = TokenSymbol;
        _tokenSupply = InitialSupply;
    }

    function _transfer(address _from, address _to, uint _value) internal {

        require(balanceOf[_from] >= _value);
        balanceOf[_from] -= _value;
        balanceOf[_to] += _value;
        emit Transfer(_from, _to, _value);
    }

    function transfer(address _to, uint256 _value) public returns (bool success) {
        _transfer(msg.sender, _to, _value);
        return true;
    }

    function printBalance(address addr) internal view returns (uint256) {
	return balanceOf[addr];
    }

    function issueNewTokens(uint256 noTokens) onlyOwner public {
    	require(msg.sender == owner);
	balanceOf[msg.sender] += noTokens;
	_tokenSupply += noTokens;
    }
}
```
4) Add an entry into 2_deploy_contracts for the HelloWorld contract.

```javascript

var owned = artifacts.require("./owned.sol");
var mortal = artifacts.require("./mortal.sol");
var fintechtoken = artifacts.require("./fintechtoken.sol");

module.exports = function(deployer) {
  deployer.deploy(fintechtoken);
};

```

5) From a command prompt, enter into truffle console mode inside the 'learnSol' folder.

```javascript
  
   truffle compile

```

6) Migrate the code


```javascript
  
   truffle migrate

```

7) Create an instance for the deployed the contract

```javascript
  
   HelloWorld.deployed().then(function(instance){hello1=instance})

```
   
7) Accessing contract member functions

```javascript
  
   hello1.bal.call()     // to check value of a variable 

   hello1.depo(100).then(console.log) // to call a function deposit

```
  
8) Accessing contract address and ABI

```javascript
  
   hello1.address
   hello1.abi


```
  