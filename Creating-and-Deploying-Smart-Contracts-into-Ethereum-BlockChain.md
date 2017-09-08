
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

2) Create a new file HelloWorld.sol in contracts folders.




3) Enter into truffle console from the folder

4) Compile the code

5) Migrate the code

6) Create an instance for the deployed the contract

      HelloWorld.deployed().then(function(instance){hello1=instance})

7) Accessing contract member functions

         hello1.balance.call()     // to check value of a variable 

	hello1.deposit(100).then(console.log) // to call a function deposit

8) Accessing contract address and ABI

hello1.address
hello1.abi