```
Network();
Network(Network other);
```
## Description
Constructs a Network. If no parameters are passed, a Network will be constructed with 0 input nodes, 0 middle nodes, and 0 output nodes. If a Network is passed as a parameter, a Network will be constructed that has the same contents as the given Network.

## Parameters
other - A Network object whose contents will be copied.

## Return Value
**Type: Network**

the newly constructed Network object

## Example
```
#include <CNeuralNet.h>

int main () {
  Network first_net = Network();            // constructs an empty Network object and stores it in first_net
  Network second_net = Network(first_net);  // constructs a Network object with the same contents as first_net and stores it in second_net
  return 0;
}
```