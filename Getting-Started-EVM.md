# Basics

To initialize manticore for EVM you can do the following:

```Python
from manticore.ethereum import ManticoreEVM

m = MaticoreEVM()
```
Initially there is a single empty state. ManticoreEVM provides convenient methods to populate the initial state directly from the [ManticoreEVM](https://manticore.readthedocs.io/en/latest/evm.html#manager) object.

## Adding accounts

The user can create accounts and send transactions at any state. The transactions are emulated even if symbolic arguments were provided. The resulting list of states can be examined later.

[create_account](https://manticore.readthedocs.io/en/latest/evm.html?highlight=create_account#manticore.ethereum.ManticoreEVM.create_account)

```Python
user = m.create_account(balance=123, name="user")
```

## Creating the contract

You can create a contract in manticoreEVM emulated execution environment from its solidity source code. Assigning a `name=` argument will help understanding the logs after. 

```Python
source = '''
contract IsThisReachable {
	event Log(string);
	function foo(uint x, uint y) payable public{
		if (x > y){
			emit Log("Found a bug");
		}
	}
}
'''

contract = m.solidity_create_contract(source, owner=user, name="contract")
```

Once you have the contract setup to your liking you can perform functions on the contract by calling the function

```Python
contract_account.function(...)

# You can also pass symbolic values to functions with
contract_account.function(m.make_symbolic_value(name="Name"), ...)
```

## Symbolic values

You can create symbolic values and pass them as parameters to most functions. (`name=` is optional)

```Python
x = m.make_symbolic_value()

y = m.make_symbolic_value()

# you can also make buffers of a limited size with
# symbolic_data = m.make_symbolic_buffer(320)
```

## Performing a transaction

```Python
# You can call a function with
contract.foo(x, y)

# or if you want to be more explicit
# m.transaction(
#     caller=user_account, address=contract_account, value=uservalue, data=userdata
# )
```

[`transaction`](https://manticore.readthedocs.io/en/latest/evm.html?highlight=create_account#manticore.ethereum.ManticoreEVM.transaction)

## Checking on states

This next part shows iterating over every state and then over every thing that state outputs to log.

```Python3
print(f"No states: {m.count_states()}")

for st in m.all_states:
    evm = st.platform
    for log in evm.logs:
		...
```

[`state`](https://manticore.readthedocs.io/en/latest/states.html?highlight=statebase#manticore.core.state.StateBase)

[`platform`](https://manticore.readthedocs.io/en/latest/evm.html?highlight=evmworld#manticore.platforms.evm.EVMWorld)

Next in order to check that we are at the right place we need to convert an evm string to python so we can compare.

Once we know where we want to be we can solve our symbolic values with
[`st.solve_one()`](https://manticore.readthedocs.io/en/latest/states.html?highlight=solve_one#manticore.core.state.StateBase.solve_one).

You can also call generate_testcase if you would like to make sure this is output to the mcore_(m.workspace) file.

```Python3
		...
        if b"Found a bug" in ABI.deserialize("string", st.solve_one(log.memlog)):
            print("Found a bug. x: %s , y: %s" % (st.solve_one(x), st.solve_one(y)))
            m.generate_testcase(st)

print(f"Check testcase at {m.workspace}")
```
[`ABI`](https://manticore.readthedocs.io/en/latest/evm.html#abi)

# Advanced

## Operating on a running contract

EVM provides a way register callbacks to a number of different EVM events via plugin objects [plugins](https://github.com/trailofbits/manticore/wiki/Plugins).

## EVM State

You can access the world in a plugin callback with:

```Python
from manticore.core.plugin import Plugin

class testplugin(Plugin)
	def will_decode_instruction_callback(self, state, pc):
		world = state.platform
```

[`world`](https://manticore.readthedocs.io/en/latest/evm.html?highlight=evmworld#manticore.platforms.evm.EVMWorld)

[`state`](https://manticore.readthedocs.io/en/latest/states.html#manticore.core.state.StateBase)

## ABI 

The ABI can help build up data using type specifications

```Python
from manticore.ethereum import ABI
ABI.serialize("(uint,uint)", m.make_symbolic_value(), m.make_symbolic_value())
```

[`ABI`](https://manticore.readthedocs.io/en/latest/evm.html#manticore.ethereum.ABI)
