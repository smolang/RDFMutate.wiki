# Mutation Operator Specification

Mutation operators are used to describe the way the the knowledge graph is modified to generate a mutant KG. In general, the operators describe templates with variables that can match at various places in a knowledge graph. We allow to use operators implemented as a java class and to use custom operators that are parsed from SWRL rules. In one configuration file, operators from multiple java modules and multiple files can be imported.

## Java classes as Mutation Operators
Mutation Operators are implemented as java classes. They can be used by naming the java module that contains them and their name in the configuration file. The following is such an example:
```
mutation_operators:
    - module:
        location: org.smolang.robust.mutant.DefinedMutants
        operators: 
            - className: AddSubclassRelationMutation
            - className: AddObjectPropertyRelationMutation
```
The user needs to specify a few elements: 
- The `module` contains information for all operators from one module. Operators from multiple modules can be imported by providing a list of `module` elements
- `location`: the name of the java module
- `operators`: the operators that should be used from this module. It contains a list of `className` elements that specify the names of the mutation operators that should be used.
  
All mutation operators that RDFmutate provides are contained in the [[List of Predfeined Mutation Operators|List-of-Mutation-Operators]].

Instructions on how to implement you own mutation operators are provided in the [[Developer Documentation|Developer-Documentation]].

## SWRL Rules as Mutation Operators
We use RDF  graphs to provide an input format for custom mutation operators. This provides a mechanism to read cusom mutation operators from files. In particular, we use a custom interpretation of [SWRL rules](https://www.w3.org/submissions/SWRL/) as mutation operators. While the standard interpretation of a SWRL rule is to infer additional assertions in the RDF graph, we interpret a SWRL rule as a change of the RDF graph. A mutation operator described by a SWRL rule can be applied at all locations in an RDF graph where its body matches. When the mutation operator is applied, the consequences described by the assertions in its head are performed. In the simplest case, this means that the atoms in the head are added to the RDF graphs. To express more complex consequences, we use SWRL’s feature of using custom “buitin” atoms.

### Configuration File
The following snippet from a configuration file demonstrates how to read mutation operators from a file:
```
mutation_operators:
    - resource:
        file: examples/wiki/allFeatures/addRelation.ttl
        syntax: swrl
```
The user needs to specify a few elements: 
- `resource` contains all information about importing operators from a file
- `file` is the path of the file
- `syntax` specifies the syntax that is used to specify the mutation operator. At the moment, RDFmutate supports only `swrl`. Instructions on how to add a new format can be found in the [[Developer Documentation|Developer-Documentation]].

All mutation operators from a file are imported. I.e., if the file contains multiple SWRL rules, multiple operators are imported. The user can specify multiple files to import mutation operators in one configuration file by listing multiple `resource` elements in the `mutation_operators` element.

### Basic Syntax

### Custom Semantics
- i.e. mention that we allow for arbitrary properties

### Example

## SWRL Extensions
- consequences are always with respect to graph before mutation, e.g. if node is deleted + used positively in head --> all old statements deleted + new statement with this node added

### Allowed Built-Ins

### Example
