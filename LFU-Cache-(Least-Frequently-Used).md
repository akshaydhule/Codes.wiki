## Implementation of data structure for Least Frequently Used (LFU) cache supporting get and set operation.

get(key) - Gets the value (will always be positive) of the key if the key exists in the cache, otherwise return -1.
set(key, value) - Sets or inserts the value if the key is not already present. When the cache reaches its capacity, it invalidates the least frequently used item before inserting a new item. For the purpose of this problem, when there is a tie (i.e., two or more keys that have the same frequency), the least recently used key gets evicted.

### Design: 
* Doubly Linked list Node (Lnode) - stores value of the key and pointer to previous and next node.
* Doubly Linked list Node (node) - stores 
** frequency, 
** DLL of all keys having same frequency, 
** Hashmap - maintains mapping of key and pointer to corresponding Lnode in DLL.
