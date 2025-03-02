# Step by Step guide to receive a signal, find the sequence and clone a Remote Control

I found that the main RC Switch library is hard for beginners, so I created this library so everyone can find the signals that their remotes send and replicate it and also I created this wiki page, It focuses on the essentials while keeping it easy to follow.

## Why Use Raw Sequence Transmission?

The `rc-switch` library supports many common RF protocols out of the box. However, some remotes use custom or non-standard protocols that aren't supported by the library. By using the `sendRaw` function, you can directly specify the timing of high and low pulses to replicate these signals.

---

## How It Works

The `sendRaw` function allows you to transmit a sequence of pulse durations (in microseconds). Each pair of values in the sequence represents:
1. The duration of a **high pulse** (transmitter ON).
2. The duration of a **low pulse** (transmitter OFF).

For example, the sequence `[1000, 500, 2000, 500]` means:
- Transmit a high pulse for 1000 µs.
- Transmit a low pulse for 500 µs.
- Transmit a high pulse for 2000 µs.
- Transmit a low pulse for 500 µs.

---
Here's step by step guide of how to find your signal and replicate your RC Switches:

## Step 1: How to Make a 433MHz Antenna

This guide explains how to build a simple yet effective 433MHz antenna to improve the range and performance of your 433MHz transmitters and receivers. This antenna is ideal for home automation, remote controls, and other wireless projects. This simple antenna can significantly improve the range of your 433MHz devices.

---

### Materials Needed

1. **Black installation wire or anything with the same diameter**:
   - Diameter: 2.5mm (0.1 inches).
   - Length: ~5cm (2 inches) not too much important but it should be easy to handle.

2. **Insulated wire (you can also use coated wires)**:
   - Diameter: 0.6mm (0.023 inches).
   - Length: ~25cm (10 inches).

3. **Tools**:
   - Wire cutters, pliers, ruler, marker, and a flat surface.

---

### Step-by-Step Instructions

1. **Mark Measurements**:
   - On a flat surface, draw two lines: 1.7cm (0.67 inches) and 5.3cm (2.1 inches).
<img width="214" alt="Screenshot 2025-03-02 at 16 57 40" src="https://github.com/user-attachments/assets/947e06e0-cbc1-4ab2-9252-d8bd38d4b35e" />

2. **Bend the Insulated Wire**:
   - Bend the insulated wire at a 90-degree angle, 2cm (0.79 inches) from one end.

3. **Create the Coil**:
   - Place the bent section of the insulated wire in line with the installation wire then wind the insulated wire around the installation wire to make **16 turns**. Ensure the coils are tight and evenly spaced.
<img width="141" alt="Screenshot 2025-03-02 at 16 58 14" src="https://github.com/user-attachments/assets/aa4bb99e-d71a-4279-9f0b-698e850c88e4" />

4. **Bend the Remaining Wire**:
   - Bend the remaining wire at a 90-degree angle, aligning it with the installation wire.

5. **Adjust the Coil**:
   - Gently twist the coils to lift them slightly off the installation wire.

6. **Cut the Wires**:
   - Cut the short wire to 1.7cm (0.67 inches) and the long wire to 5.3cm (2.1 inches).
<img width="432" alt="Screenshot 2025-03-02 at 16 59 57" src="https://github.com/user-attachments/assets/c4310963-f8cc-4d68-aa72-eb9a31bb8288" />
<img width="500" alt="Screenshot 2025-03-02 at 17 00 35" src="https://github.com/user-attachments/assets/4987050e-b26c-419b-abb7-bd226a4481f0" />

7. **Optional Angled Mounting**:
   - Bend a small section of the short wire for angled mounting (optional).

8. **Round the End**:
    - Round the end of the long wire to remove sharp points.
<img width="540" alt="Screenshot 2025-03-02 at 16 56 35" src="https://github.com/user-attachments/assets/95706868-52c2-4c49-a82b-11de91f30b01" />

---

### Antenna Design

- **Coil Inductance**: ~0.22023 μH.
- **Wire Lengths**: 1.7cm (short) and 5.3cm (long) for optimal 433MHz performance.

---

### Testing and Installation

1. **Testing**:
   - Connect the antenna to your 433MHz device and test the range in an open area.

2. **Installation**:
   - Mount the antenna vertically and keep it away from metal objects or interference.

---




## Using the `sendRaw` Function

### Step 1: Define Your Raw Sequence
First, define the raw sequence as an array of unsigned integers. Each value represents the duration of a pulse in microseconds. For example:

```cpp
unsigned int sequence[] = {
    19320, 1040, 464, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 4828, 988, 464, 988, 472, 500, 948, 504, 952, 988, 468, 988, 464, 504, 952, 988, 464, 988, 468, 504, 952, 500, 952, 988, 468, 988, 468, 984, 468, 988, 468, 984, 472, 984, 468, 984, 472, 500, 952, 988, 468, 984, 472, 500, 952, 984, 472, 500, 952, 500, 956, 984, 468, 500, 956, 984, 472, 500, 952, 984, 472, 984, 468, 500, 956, 500, 956, 984, 468, 988, 468, 984, 472, 500, 956, 496, 956, 500, 956, 984, 472, 980, 472, 500, 956, 500, 952, 988, 468, 984, 472, 984, 472, 984, 468, 984, 472, 500, 956, 496, 956, 988, 468, 500, 956, 500, 952, 984, 472, 984, 472, 984, 472, 980, 472, 984, 472, 984, 472, 984, 472, 980, 472, 496, 960, 980, 472, 984, 472, 980, 476, 496
};
```

