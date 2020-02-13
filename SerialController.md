### SerialController.hpp
This library is used to handle sending outgoing serial data, via `SerialMessenger.h`, and parsing incoming serial data, via `SerialParser.h`. It serves as a link between [stele](https://github.com/scimusmn/stele) and exhibit-specific apps by sending and receiving [JSON](https://json.org/) messages from [stele](https://github.com/scimusmn/stele).

If you need/choose to use this library in your app, make sure to run the `manager.setup()` function before any other setup function to ensure anything dependent on `SerialManager.h` is available.

To setup a new `SerialController`, you need to pass in two parameters:

1. `long`, the serial [baud rate](https://en.wikipedia.org/wiki/Serial_port#Speed)
2. `void (*callback)(String, int)`, a callback function that accepts a `String` and an `int`.

#### Example
```
#include "Libraries/SerialController.hpp"

SerialController serialController;

long baudRate = 115200;

void setup() {

  serialController.setup(baudRate, [[](String message, int value) {
    onParse(message, value);
  });

}

void onParse(String message, int value) {
  // This runs when the Arduino receives serial data
  if (message == "specific-message" && value == 1)
    // Do something
  }
}

void loop() {
  serialController.update();
}
```

#### Serial Messaging
To send a serial message from the Arduino to the computer/stele, you can use the `sendMessage` function like this:
```
// Arduino sends
serialController.sendMessage("some-message-type", 99);

...

// Computer/stele receives
{some-message-type:99}

```

#### Serial Parsing
In this example code, data sent and received by the Arduino is formatted in a [JSON](https://json.org/)-style format. To start communication with the Arduino, send a "{" character, without the quotes.

All messages sent to the Arduino from the computer will be echoed back to the computer as verification that the message was correctly received.
