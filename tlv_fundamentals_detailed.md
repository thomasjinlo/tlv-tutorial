# Binary Engineering: The Fundamentals of Custom Protocols

Before you can build a **TLV (Type-Length-Value)** protocol, you must stop treating data as high-level types (like strings or integers) and start treating it as a **stream of bytes**. 

In Go, we are often shielded from how data is laid out in memory. However, when you define your own protocol, you are the architect. You must decide exactly how many bits represent a value, in what order they are stored, and how to safely read them back.

This guide focuses on the four core competencies of binary engineering using the Go Standard Library.

---

## 1. The Foundation: `[]byte` and `fmt`

### Objective
Understand the raw representation of data and how to visualize it for debugging.

### The Tool: `fmt`
In binary protocols, the "universal currency" is the `[]byte` (a slice of unsigned 8-bit integers). Because binary is nearly impossible for humans to read in its raw form, we use the `fmt` package to translate these bytes into formats we can analyze.

- **`%b` (Binary)**: Shows the 0s and 1s. Essential for understanding bit-level layout.
- **`%x` (Hexadecimal)**: The industry standard for protocol debugging. One byte is represented by two hex characters (e.g., `255` becomes `ff`).

### Implementation
```go
package main

import "fmt"

func main() {
    // In a protocol, a 'Type' or 'Length' is just a byte
    var typeField byte = 0x01 // Hex for 1
    var lengthField byte = 10
    
    // Creating a raw byte slice (the "Packet")
    packet := []byte{typeField, lengthField, 0x48, 0x65, 0x6c, 0x6c, 0x6f}

    fmt.Printf("Packet in Hex: %x\n", packet)
    fmt.Printf("First Byte in Binary: %08b\n", packet[0])
    
    // The Danger: Overflow
    var val byte = 255
    val = val + 1 
    fmt.Printf("Overflow Example: 255 + 1 = %d\n", val)
}
```

### Line-by-Line Analysis
- `[]byte{...}`: We initialize a slice of bytes. This is exactly how a network card sees a packet arriving at your computer.
- `%x`: This tells Go to print the slice as a hex string. If you see `010a...`, you know the first byte is 1 and the second is 10.
- `val + 1`: Since a `byte` is a `uint8`, it can only hold values up to 255. Adding 1 causes it to wrap around to 0. In a real protocol, an unexpected overflow in a length field can lead to memory corruption or crashes.

### 🔗 Protocol Bridge
Every TLV packet is ultimately just a `[]byte`. Before you can parse a "Type," you must be comfortable viewing your data as a sequence of hex values and understanding that these values have strict boundaries (0-255).

---

## 2. The Translator: `encoding/binary`

### Objective
Convert multi-byte numbers (like `uint16` or `uint32`) into bytes and back again.

### The Tool: `encoding/binary`
A single byte is often too small for a "Length" field. If your payload is 1,000 bytes, you need a `uint16` (which goes up to 65,535). However, CPUs differ in how they store these bytes:
- **Big-Endian**: The most significant byte comes first. This is the standard for **Network Byte Order**.
- **Little-Endian**: The least significant byte comes first (common in x86/ARM CPUs).

We use `encoding/binary` because it abstracts this hardware difference. Instead of doing manual math to split a number into bytes, this package provides a guaranteed way to ensure that a sender and receiver always agree on the value of a number.

### Implementation
```go
package main

import (
    "encoding/binary"
    "fmt"
)

func main() {
    var length uint16 = 1000
    buf := make([]byte, 2)

    // ENCODING: Number -> Bytes
    // We use BigEndian because it is the standard for network protocols
    binary.BigEndian.PutUint16(buf, length)
    fmt.Printf("Encoded 1000 as BigEndian: %x\n", buf)

    // DECODING: Bytes -> Number
    // Imagine we just received these bytes from the network
    receivedBytes := []byte{0x03, 0xe8} // 1000 in hex is 03e8
    decodedLength := binary.BigEndian.Uint16(receivedBytes)
    fmt.Printf("Decoded Bytes %x back to: %d\n", receivedBytes, decodedLength)
}
```

### Line-by-Line Analysis
- `make([]byte, 2)`: A `uint16` always occupies exactly 2 bytes. We must allocate the correct size before encoding.
- `binary.BigEndian.PutUint16(buf, length)`: This takes the number `1000` and splits it into `0x03` and `0xe8`, placing them into the buffer in that specific order.
- `binary.BigEndian.Uint16(receivedBytes)`: This reads two bytes and mathematically recombines them into a single Go `uint16`.

### 🔗 Protocol Bridge
In your TLV protocol, the **Length** field will likely be a `uint16`. You will use `PutUint16` when creating the packet and `Uint16` when parsing it. Without `encoding/binary`, your protocol would only work on one type of CPU architecture.

