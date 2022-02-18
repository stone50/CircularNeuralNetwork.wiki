```
bool step();
```
## Description
Calculates the values of the nodes of the current Network object. A step consists of:
1. the input nodes send values to the middle nodes
2. the middle nodes send values to the other middle nodes and the output nodes
3. the middle nodes update their current values based on the values sent from the input nodes and from the other middle nodes
4. the output nodes update their current values based on the values sent from the middle nodes

Will immediately return if the network is thinking.

## Parameters
none

## Return Value
**Type: bool**

`false` if the Network object is already thinking, otherwise `true`

## Example
```
#include <CNeuralNet.h>

int main () {
  Network net = Network::createRandom(3, 10, 3);  // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  net.step()                                      // calculates the values of the nodes of net
  return 0;
}
```