```
bool load(const char* filename, Network& net);
```
## Description
Loads a Network object from the file _filename_ to _net_.

## Parameters
filename - The file name or file path to load the Network from.
net - A reference to the Network object to store the loaded Network.

## Return Value
**Type: bool**

`false` if the Network object is thinking or the loading operation failed, otherwise `true`

## Example
```
#include <CNeuralNet.h>

int main () {
  Network local_net;
  Network::load("Local Network.txt", local_net);                                       // loads a Network object from a file named "Local Network.txt" located in the current directory and stores it in local_net
  Network desktop_net;
  Network::load("C:\\Users\\Lorem Ipsum\\Desktop\\Desktop Network.txt", desktop_net);  // loads a Network object from a file named "Desktop Network.txt" located on the user's desktop and stores it in desktop_net
  return 0;
}
```