---

## 3. The Assembler: `bytes`

### Objective
Efficiently construct a binary packet from different data sources.

### The Tool: `bytes.Buffer`
When building a protocol, you have to append a Type, then a Length, then a Value. Using `append()` on a slice repeatedly is inefficient because it may cause multiple memory reallocations. 

The `bytes.Buffer` package provides a variable-sized buffer of bytes with an API that feels like a "stream." It allows you to push different types of data into a single sequence without worrying about the underlying slice management.

### Implementation
```go
package main

import (
    "bytes"
    "encoding/binary"
    "fmt"
)

func main() {
    var buf bytes.Buffer

    // 1. Add the Type (1 byte)
    buf.WriteByte(0x0A)

    // 2. Add the Length (2 bytes)
    length := uint16(5)
    lenBuf := make([]byte, 2)
    binary.BigEndian.PutUint16(lenBuf, length)
    buf.Write(lenBuf)

    // 3. Add the Value (Payload)
    payload := []byte("Hello")
    buf.Write(payload)

    fmt.Printf("Final assembled packet: %x\n", buf.Bytes())
}
```

### Line-by-Line Analysis
- `bytes.Buffer`: We initialize a buffer that will act as our assembly line.
- `WriteByte()`: Used for single-byte fields (like the **Type**).
- `Write()`: Used for slices of bytes. Since `binary.PutUint16` requires a slice, we encode the length into a temporary `lenBuf` and then push that entire slice into the main buffer.
- `buf.Bytes()`: This returns the final contiguous `[]byte` slice, ready to be sent over a network.

### 🔗 Protocol Bridge
The `bytes.Buffer` is the "Encoder" part of your protocol. It allows you to sequentially build the **T**, **L**, and **V** components into one cohesive unit.

---

## 4. The Dissector: Slicing and Boundary Logic

### Objective
Safely extract data from a binary stream without causing runtime crashes.

### The Tool: Slicing and `len()`
Decoding is the most dangerous phase of a protocol. A malicious or buggy sender might send a packet that says "Length: 10,000" but only provide 5 bytes of data. If you try to access `packet[0:10000]`, Go will trigger a `panic` and crash your program.

To prevent this, we use **Guard Clauses** and **Slicing**. Slicing in Go is highly efficient because it creates a "view" of the existing memory rather than copying it.

### Implementation
```go
package main

import (
    "encoding/binary"
    "fmt"
    "errors"
)

func parseValue(data []byte) ([]byte, error) {
    // GUARD: Ensure we have at least 2 bytes to read the length
    if len(data) < 2 {
        return nil, errors.New("packet too short to read length")
    }

    // Decode the length
    length := binary.BigEndian.Uint16(data[0:2])
    fmt.Printf("Expected Value Length: %d\n", length)

    // GUARD: Ensure the remaining buffer is actually as long as the length field claims
    // data[2:] gives us everything after the length field
    remaining := data[2:]
    if len(remaining) < int(length) {
        return nil, fmt.Errorf("buffer underflow: expected %d bytes, got %d", length, len(remaining))
    }

    // SLICE: Extract exactly the number of bytes specified by length
    value := remaining[0:length]
    return value, nil
}

func main() {
    // Case 1: Valid packet
    validPacket := []byte{0x05, 0x00, 0x03, 0x41, 0x42, 0x43} // Len 3, Value "ABC"
    val, err := parseValue(validPacket)
    fmt.Printf("Valid Case: %s (Error: %v)\n", string(val), err)

    // Case 2: Malicious/Broken packet (Claims len 100, but only has 3 bytes)
    brokenPacket := []byte{0x05, 0x00, 0x64, 0x41, 0x42, 0x43} 
    val, err = parseValue(brokenPacket)
    fmt.Printf("Broken Case: %s (Error: %v)\n", string(val), err)
}
```

### Line-by-Line Analysis
- `data[0:2]`: We isolate the first two bytes specifically to decode the `uint16` length.
- `if len(remaining) < int(length)`: This is the most critical line. We verify that the actual bytes available in the slice match the metadata provided by the protocol.
- `remaining[0:length]`: Once validated, we slice exactly the amount of data specified. This ensures we don't read into the next TLV element if multiple elements are packed together.

### 🔗 Protocol Bridge
This is the "Decoder" part of your protocol. A full TLV parser is simply a loop that:
1. Reads the **Type** (1 byte).
2. Reads the **Length** (2 bytes using `binary.BigEndian`).
3. Validates the **Boundary** (using `len()`).
4. Slices the **Value** (using the decoded length).
5. Advances the pointer to the end of the Value and repeats.
