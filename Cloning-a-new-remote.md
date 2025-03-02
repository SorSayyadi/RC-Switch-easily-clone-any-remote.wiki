# Step by Step guide to receive a signal, find the sequence and clone a Remote Control

I found that the main RC Switch library is hard for beginners, so I created this library so everyone can find the signals that their remotes send and replicate it and also I created this wiki page, It focuses on the essentials while keeping it easy to follow. This way you don't need to calculate pulse length or complicated ways of sending ones and zeros.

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

## Step 2: Finding the sequence of your remote control

To replicate the signals from your remote control, you first need to capture and analyze the timing sequences it sends. This process involves using a tool like **SimpleRcScanner** to capture the raw data and then analyzing it to identify the repeating pattern.

---

### Tools You’ll Need

1. **SimpleRcScanner**: A tool to capture raw timing sequences from your remote. Download it from [GitHub](https://github.com/SorSayyadi/RC-Switch-easily-clone-any-remote/blob/master/examples/SimpleRcScanner/SimpleRcScanner.ino).
2. **Arduino**: To run the SimpleRcScanner code and capture the data.
3. **Online Oscilloscope Tool**: Use [http://test.sui.li/oszi/](http://test.sui.li/oszi/) to visualize the captured sequences.

---

### Step-by-Step Guide

#### Step 1: Capture the Raw Data
1. **Upload SimpleRcScanner to Your Arduino**:
   - Replace the normal rc-switch with [this one](https://github.com/SorSayyadi/RC-Switch-easily-clone-any-remote)
   - Download the SimpleRcScanner code from [GitHub](https://github.com/SorSayyadi/RC-Switch-easily-clone-any-remote/blob/master/examples/SimpleRcScanner/SimpleRcScanner.ino) or use it from example menu in Arduino.
   - Upload it to your Arduino using the Arduino IDE.

2. **Connect Your Remote Receiver**:
   - Connect the data pin of your 433MHz receiver to the Arduino pin specified in the SimpleRcScanner code (usually pin 2).

3. **Open the Serial Monitor**:
   - Open the Arduino Serial Monitor (set to 9600 baud).
   - You’ll see a countdown: `5... 4... 3... 2... 1...`.

4. **Capture the Signal**:
   - When the countdown reaches **2**, press and **hold** the button on your remote that you want to sample.
   - Keep the button pressed until `Reset your Arduino to scan again...` appear in the Serial Monitor.
   - Repeat this process at least **3 times** for each button to ensure consistency.

5. **Save the Data**:
   - Copy the raw timing sequences from the Serial Monitor and paste them into a spreadsheet.
   - Label the sheet as **RAW DATA**.
<img width="1386" alt="Screenshot 2025-03-02 at 18 19 17" src="https://github.com/user-attachments/assets/d0a7823c-97d2-46bd-bcff-c55339fda9d7" />

---

#### Step 2: Analyze the Data
1. **Visualize the Sequences**:
   - Go to [http://test.sui.li/oszi/](http://test.sui.li/oszi/).
   - Paste the 3 samples for one button into the tool (remember to remove the last comma before pressing submit).
   - Three graphs will appear, showing the pulse timings.

2. **Check for Consistency**:
   - Compare the graphs to ensure they look similar.
   - If one graph looks odd (e.g., due to interference), discard that sample and capture a new one.

3. **Identify the Repeating Pattern**:
   - Look for a repeating sequence of pulses in the graphs.
   - Pay attention to the gap between repeats and the characteristics of the pulses around the gap.
   - Remember that most of the sequences start with a sync bit (a long silence among the sequence) so in most cases start of this sync bit is the place to copy your sequence until the next long bit.
<img width="1438" alt="Screenshot 2025-03-02 at 18 26 49" src="https://github.com/user-attachments/assets/f1d65b57-bc4b-4845-b68a-6ed767eb4d51" />

---

#### Step 3: Organize the Data
1. **Label the Sequences**:
   - In your spreadsheet, label each set of samples with the corresponding button name.
   - For example: `Button A - Sample 1`, `Button A - Sample 2`, etc.

2. **Extract the Main Sequence**:
   - Identify the main sequence that repeats in all samples.
   - This sequence will be used to replicate the remote’s signal.

---

#### Example of Captured Data
Here’s an example of what the raw data might look like in the Serial Monitor:

```
5... 4... 3... 2... 1... 
1200,544,832,384,1380,428,756,472,1324,476,740,476,1312,492,1320,508,692,524,704,516,1272,528,700,524,1268,536,1268,588,584,628,596,624,1176,620,604,620,1176,620,608,612,1184,612,612,612,1188,604,16964,648,584,624,592,620,592,620,596,616,1208,612,600,648,1144,668,552,620,1244,576,632,580,1232,588,624,592,1232,588,624,592,1228,592,620,608,620,580,1220,580,640,588,1196,604,620,604,1196,604,620,600,1192,604,1196,656,556,648,1176,636,584,624,600,620,1180,616,608,616,1188,608,616,608,1184,612,612,608,1188,612,1208,608,604,612,612,608,1188,612,616,604,1192,604,1224,596,612,604,616,604,1196,600,620,604,1192,604,624,600,1196,604,624,596,1196,604,16952,672,544,660,560,652,564,644,568,648,1172,644,572,640,1180,640,576,636,1184,636,580,632,1188,632,584,628,1192,628,588,624,1196,624,592,620,1200,620,592,620,1204,616,596,616,608,612,1188,612,608,612,1188,612,612,608,1188,608,616,608,1192,608,1212,604,608,608,1208,612,604,608,624,596,1196,604,620,600,1196,604,620,600,1200,600,624,600,1196,600,1216,604,616,596,624,600,1196,600,624,600,1196,600,1220,600,612,600,1224,600,612,600,1224,596,616,596,1224,596,620,596,1220,600,616,596,16748,672,540,664,556,652,564,644,576,640,1180,636,576,636,1188,632,580,632,1188,632,584,628,1196,624,588,624,1196,624,588,624,1200,620,592,620,608,612,1184,616,604,616,1180,616,608,616,1184,612,612,612,1184,612,1208,612,604,608,1212,608,608,604,616,608,1192,604,616,608,1192,604,620,604,1192,604,620,600,1196,604,1220,600,612,600,624,600,1192,604,624,600,1196,600,1220,600,612,600,1224,596,616,600,1220,600,616,596,1220,600,612,600,1220,600,612,600,16744,676,540,668,552,656,560,648,568,644,1176,644,572,640,1184,632,584,628,1192,628,584,628,1192,628,588,624,1196,624,592,620,1200,620,596,616,608,616,1180,616,608,612,1184,616,608,612,1188,612,612,608,1192,604,1212,608,608,608,1212,608,608,604,616,604,1196,604,616,604,1196,604,616,604,1192,608,620,600,1196,604,1216,604,608,604,620,604,1196,600,628,596,1200,600,1216,604,612,600,1216,604,612,600,1220,600,616,600,1220,600,612,600,1224,596,620,592,16744,676,540,664,556,652,564,644,572,644,1180,640,572,636,1184,636,580,632,1188,632,584,628,1196,624,588,624,1196,624,588,624,1200,620,592,620,604,616,1184,612,612,612,1184,612,612,612,1188,608,612,612,1184,612,1208,612,604,608,1216,604,608,604,620,604,1192,604,616,608,1192,604,624,600,1196,600,620,604,1196,600,1216,604,612,600,624,600,1196,604,620,600,1200,600,1220,600,612,600,1220,600,612,600,1220,600,612,600,1220,604,612,600,1220,600,612,600,
```

---

#### Step 4: Verify the Sequence
1. **Check for Repeats**:
   - Ensure the sequence repeats consistently across all samples.
   - Look for a clear pattern of high and low pulses.

2. **Identify the Gap**:
   - The gap between repeats is important. It helps distinguish the end of one sequence and the start of the next.

3. **Finalize the Sequence**:
   - Once you’ve identified the repeating pattern, note it down for use in your project.
you can just ask an AI like Chatgpt or deepseek to find the right pattern for you from the captured sequence.

**side note**:
you can just ask an AI like **Chatgpt** or **deepseek** to find the right pattern for you from the captured sequence.

---

#### Example of a Final Sequence
Here’s an example of a final sequence extracted from the raw data:

```
1200,544,832,384,1380,428,756,472,1324,476,740,476,1312,492,1320,508,692,524,704,516,1272,528,700,524,1268,536,1268,588,584,628,596,624,1176,620,604,620,1176,620,608,612,1184,612,612,612,1188,604
```

---

### Next Steps
Once you’ve captured and verified the sequence, you can use it with the `sendRaw` function in the modified `rc-switch` library to replicate the remote’s signal.

---

## Step 3: Using the `sendRaw` Function

### Step 1: Define Your Raw Sequence
First, define the raw sequence as an array of unsigned integers. Each value represents the duration of a pulse in microseconds. For example:
As you may imagine it's impossible to send the following sequence using normal rc-switch library.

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
mySwitch.sendRaw(sequence, sequenceLength, 2); // Transmit the sequence twice
```

---

## Example Code

Here’s a complete example that you can also find in my rc-switch version and it demonstrates how to use the `sendRaw` function:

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

    
}

void loop() {
    // Your loop code here
    // Send the raw sequence (repeat 10 times)
    mySwitch.sendRaw(sequence, sequenceLength, 10);
    delay(10000);
}
```
## Troubleshooting


### Signal Not Transmitted
- Ensure the transmitter pin is correctly connected.
- Verify that the sequence length and timing are correct.
- Use a RF receiver and plot the sequence as explained in step 2 of this guide and check if the transmitted signal is the same as the one you've captured earlier.
- Change `sendRaw` somehow that suits you, here is explanation of `sendRaw` function:

#### Understanding the `sendRaw` Function in the Library

The `sendRaw` function is a custom addition to the `rc-switch` library that allows you to transmit raw pulse sequences. This is particularly useful for replicating signals from remotes that use unsupported or proprietary protocols. Below is a detailed explanation of how the function works.

---

##### Function Signature

```cpp
void RCSwitch::sendRaw(unsigned int* sequence, int sequenceLength, int repeat);
```

###### Parameters:
1. **`sequence`**: A pointer to an array of unsigned integers representing the pulse timings (in microseconds).
2. **`sequenceLength`**: The number of elements in the `sequence` array.
3. **`repeat`**: The number of times to repeat the sequence.

---

##### How It Works

###### 1: Check Transmitter Pin
The function first checks if the transmitter pin is valid:

```cpp
if (this->nTransmitterPin == -1)
    return;
```

- If the transmitter pin is not set (`nTransmitterPin == -1`), the function exits immediately.

---

###### 2: Disable Receiver (Optional)
If the receiver is enabled, the function temporarily disables it to avoid interference during transmission:

```cpp
#if not defined( RCSwitchDisableReceiving )
  int nReceiverInterrupt_backup = nReceiverInterrupt;
  if (nReceiverInterrupt_backup != -1) {
    this->disableReceive();
  }
#endif
```

- **`nReceiverInterrupt_backup`**: Stores the current receiver interrupt state.
- **`disableReceive()`**: Disables the receiver to prevent it from processing signals during transmission.

---

###### 3: Transmit the Sequence
The function transmits the sequence by iterating through the `sequence` array:

```cpp
for (int i = 0; i < repeat; i++) {
    for (int j = 0; j < sequenceLength; j++) {
        // Disable interrupts for accurate timing
        noInterrupts();
        digitalWrite(this->nTransmitterPin, LOW);
        delayMicroseconds(sequence[j]);
        digitalWrite(this->nTransmitterPin, HIGH);
        interrupts();

        // Delay for the low pulse
        delayMicroseconds(sequence[j + 1]);

        j++; // Skip the next element (low pulse duration)
    }
}
```

**note:** If your captured sequence is opposite to the one that you're sending using `sendRaw` Function swap 'HIGH's with 'LOW's in `sendRaw` in rc-switch library. 

- **`noInterrupts()`**: Disables interrupts to ensure accurate timing during pulse transmission.
- **`digitalWrite(this->nTransmitterPin, LOW)`**: Sets the transmitter pin to LOW (OFF).
- **`delayMicroseconds(sequence[j])`**: Delays for the duration of the high pulse.
- **`digitalWrite(this->nTransmitterPin, HIGH)`**: Sets the transmitter pin to HIGH (ON).
- **`interrupts()`**: Re-enables interrupts after the pulse is transmitted.
- **`delayMicroseconds(sequence[j + 1])`**: Delays for the duration of the low pulse.
- **`j++`**: Skips the next element in the sequence since it represents the low pulse duration.

---

######  4: Disable Transmitter
After transmitting the sequence, the transmitter is disabled to ensure it’s in a known state:

```cpp
digitalWrite(this->nTransmitterPin, LOW);
```

- This step is particularly important for inverted protocols where the transmitter needs to be turned off after transmission.

---

###### 5: Re-enable Receiver (Optional)
If the receiver was disabled earlier, it is re-enabled:

```cpp
#if not defined( RCSwitchDisableReceiving )
  if (nReceiverInterrupt_backup != -1) {
    this->enableReceive(nReceiverInterrupt_backup);
  }
#endif
```

- **`enableReceive(nReceiverInterrupt_backup)`**: Re-enables the receiver using the previously stored interrupt state.

---

##### Key Features of `sendRaw`

1. **Flexibility**:
   - The function allows you to transmit any custom sequence of pulses, making it ideal for unsupported protocols.

2. **Precision**:
   - Interrupts are disabled during pulse transmission to ensure accurate timing.

3. **Repeatability**:
   - The sequence can be repeated multiple times (`repeat` parameter) to ensure reliable transmission.

4. **Receiver Handling**:
   - The receiver is temporarily disabled during transmission to avoid interference.

---

## Conclusion

The `sendRaw` function is a powerful addition to the `rc-switch` library, enabling you to transmit custom raw sequences with precision and flexibility. By understanding how it works, you can replicate signals from virtually any remote and integrate them into your projects.

For more advanced usage, check out the next sections of this wiki!

---

This guide provides a detailed explanation of the `sendRaw` function. Let me know if you need further adjustments!
 
---

## Conclusion

The `sendRaw` function provides a powerful way to transmit custom RF signals using the `rc-switch` library. By defining your own pulse sequences, you can replicate signals from virtually any remote, even if it uses a non-standard protocol.

For more information, refer to the [modified rc-switch documentation](https://github.com/SorSayyadi/RC-Switch-easily-clone-any-remote).

---
