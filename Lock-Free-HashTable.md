# Welcome to the c-service-interface wiki!

## LockFreeHashTable
#### Lock Free hashtable, The faster travese for read, free and writeable
#### For single/multithreading purposes.

##### It is implemented under atomic design

### API
```c
int csif_LF_init(csif_LFHashTable *lf_hashtable, size_t max_size);
int csif_LF_put(csif_LFHashTable *lf_hashtable, LFKey key, void *value);
void *csif_LF_pop(csif_LFHashTable *lf_hashtable, LFKey key);
void *csif_LF_get(csif_LFHashTable *lf_hashtable, LFKey key);
void csif_LF_destroy(csif_LFHashTable *lf_hashtable);
```

### Sample Usage:-

```c
 csif_LF_init(&thread_table, workers + 10);
```