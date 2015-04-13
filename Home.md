## GraphExec Overview

**GraphExec** is an easy to use .NET library providing a graph-like structure around execution. Through the use of security-enabled linked nodes and providers, **GraphExec** offers developers full, explicit, flexible control over execution.

## [Security](wiki/Security)

Security is a high priority for **GraphExec**. All base node classes that are provided require a permission checking provider. Doing this places security in the forefront where it belongs. [Read more](wiki/Security)

## [Providers](wiki/Providers)

Without data and behavior, execution is fruitless. **GraphExec** providers come in flavors of Data, Behavior, and Composite. Data providers support the retrieval of data necessary for Node execution. Behavior providers are responsible for providing key functionality to the Node. Composite providers combine data and behavior capabilities. [Read more](wiki/Providers)

## [Nodes](wiki/Nodes)

Without execution, data and behavior are mere characteristics of a system. **GraphExec** nodes encapsulate system execution in a sort of possessive hierarchy allowing comprehensive control over program flow and execution. Each node has an associated provider (data, behavior, or composite) and are able to be chained to form an execution graph. [Read more](wiki/Nodes)