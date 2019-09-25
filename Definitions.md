This page defines the core data structures and roles that exist in Hyperdrive.

**Transaction**

A transaction is an atomic unit of execution. The execution of a transaction requires some initial state, and produces an output state (that is `execute :: Transaction -> State -> State`). 

**Plan**

A plan represents the pre-processed data that is needed to apply a set of transactions to a state. The pre-processed data depends on the secure multi-party computation that is used for execution.

**State**

**Block**

**Signatory**

**Message**