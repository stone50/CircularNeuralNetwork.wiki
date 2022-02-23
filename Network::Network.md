```
(1) Network Network();
(2) Network Network(const Network& other);
(3) Network Network(const unsigned int input_node_count, const unsigned int middle_node_count, const unsigned int output_node_count);
```
## Description
(1) Constructs a Network with 0 input nodes, 0 middle nodes, and 0 output nodes.

(2) Constructs a Network that has the same contents as the given Network. Constructs an empty Network if _other_ is thinking.

(3) Constructs a Network with _input_node_count_ input nodes, _middle_node_count_ middle nodes, and _output_node_count_ output nodes. All values are initialized to 0.

## Parameters
(2) other - A Network object whose contents will be copied.

(3) input_node_count - The number of input nodes to initialize.

middle_node_count - The number of middle nodes to initialize.

output_node_count - The number of output nodes to initialize.

## Return Value
**Type: N/A**

none

## Example
```
#include <CNeuralNet.h>

int main () {
  Network first_net = Network();            // constructs an empty Network object and stores it in first_net
  Network second_net = Network(first_net);  // constructs a Network object with the same contents as first_net and stores it in second_net
  Network third_net = Network(3, 10, 3);    // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes and stores it in third_net
  return 0;
}
```