```
bool save(const char* filename);
```
## Description
Writes the current Network object to the file _filename_.

## Parameters
filename - The file name or file path to save the Network to.

## Return Value
**Type: bool**

`false` if the Network object is already thinking, otherwise `true`

## Example
```
#include <CNeuralNet.h>

int main () {
  Network net = Network::createRandom(3, 10, 3);                     // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  net.save("Local Network.txt");                                     // writes net to a file named "Local Network.txt" located in the current directory
  net.save("C:\\Users\\Lorem Ipsum\\Desktop\\Desktop Network.txt");  // writes net to a file named "Desktop Network.txt" located on the user's desktop
  return 0;
}
```