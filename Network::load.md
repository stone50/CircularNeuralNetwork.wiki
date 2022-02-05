```
load(std::string filename);
```
## Description
Loads a Network object from the file _filename_.

## Parameters
filename - The file name or file path to load the Network from.

## Return Value
**Type: Network**

the Network object loaded from _filename_

## Example
```
#include <CNeuralNet.h>

int main () {
  Network local_net = Network::load("Local Network.txt");                                       // loads a Network object from a file named "Local Network.txt" located in the current directory and stores it in local_net
  Network desktop_net = Network::load("C:\\Users\\Lorem Ipsum\\Desktop\\Desktop Network.txt");  // loads a Network object from a file named "Desktop Network.txt" located on the user's desktop and stores it in desktop_net
  return 0;
}
```