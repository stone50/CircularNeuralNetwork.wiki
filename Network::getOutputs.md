```
float* getOutputs();
```
## Description
Gets the current values of the output nodes of the current Network object.

## Parameters
none

## Return Value
**Type: float***

the current values of the output nodes

## Example
```
#include <CNeuralNet.h>

using namespace std;

int main () {
  Network local_net;
  Network::load("Local Network.txt", local_net);  // loads a Network object from a file named "Local Network.txt" located in the current directory and stores it in local_net
  cout << local_net.getOutputs()[0] << endl;      // prints the output at index 0 of local_net to the console
  return 0;
}
```