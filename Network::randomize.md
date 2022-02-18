```
bool randomize();
```
## Description
Sets all values, weights, and biases within the current Network object to random floating-point numbers between -1 and 1.

## Parameters
none

## Return Value
**Type: bool**

`false` if the Network object is thinking, otherwise `true`

## Example
```
#include <CNeuralNet.h>

int main () {
  Network net;
  Network::load("Local Network.txt", net);  // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  net.randomize();                          // randomizes all values within net
  return 0;
}
```