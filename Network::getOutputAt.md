```
getOutputAt(int index);
```
## Description
Gets the current value of the output node at index _index_ of the current Network object.

## Parameters
index - The index of the output node to get the current value from.

## Return Value
**Type: float**

the current value of the output node at index _index_

## Example
```
#include <iostream>
#include <CNeuralNet.h>

using namespace std;

int main () {
  Network local_net = Network::load("Local Network.txt");  // loads a Network object from a file named "Local Network.txt" located in the current directory and stores it in local_net
  cout << local_net.getOutputAt(0) << endl;                // prints the output at index 0 of local_net to the console
  return 0;
}
```