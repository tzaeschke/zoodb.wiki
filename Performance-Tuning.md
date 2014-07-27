### Queries

Queries work best with indexes, which can be created with
    
    ZooClass s = ZooJdoHelper.schema(pm).getClass(cls);
    s.getField(fieldName).createIndex(isUnique);

Queries are generally faster when ignoring objects in the client cache:
    
    query.setIgnoreCache(true);

or for all queries:

    pm.setIgnoreCache(true);



### Commit()
Commit can be sped up by retaining the values (they are normally 'hollowed', which takes time,  to reduce memory consumption):

    pm.currentTransaction().setRetainValues(retainValues);

