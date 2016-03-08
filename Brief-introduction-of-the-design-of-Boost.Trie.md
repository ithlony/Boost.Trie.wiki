Like many other containers, Boost.Trie can be adapted to a generic key-value container, providing insert, erase and search elementary operations. Taking advantage of trie's special structure, the container supports searching, counting and erasing keys with a given common prefix, saves memory space by storing common prefixes of keys only once, and optimizes performance to insert and search in linear-time complexity.

My implementation of the trie container, Boost.Trie, is a generic-oriented container, like other generic containers, it can take any type as the key type, as well as the value type. As people may know, trie was invented to be used for storing and searching strings efficiently, so the adaption to generic container would make Boost.Trie slower than people's expectation on it just like what other generic container do when comparing to their theoretical counterparts. Everything has two blades, the extra cost is worthwhile.

## Implementation

Boost.Trie is comprised of two kinds of nodes: 
### trie_node
It is the node as that in ordinary trie, we one by one use each element in a key to travel down the trie from the root node to its child node, and to its grandchild until the node which represents the last element of the key--that mean we find the key in trie, or until we could not find a node that represents the next element.
In order to make it generic, an inner generic key-value container is needed in trie_node to maintain the relationship between a trie_node and its children nodes, Boost.Trie uses <code>std::map</code>, which also helps sorting the children.
To make the <code>begin()</code>, <code>end()</code>, <code>rbegin()</code>, <code>rend()</code> functions run in constant time, two members named 'leftmost_value_node' and 'right_most_value_node' are placed in each node, so that we can quickly and conveniently maintain the members after each time we modified the nodes of the trie. That not only benefits such functions like <code>begin()</code> and<code>end()<code>, but also helps to return a range of iterators under a common prefix efficiently. 

### value_node 
It actually stores values that are mapped by a certain key. If a key-value pair is in a trie, the last <code>trie_node</code> reached by the key contains a <code>value_node</code> storing the value. In order to store multi- values, the <code>value_node</code> has two members named 'pred' and 'next', which make the values mapped to a same key form a list.

On the above design, it will take too much time in iteration, so I added two additional members to link all the trie_nodes which contain <code>value_node</code>s to a list, that hugely optimize the performance of iteration.

### trie_iterator
The <code>trie_iterator</code> provides the capability of iteration all the value_nodes in trie in certain order(I use less<> as default) of the keys.
It also uses iterators similar to other STL containers, except that because the whole sequence of key is stored along the path from the root to the node of the iterator, we could not get key by just deferencing the iterator, instead, a function named <code>get_key()</code> is used for the sake of it.
And as the optimization described above, the time complexity of self increment is O(1), which is better than other ordered key-value containers like <code>std::map</code>.
The end of the iterator is the node of trie's root.

### Containers
Boost.Trie includes a base data structure <code>boost::trie</code>, and four encapsulated associated containers:
**trie_set** uses <code>boost::noncopyable</code> as its <code>value_type</code>, and restricts the number of <code>value_node</code>s on each <code>trie_node</code> to one.
**trie_map** restricts the number of <code>value_node</code>s on each <code>trie_node</code> to one.
**trie_multiset** also uses <code>boost::noncopyable</code> as its <code>value_type</code>, but it has no restriction on the number of <code>value_node</code>s.
**trie_multimap** is a version of trie_map without the restriction on the number of <code>value_node</code>s.



