```
bool mutate(const float scale);
```
## Description
Adjusts all weights and biases in the current Network object by a random floating-point number between -_scale_ and _scale_. Weights and biases will never fall outside the range -1 to 1.

## Parameters
scale - The amount to adjust all weights and biases by.

## Return Value
**Type: bool**

`false` if the Network object is thinking, otherwise `true`

## Example
```
#include <CNeuralNet.h>

int main () {
  Network local_net;
  Network::load("Local Network.txt", local_net);  // loads a Network object from a file named "Local Network.txt" located in the current directory and stores it in local_net
  local_net.mutate(0.1)                           // adjusts all weights and biases of local_net by a random floating-point number between -0.1 and 0.1
  return 0;
}
```