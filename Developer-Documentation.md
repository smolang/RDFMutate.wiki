# Add new Mutation Operators
- add subclass of Mutation
- implement "isApplicable" and "createMutation" functions

# New Consistency Check
- add subclass to "MaskReasoner" that implements "is consistent"
- adjust "MaskReasonerFactory" and "ReasoningBackend" enum (all in file with "MaskReasoner")

# Use custom Mutation Strategies
- add strategy to enum --> refer to from config
- subclass of strategy class

# Custom Input Format for Mutation Operators
- add format to enum --> refer to from config
- add custom parser (produce abstract mutations)
- add option in selection of parser