```
randomize();
```
## Description
Sets all values, weights, and biases within the current Network object to random floating-point numbers between -1 and 1.

## Parameters
none

## Return Value
**Type: void**

none

## Example
```
#include <Windows.h>
#include <CNeuralNet.h>

int main () {
  srand((unsigned int)time(NULL));
  Network net = Network::load("Local Network.txt");  // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  net.randomize();                                   // randomizes all values within net
  return 0;
}
```