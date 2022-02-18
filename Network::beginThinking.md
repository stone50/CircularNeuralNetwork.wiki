```
bool beginThinking();
```
## Description
Makes the current Network object start thinking. When a Network object thinks, it continuously calls step(). Call `endThinking()` to make the current Network object stop thinking. While a Network object is thinking, only calls to `endThinking()`, `sendInputs()`, and `getOutputs()` will do anything. All other functions will return `false` if called by a thinking Network.

**Note: This function is for multithreaded use only. Attempting to call this function without the use of multiple threads will result in an infinite loop or other unexpected behavior.**

## Parameters
none

## Return Value
**Type: bool**

`false` if the Network object is already thinking, otherwise `true`

## Example
```
#include <thread>
#include <Windows.h>
#include <CNeuralNet.h>

using namespace std;

int main() {
  Network net = Network::createRandom(3, 10, 3);        // constructs a Network object with 3 input nodes, 10 middle nodes, and 3 output nodes, and stores it in net
  thread thinking_thread([&]() {net.beginThinking()});  // creates a new thread called thinking_thread and makes net begin thinking on it
  
  for (int i = 0; i < 10; i++) {
    float inputs[] = { 3.14, 42, -2.7 };
    net.sendInputs(inputs);                             // sends a vector of inputs to net
    Sleep(10);
    cout << "Output: " << net.getOutputs()[0] << endl;  // prints the output at index 0 of net to the console
  }
  
  net.endThinking();                                    // makes net stop thinking
  thinking_thread.join();                               // waits for thinking_thread to join the current thread
    
  return 0;
}
```