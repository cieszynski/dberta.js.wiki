## dberta

* [open](dberta.open())
* eq(z)
* le(y)
* lt(y)
* ge(x)
* gt(x)
* between(x, y, bx, by)
* startsWith(s)

***
## db

* write(...args)
* read(...args)
* close() 
* delete()
* objectStoreNames
* version
* name

***

## transaction

* commit()
* abort()

***

## transaction.STORE

* add(obj, key) 
* count(keyOrKeyRange) 
* delete(keyOrKeyRange)
* get(keyOrKeyRange)
* getKey(keyOrKeyRange)
* getAll(keyRange, limit)
* getAllKeys(keyRange, limit)
* put(obj, key)
* where(indexName, keyRange, limit = 0, direction = 'next') 
* queryAnd(...args)
* updateAnd(...args)
* deleteAnd(...args)
* queryOr(...args)
* updateOr(...args)
* deleteOr(...args)
* ignoreCase(indexName, str, startsWith = false)
