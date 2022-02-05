```
createRandom(unsigned int input_node_count, unsigned int middle_node_count, unsigned int output_node_count);
```
## Description
Constructs a Network with _input_node_count_ input nodes, _middle_node_count_ middle nodes, and _output_node_count_ output nodes. Input nodes are initialized with values of 0 and weights of random floating-point numbers between -1 and 1. Middle nodes and output nodes are initialized with values and weights of random floating-point numbers between -1 and 1.

## Parameters
input_node_count - The number of input nodes to initialize.

middle_node_count - The number of middle nodes to initialize.

output_node_count - The number of output nodes to initialize.

## Return Value
**Type: Network**

the newly constructed Network object with the given number of input nodes, middle nodes, and output nodes

## Example
```
#include <Windows.h>
#include <CNeuralNet.h>

int main () {
  srand((unsigned int)time(NULL));
  Network net = Network::createRandom(3, 10, 3); // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  return 0;
}
```