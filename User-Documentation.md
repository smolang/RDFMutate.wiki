# How to Run the Tool
We assume you set up the tool using one of the options described on the [[Installation page|Installation]].
## Command Line Arguments
RDFmutant expects one command line argument specifying the configuration file that describes the mutation that should be performed. The arbument is `--conf=<configuration-file>`, where `<configuration-file>` is the path of the yaml file containing the configuration. We describe in the next paragraph how this file needs to be structured.

## Configuration Specification
Configuration files contain all the information necessary to perform a mutation. The files use the `yaml` format. We first show the mandatory elements before discussing all possible arguments. 

### Minimal Configuration File
To use the minimal configuration elements, set the argument `strict_parsing` to true. This allows the tool to use default values for arguments that where not provided. The following elements need to be contained:
* `seed_graph`: 
  - contains information about the knowledge graph that is used as the seed to start mutating
  - mandatory element `file`: path, where to find the file containing the knowledge graph
* `output_graph`:
  - contains information where to save the generated knowledge graph
  - mandatory element `file`: path, where to save the file containing the knowledge graph
  - default behavior: if the output file does already exists, no mutant is generated
* `number_of_mutations`: an integer specifying how many mutation operators should be applied to generate the mutant
* `mutation_operators`:
  - a list of all the mutation operators that should be imported to be considered for the mutation
  - elements in the list can either be file resources or java modules 
  - `resource` elements:
    - contain files from which the mutation operators are imported 
    - mandatory element `file`: path, where to find the file containing the mutation operators
    - mandatory element `syntax`: syntax of the encoding of the operators (see paragraph about how to specify mutation operators further down below)

#### Example
Here is an example of such a minimal configuration file.
```
strict_parsing: false

seed_graph:
    file: examples/wiki/minimal/simpleKG.ttl
    
output_graph:
    file: examples/wiki/minimal/outputKG.ttl
    
number_of_mutations: 1

mutation_operators:
    - resource:
        file: examples/wiki/minimal/addRelation.ttl
        syntax: swrl
```
### Additional Elements
* print_summary
* file types (rdf / owl)
* overwrite output
* strategy (name + seed)
* condition (--> see separate file)
* mutation operators (--> see separate file)

# Mask Specification

Masks are way to restrict the shape of the generated mutants. We discuss the motivation why to use them and how to obtain them in detail in our publication ["Mutation-Based Integration Testing of Knowledge Graph Applications"](https://doi.org/10.1109/ISSRE62328.2024.00052).

## how to specify in cofiguration file

## SHACL Shapes as Masks

## Example

# Mutation Operator Specification

Mutation operators are used to describe the way the the knowledge graph is allowed to evolve. In general, they describe templates with variables that can match at various places in a knowledge graph. We use SWRL rules to encode the mutations.

## Predefined Operators
- how to add in configuration
- --> refer to list of all of them

## Rules as Mutation Operators
- how to add in configuration

### Basic Syntax

### Custom Semantics
- i.e. mention that we allow for arbitrary properties

### Example

## SWRL Extensions
### Allowed Built-Ins

### Example





