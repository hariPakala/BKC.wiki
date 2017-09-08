
1) Create a new folder 'learnSol'
   learnSol $:- truffle init 
   Truffle initialize creates a folder a set components as below.

```javascript
 * [tree-md](./tree-md)
 * [dir2](./dir2)
   * [file21.ext](./dir2/file21.ext)
   * [file22.ext](./dir2/file22.ext)
   * [file23.ext](./dir2/file23.ext)
 * [dir1](./dir1)
   * [file11.ext](./dir1/file11.ext)
   * [file12.ext](./dir1/file12.ext)
 * [file_in_root.ext](./file_in_root.ext)
 * [README.md](./README.md)
 * [dir3](./dir3)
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