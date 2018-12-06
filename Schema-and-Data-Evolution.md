Schema/Data Evolution allows modifying the class schema (fields/classes/...) of stored classes and objects. There are two main areas to consider: Schema evolution (changing class/field structure such as names and types) and Data evolution (initializing new fields, changing field values, ...).

**Please be aware that the Schema/Data evolution functionality in ZooDB is not fully developed**. 
_Schema evolution (add/remove/rename) on classes and fields should all work. Data evolution operations are currently limited to Fields operations should always work for primitive fields, arrays and references to persistent objects. Fields with References Simple operations should work (add/remove/rename classes and fields of type primitive, array or references to other persistent objects), but data evolution on more complex types (Lists, SCOs, ...) is currently not supported._

Also: Things should either work or throw an `UnsupportedOperationException`. If an operation executes, but the result is unexpected/wrong, please consider filing an Issue/Ticket.

### Schema Evolution Examples ### 

In order to evolve the schema/data we first have to open a transaction, just as we do for normal database access:

`pm.currentTransaction().begin();`

Adding a class (by default not necessary because new classes are added automatically by ZooDB):

`ZooJdoHelper.schema(pm).addClass(TestClassTiny.class);`
	
Rename a class:

```
ZooClass s1 = ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName());
s1.rename(TestClassSmall.class.getName());
```

Remove a Class

`ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName()).remove();`

For modifying fields we first need to get the class object, then we can add attributes:

```
ZooClass s1 = ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName());

//private int myInt;
s1.addField("myInt", Integer.TYPE);

//private long myLong;
s1.getField("_long").rename("myLong");

//private String myString;
s1.addField("myString", String.class);

//private int[] myInts;
s1.addField("myInts", Integer[].class);

//private Object refO;
s1.addField("refO", Object.class);

//private TestClassTiny refP;
s1.addField("refP", TestClassTiny.class);
```
Remove field:

`s1.getField("_int").remove();`

Rename field:
		
`s1.getField("_int").rename("myInt");`

Finally we need to commit the changes:

`pm.currentTransaction().commit();`

Field type and super classes: Changing the type of a field (for example `int` to `long`) or changing the super-class of a class is not directly possible. Instead you would need to create a new field or class, then use data evolution (next section) to migrate data to the new field or class, then remove the old field or class and finally rename the new field or class to match the name of the field or class whose type or super class needed to be changed.

### Data Evolution Examples ###

The data evolution API allows creating or removing objects from the database even if there is no matching Java class in the application. It also allows reading and writing field values of any object in the database. All access to the objects works via object handles, called `ZooHandle`. We can get object handles via the OID (Object ID) or via the class schema.

This example shows how to read and write the value of a field of an object with a known OID:

```
ZooHandle hdl = ZooJdoHelper.schema(pm).getHandle(oid1);
//generic 'get'
int myInt1 = (int) hdl.getValue("myIntegerField"));
//typed 'get'
int myInt2 = hdl.getAttrInt("myIntegerField"));
//write
hdl.setValue("myIntegerField", 42);
```

We can also follow references:

```
//Get OID of referenced Object
long myOID = hdl.getAttrRefOID("myReference"));
//Get Handle of referenced object
ZooHandle myHandle = hdl.getAttrRefHandle("myReference"));
```

We can also process all objects of a class (including subclasses, if desired): 

```
ZooClass s1 = ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName());
Iterator<ZooHandle> iter = s1.getHandleIterator(true);
```

Btw, the OIDs used by the Schema/Data API are the same that can use in the JDO API, the only difference is that JDO returns the type `Object`, which we need to cast to Long/long before using it in the Schema API:

`long oid = (Long) JDOHelper.getObjectId(anyPersistentObject);`

To load an object via it's OID in JDO:

`Object o = pm.getObjectById(oid);`

The API should be mostly selfexplanatory. If you have questions or suggestions please let as know, we will add it to the wiki.