### Queries

**Indexing**

Queries work best with indexes, which can be created with
    
    ZooClass s = ZooJdoHelper.schema(pm).getClass(cls);
    s.getField(fieldName).createIndex(isUnique);

ZooDB supports indexes queries on `String` fields for `startsWith(...)` and `matches(...)`. 
For queries on `String` fields via `matches(...)`, note that ZooDB simply takes the sub-string up until the first regex-character and uses it as a `startsWith(...)` query. For example `matches("Alice.*")` results in the same index usage as `startsWith("Alice")`, the actual regex filter is later applied in memory. A filter such as `".*lice"` result in a full scan.

**Caching**

Queries are generally faster when ignoring objects in the client cache:
    
    query.setIgnoreCache(true);

or for all queries:

    pm.setIgnoreCache(true);



**Query Parameters**

Using parameters in queries can improve performance if queries are frequently reused. Parameters are best declared via `Query.declareParameters(..)`. 
Declaration via the `parameters` keyword in a query may be a bit slower to compile. Especially implicit parameters via `:parameterName` should best be avoided because their type can sometimes not be determined during compile time.


### Commit()
Commit can be sped up by retaining the values (to reduce memory consumption they are normally 'hollowed', which takes time):

    pm.currentTransaction().setRetainValues(true);

