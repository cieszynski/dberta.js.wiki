## dberta

* [open](dberta.open())
* [eq](dberta.keyrangefuncs#eq)
* [le](dberta.keyrangefuncs#le)
* [lt](dberta.keyrangefuncs#lt)
* [ge](dberta.keyrangefuncs#ge)
* [gt](dberta.keyrangefuncs#gt)
* [between](dberta.keyrangefuncs#between)
* [startsWith](dberta.keyrangefuncs#startsWith)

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
