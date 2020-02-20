# IDLReasoner

## What is IDLReasoner?

IDLReasoner is a CSP-based Java library that allows to programmatically analyze IDL documents. Specifically, IDLReasoner translates input IDL specifications to CSPs using [MiniZinc](https://www.minizinc.org), a constraints solving language designed for modeling optimization problems in a high-level, solver-independent way. The IDLReasoner architecture is:

<p align="center">
<img src="https://i.ibb.co/H4BVZyx/2020-02-20.png" alt="2020-02-20" border="0" width=50%>
</p>

The library comprises three main components:
* **MiniZincMapper:** Which translates variables from the API specification and dependencies from IDL to MiniZinc, and manipulates the resulting MiniZinc file accordingly for each analysis operation.
* **Resolutor:** Which performs the calls to the selected CSP solver.
* **Solver:** Which leverages the MiniZincMapper and the Resolutor components to execute the nine analysis operations.

## How can I use it?

You can check on our [User Guide](https://github.com/isa-group/IDLReasoner/wiki/User-Guide) to implements in your Java Project.

## What is IDL?

IDL (_Inter-parameter Dependency Language_) is a textual domain-specific language for the specification of dependencies among input parameters in web APIs

## How can I program in IDL?

You can check our [IDL Language](https://github.com/isa-group/IDLReasoner/wiki/IDL-Language) section to learn more about IDL.