### Step 2: Calculate the Sequence Length
Calculate the length of the sequence using the `sizeof` function:

```cpp
int sequenceLength = sizeof(sequence) / sizeof(sequence[0]);
```

### Step 3: Transmit the Sequence
Use the `sendRaw` function to transmit the sequence. The function takes three arguments:
1. The sequence array.
2. The length of the sequence.
3. The number of times to repeat the sequence.

For example:

```cpp
TSwitch.sendRaw(sequence, sequenceLength, 2); // Transmit the sequence twice
```

---

## Example Code

Here’s a complete example that demonstrates how to use the `sendRaw` function:

```cpp
#include <RCSwitch.h>

RCSwitch RSwitch = RCSwitch(); // Receiver
RCSwitch TSwitch = RCSwitch(); // Transmitter

// Define your raw sequence
unsigned int sequence[] = {
    19320, 1040, 464, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 4828, 988, 464, 988, 472, 500, 948, 504, 952, 988, 468, 988, 464, 504, 952, 988, 464, 988, 468, 504, 952, 500, 952, 988, 468, 988, 468, 984, 468, 988, 468, 984, 472, 984, 468, 984, 472, 500, 952, 988, 468, 984, 472, 500, 952, 984, 472, 500, 952, 500, 956, 984, 468, 500, 956, 984, 472, 500, 952, 984, 472, 984, 468, 500, 956, 500, 956, 984, 468, 988, 468, 984, 472, 500, 956, 496, 956, 500, 956, 984, 472, 980, 472, 500, 956, 500, 952, 988, 468, 984, 472, 984, 472, 984, 468, 984, 472, 500, 956, 496, 956, 988, 468, 500, 956, 500, 952, 984, 472, 984, 472, 984, 472, 980, 472, 984, 472, 984, 472, 984, 472, 980, 472, 496, 960, 980, 472, 984, 472, 980, 476, 496
};

// Calculate the length of the sequence
int sequenceLength = sizeof(sequence) / sizeof(sequence[0]);

void setup() {
    Serial.begin(9600);
    RSwitch.enableReceive(0);  // Receiver on interrupt 0 => that is pin #2
    TSwitch.enableTransmit(12); // Transmitter on pin 12

    pinMode(7, OUTPUT);
    digitalWrite(7, HIGH);
}

void loop() {
    if (RSwitch.available()) {
        Serial.print("Received ");
        Serial.println(RSwitch.getReceivedValue());

        if (RSwitch.getReceivedValue() == 1942581494) {
            digitalWrite(7, LOW);
            Serial.println("Sending raw sequence...");
            TSwitch.sendRaw(sequence, sequenceLength, 2); // Transmit the sequence twice
            Serial.println("Sequence sent");
            digitalWrite(7, HIGH);
        }

        RSwitch.resetAvailable();
    }
}
```

---

```cpp
#include <RCSwitch.h>

RCSwitch mySwitch = RCSwitch();

void setup() {
    // Set the transmitter pin (e.g., pin 10)
    mySwitch.enableTransmit(10);

    // Define your raw sequence
    unsigned int sequence[] = {
        19320, 1040, 464, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 464, 504, 468, 504, 464, 504, 468, 500, 468, 504, 4828, 988, 464, 988, 472, 500, 948, 504, 952, 988, 468, 988, 464, 504, 952, 988, 464, 988, 468, 504, 952, 500, 952, 988, 468, 988, 468, 984, 468, 988, 468, 984, 472, 984, 468, 984, 472, 500, 952, 988, 468, 984, 472, 500, 952, 984, 472, 500, 952, 500, 956, 984, 468, 500, 956, 984, 472, 500, 952, 984, 472, 984, 468, 500, 956, 500, 956, 984, 468, 988, 468, 984, 472, 500, 956, 496, 956, 500, 956, 984, 472, 980, 472, 500, 956, 500, 952, 988, 468, 984, 472, 984, 472, 984, 468, 984, 472, 500, 956, 496, 956, 988, 468, 500, 956, 500, 952, 984, 472, 984, 472, 984, 472, 980, 472, 984, 472, 984, 472, 984, 472, 980, 472, 496, 960, 980, 472, 984, 472, 980, 476, 496
    };

    // Calculate the length of the sequence
    int sequenceLength = sizeof(sequence) / sizeof(sequence[0]);

    // Send the raw sequence (repeat 10 times)
    mySwitch.sendRaw(sequence, sequenceLength, 10);
}

void loop() {
    // Your loop code here
}
```
## Troubleshooting

### No Signal Received
- Ensure the receiver and transmitter pins are correctly connected.
- Verify that the receiver is enabled (`RSwitch.enableReceive(0)`).
- Check for interference or noise on the receiver pin.

### Signal Not Transmitted
- Ensure the transmitter pin is correctly connected.
- Verify that the sequence length and timing are correct.
- Use an oscilloscope or RF receiver to debug the transmitted signal.

---

## Conclusion

The `sendRaw` function provides a powerful way to transmit custom RF signals using the `rc-switch` library. By defining your own pulse sequences, you can replicate signals from virtually any remote, even if it uses a non-standard protocol.

For more information, refer to the [rc-switch documentation](https://github.com/sui77/rc-switch).

---

This wiki page provides a clear and concise guide for users to understand and use the `sendRaw` function. Let me know if you need further adjustments!