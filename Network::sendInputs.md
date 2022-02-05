```
sendInputs(float inputs[]);
```
## Description
Sets the current values of the input nodes of the current Network object to the values in _inputs_.

## Parameters
inputs - array of inputs to send to the current Network object

## Return Value
**Type: void**

none

## Example
```
#include <iostream>
#include <thread>
#include <Windows.h>
#include <CNeuralNet.h>

using namespace std;

int main() {
  Network net = Network::createRandom(3, 10, 3);  // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  float inputs[] = { 25.7, 10.52134, -0.004 };
  net.sendInputs(inputs);                         // sends inputs to net
  return 0;
}
```