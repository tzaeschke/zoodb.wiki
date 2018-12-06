Schema/Data Evolution allows modifying the class schema (fields/classes/...) of stored classes and objects. There are two main areas to consider: Schema evolution (changing class/field structure such as names and types) and Data evolution (initializing new fields, changing field values, ...).

**Please be aware that the Schema/Data evolution functionality in ZooDB is not fully developed**. 
_Schema evolution (add/remove/rename) on classes and fields should all work. Data evolution operations are currently limited to Fields operations should always work for primitive fields, arrays and references to persistent objects. Fields with References Simple operations should work (add/remove/rename classes and fields of type primitive, array or references to other persistent objects), but data evolution on more complex types (Lists, SCOs, ...) is currently not supported._

Also: Things should either work or throw an `UnsupportedOperationException`. If an operation executes, but the result is unexpected/wrong, please consider filing an Issue/Ticket.

###Examples### 

In order to evolve the schema/data we first have to open a transaction, just as we do for normal database access:

`pm.currentTransaction().begin();`

Adding a class (by default not necessary because new classes are added automatically by ZooDB):

		ZooJdoHelper.schema(pm).addClass(TestClassTiny.class);
	
Rename a class:

ZooClass s1 = ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName());
s1.rename(TestClassSmall.class.getName());

Remove a Class

For modifying fields we first need to get the class:
	
		ZooClass s1 = ZooJdoHelper.schema(pm).getClass(TestClassTiny.class.getName());
		s1.rename(TestClassSmall.class.getName());
//		private int myInt;
//		private long myLong;
//		private String myString;
//		private int[] myInts;
//		private Object refO;
//		private TestClassTiny refP;

		s1.getField("_int").remove();
		s1.addField("myInt", Integer.TYPE);
		s1.getField("_long").rename("myLong");
		s1.addField("myString", String.class);
		s1.addField("myInts", Integer[].class);
		s1.addField("refO", Object.class);
		ZooJdoHelper.schema(pm).addClass(TestClassTiny.class);
		//Omit one field to trigger error
		//s1.addField("refP", TestClassTiny.class);
		
		pm.currentTransaction().commit();


ZooDB