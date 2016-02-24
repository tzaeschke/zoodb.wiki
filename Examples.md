## Examples

ZooDB contains usage examples in the [`/examples`](https://github.com/tzaeschke/zoodb/tree/master/examples/org/zoodb/jdo) folder.


### Example 1 - Basic Usage

[Code](https://github.com/tzaeschke/zoodb/tree/master/examples/org/zoodb/jdo/ex1)

This example demonstrates basic functionality:
* Create/delete databases
* How to turn a class into a persistent class: add `extends ZooPC` and an default constructor to the class definition and insert `zooActivateRead()` into getter methods and `zooActivateWrite()` into setter methods
* Open a database
* Transparent persistence: Once one persistent object (PC) is made persistent, all reachable objects will be stored as well. Changes to objects are detected automatically (via `zooActivateWrite()`).
* Basic queries
* Extents: a faster query, but without filter


### Example 2 - Inheritance, Indexing, Navigation & Path-Queries

[Code](https://github.com/tzaeschke/zoodb/tree/master/examples/org/zoodb/jdo/ex2)

This example demonstrates some more advanced features:
* How to handle inheritance: Simply extend a persistent class
* Indexes can be created with `ZooJdoHelper.createIndex(...)`
* How to use navigation: simplify follow a Java reference (no JOIN on primary keys needed!)
* Path Queries: query over references, this is similar to multiple JOINs in RDBMS. For example, querying `teacher.name == "Peter"` on the Course class returns all courses whose teacher is called Peter. Null references always evaluate to false.

