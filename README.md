You can compile the source code and run the examples in the following way:

cd cmake-build-debug
cmake ..
make
./treap

You will need cmake version 3.9 (if you have an older one, just edit the first
row of the CMakeLists.txt file) and C++ 11.

A treap is a data structure that has a form of a self-balanced BST (Binary
Search Tree) and therefore it is suitable for storing ordered data in a more
effective way than a standard BST.

Every node contains a priority number (randomly generated), key (must be unique)
and optionally a value that the key represents. Nodes in a treap follow the
heap-ordering property considering the priority number of the node, that is: the
priority of any non-leaf node is greater or equal to the priority of its
descendants. If we take into consideration only the keys, nodes in the treap
follow the order of a standard binary search tree, that means that the value of
the key of the left descendant is lower than the value of the key of the current
node and the value of the key of the right descendant is higher than the value
of the key of the current node. The word treap is a blend of the words tree and
heap.

The fact that the priorities are generated randomly ensures that with high
probability the height of the treap is proportional to the logarithm of the
number of its nodes n and therefore; the standard search, insert and delete
operations have logarithmic time complexity with high probability as well.
