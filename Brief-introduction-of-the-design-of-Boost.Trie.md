Trie can be adapted to a generic key-value container like many other containers, providing the elementary operations such as insertion, searching, erasion to the users. Taking the advantage of trie's special structure, the container supports searching, counting and erasing keys with a given common prefix of the keys, saves memory space by storing common prefixes of keys only once, optimizes the performance to insert and search to linear-time complexity.

My implementation of the trie container, Boost.Trie, is a generic oriented container, like other generic containers, it can take any type as key type, as well as value type. As people may know, trie was invented to be used for storing and searching strings efficiently, so the adaption to generic container would make Boost.Trie slower than people's expectation on it just like what other generic container do when comparing to their theoretical counterparts. Everything has two blades, the extra cost is worthwhile.

## Implementation

Boost.Trie comprises of two kinds of nodes: 
### Trie_node, 
which is the node as that in ordinary trie, we one by one use each element in a key to travel down the trie from root node to its child node, and to its grandchild... till the node which represents the last element of the key - that mean we find the key in trie, or till we could not find a node that represents the next element.
In order to make it generic, an inner generic key-value container is need in trie_node for maintaining the relationship between a trie_node and its children nodes, I use std::map here, which could also help sort the children.
To make the begin(), end(), rbegin(), rend() function run in constant time, two members named 'leftmost_value_node' and 'right_most_value_node' are put in each node, so that we can quickly and conveniently maintaining the members after each time we modified the nodes of trie. And that not only benefits such functions like begin(), end(), but also helps return a range of iterators under a common prefix efficiently. 

### Value_node, 
which actually stores values that mapped by a certain key. If a key-value pair is in trie, the last trie_node reached by key contains a value_node storing the value. In order to store multi values, the value_node has two members name 'pred' and 'next', which make the values mapped to a same key form a list.

On the above design, it will take too much time in iteration, so I added two additional members to link all the trie_nodes which contain value_nodes to a list, that hugely optimize the performance of iteration.

### Trie_iterator
The trie_iterator provides the capability of iteration all the value_nodes in trie in certain order(I use less<> as default) of the keys.
It also uses like the iterators of other stl containers, except that because the whole sequence of key is stored along the path from root to the node of iterator, we could not get key by just deferencing the iterator, instead, a function named get_key() is used for the sake of it.
And as the optimization described above, the time complexity of self increment is O(1), which is better than other ordered key-value containers like std::map.
The end of the iterator is the node of trie's root.

### Containers
Boost.Trie includes a base data structure boost::trie, and four encapsulaed associated containers:
**Trie_set** uses boost::noncopyable as value_type, and restricts the number of value_nodes on each trie_node to one.
**Trie_map** restricts the number of value_nodes on each trie_node to one.
**Trie_multiset** also uses boost::noncopyable as value_type, but it has not restriction on the number of value_nodes.
**Trie_multimap** is a non-value_node number restriction version of trie_map.



