# UTF-8 Encoding Explained

A comprehensive guide to understanding UTF-8 character encoding with practical examples.

---

## Table of Contents
- [What is UTF-8?](#what-is-utf-8)
- [Code Points vs Bytes](#code-points-vs-bytes)
- [UTF-8 Encoding Patterns](#utf-8-encoding-patterns)
- [Range Calculation](#range-calculation)
- [Encoding Example: "café"](#encoding-example-café)
- [Decoding Example: "café"](#decoding-example-café)
- [Why This Pattern Works](#why-this-pattern-works)
- [Go Examples](#go-examples)

---

## What is UTF-8?

UTF-8 is a **variable-length character encoding** that uses 1 to 4 bytes to represent Unicode characters.

**Key Features:**
- ✅ Backward compatible with ASCII
- ✅ Self-synchronizing (can detect character boundaries)
- ✅ Efficient for English text (1 byte per character)
- ✅ Supports all Unicode characters (1M+ characters)

---

## Code Points vs Bytes

### Code Point
A **code point** is a unique number assigned to every character in Unicode.

```
'A' = code point 65
'é' = code point 233
'你' = code point 20320
'😀' = code point 128512
```

Written as: `U+0041`, `U+00E9`, `U+4F60`, `U+1F600`

### Bytes
**Bytes** are how the code point is stored in memory using UTF-8 encoding.

```
'A'  → [65]                    (1 byte)
'é'  → [195, 169]              (2 bytes)
'你' → [228, 189, 160]         (3 bytes)
'😀' → [240, 159, 152, 128]    (4 bytes)
```

---

## UTF-8 Encoding Patterns

UTF-8 uses **prefix bits** to indicate the byte type and character length.

### Pattern Table

| Byte Type | Binary Pattern | Purpose |
|-----------|---------------|---------|
| **1-byte character** | `0xxxxxxx` | Complete ASCII character |
| **2-byte start** | `110xxxxx` | First byte of 2-byte character |
| **3-byte start** | `1110xxxx` | First byte of 3-byte character |
| **4-byte start** | `11110xxx` | First byte of 4-byte character |
| **Continuation** | `10xxxxxx` | Continuation byte (2nd, 3rd, or 4th byte) |

### Key Rules:
1. **Leading 0** (`0xxxxxxx`) = Single-byte character (ASCII)
2. **Leading 110** (`110xxxxx`) = Start of 2-byte character
3. **Leading 1110** (`1110xxxx`) = Start of 3-byte character
4. **Leading 11110** (`11110xxx`) = Start of 4-byte character
5. **Leading 10** (`10xxxxxx`) = Continuation byte (not a start)

The `x` bits are used for actual character data.

---

## Range Calculation

### How Many Bytes Are Needed?

The number of bytes depends on how many bits are needed to represent the code point.

| UTF-8 Bytes | Prefix Bits | Data Bits | Formula | Code Point Range | Examples |
|-------------|-------------|-----------|---------|------------------|----------|
| **1 byte** | 1 bit | 7 bits | 2^7 | 0 - 127 | A-Z, a-z, 0-9, !@# |
| **2 bytes** | 5 bits | 11 bits | 2^11 | 128 - 2,047 | é, ñ, ü, α, β |
| **3 bytes** | 10 bits | 16 bits | 2^16 | 2,048 - 65,535 | 你, 日, 한, €, ♥ |
| **4 bytes** | 13 bits | 21 bits | 2^21 | 65,536 - 1,114,111 | 😀, 🚀, 💻 |

### Detailed Breakdown

#### 1-Byte UTF-8
```
Pattern: 0xxxxxxx
         ^─────── 1 bit prefix
          ^^^^^^^ 7 bits for data

Data bits: 7
Range: 2^7 = 128 values (0 to 127)
```

#### 2-Byte UTF-8
```
Byte 1: 110xxxxx  ← 3-bit prefix, 5 data bits
Byte 2: 10xxxxxx  ← 2-bit prefix, 6 data bits

Total prefix bits: 3 + 2 = 5 bits
Total data bits: 5 + 6 = 11 bits
Range: 2^11 = 2,048 values (0 to 2,047)
Used for: 128 to 2,047 (0-127 already covered by 1-byte)
```

#### 3-Byte UTF-8
```
Byte 1: 1110xxxx  ← 4-bit prefix, 4 data bits
Byte 2: 10xxxxxx  ← 2-bit prefix, 6 data bits
Byte 3: 10xxxxxx  ← 2-bit prefix, 6 data bits

Total prefix bits: 4 + 2 + 2 = 8 bits
Total data bits: 4 + 6 + 6 = 16 bits
Range: 2^16 = 65,536 values (0 to 65,535)
Used for: 2,048 to 65,535
```

#### 4-Byte UTF-8
```
Byte 1: 11110xxx  ← 5-bit prefix, 3 data bits
Byte 2: 10xxxxxx  ← 2-bit prefix, 6 data bits
Byte 3: 10xxxxxx  ← 2-bit prefix, 6 data bits
Byte 4: 10xxxxxx  ← 2-bit prefix, 6 data bits

Total prefix bits: 5 + 2 + 2 + 2 = 11 bits
Total data bits: 3 + 6 + 6 + 6 = 21 bits
Range: 2^21 = 2,097,152 values
Used for: 65,536 to 1,114,111 (Unicode limit)
```

### Byte Value Ranges

Each byte can be 0-255, but the prefix bits restrict the actual values:

| UTF-8 Type | Byte 1 Range | Byte 2 Range | Byte 3 Range | Byte 4 Range |
|------------|--------------|--------------|--------------|--------------|
| 1-byte | 0-127 | - | - | - |
| 2-byte | 192-223 | 128-191 | - | - |
| 3-byte | 224-239 | 128-191 | 128-191 | - |
| 4-byte | 240-247 | 128-191 | 128-191 | 128-191 |

---

## Encoding Example: "café"

Let's encode the string **"café"** character by character.

### Character 1: 'c'

```
Code point: 99 (decimal) = 0x63 (hex)
Binary: 01100011

Range check: 99 ≤ 127 → Use 1-byte encoding

Pattern: 0xxxxxxx
Fill: 01100011

Result: [99]
```

### Character 2: 'a'

```
Code point: 97 (decimal) = 0x61 (hex)
Binary: 01100001

Range check: 97 ≤ 127 → Use 1-byte encoding

Pattern: 0xxxxxxx
Fill: 01100001

Result: [97]
```

### Character 3: 'f'

```
Code point: 102 (decimal) = 0x66 (hex)
Binary: 01100110

Range check: 102 ≤ 127 → Use 1-byte encoding

Pattern: 0xxxxxxx
Fill: 01100110

Result: [102]
```

### Character 4: 'é'

```
Code point: 233 (decimal) = 0xE9 (hex)
Binary: 11101001 (8 bits)

Range check: 128 ≤ 233 ≤ 2047 → Use 2-byte encoding

Step 1: Pad to 11 bits (2-byte encoding uses 11 data bits)
00011101001
└───┘└────┘
5bit  6bit

Step 2: Apply 2-byte template
Byte 1: 110xxxxx  (110 prefix + 5 data bits)
Byte 2: 10xxxxxx  (10 prefix + 6 data bits)

Step 3: Fill the template
Byte 1: 110|00011 = 11000011 = 195
        ^^^  ^^^^^
        prefix data

Byte 2: 10|101001 = 10101001 = 169
        ^^  ^^^^^^
        prefix data

Result: [195, 169]
```

### Final Result

```
"café" → [99, 97, 102, 195, 169]
         'c' 'a' 'f'  'é'
```

---

## Decoding Example: "café"

Let's decode the byte array **[99, 97, 102, 195, 169]** back to "café".

### Byte 1: 99

```
99 = 0b01100011
     ^
     Starts with 0 → Single-byte character

Extract data: 01100011 = 99
Code point: 99
Character: 'c'
```

### Byte 2: 97

```
97 = 0b01100001
     ^
     Starts with 0 → Single-byte character

Extract data: 01100001 = 97
Code point: 97
Character: 'a'
```

### Byte 3: 102

```
102 = 0b01100110
      ^
      Starts with 0 → Single-byte character

Extract data: 01100110 = 102
Code point: 102
Character: 'f'
```

### Bytes 4-5: 195, 169

```
Byte 4: 195 = 0b11000011
              ^^
              Starts with 110 → 2-byte character start
              Need to read next byte...

Byte 5: 169 = 0b10101001
              ^^
              Starts with 10 → Continuation byte ✓

Step 1: Extract data bits from byte 1
11000011
^^^─────  (remove 110 prefix)
   00011  (5 data bits)

Step 2: Extract data bits from byte 2
10101001
^^──────  (remove 10 prefix)
  101001  (6 data bits)

Step 3: Combine data bits
00011 + 101001 = 00011101001 (11 bits)

Step 4: Convert to decimal
0b00011101001 = 233

Step 5: Look up code point
Code point: 233
Character: 'é'
```

### Final Result

```
[99, 97, 102, 195, 169] → "café"
 'c' 'a' 'f'  'é'
```

---

## Why This Pattern Works

### 1. Self-Synchronizing

You can always tell what type of byte you're looking at:

```
0xxxxxxx  → "I'm a complete 1-byte character"
110xxxxx  → "I'm the start of a 2-byte character"
1110xxxx  → "I'm the start of a 3-byte character"
11110xxx  → "I'm the start of a 4-byte character"
10xxxxxx  → "I'm a continuation byte (not the start)"
```

### 2. No Ambiguity

Each pattern is unique - no overlap:

```
Starts with 0?     → 1-byte character
Starts with 110?   → 2-byte start
Starts with 1110?  → 3-byte start
Starts with 11110? → 4-byte start
Starts with 10?    → Continuation byte
```

### 3. Error Recovery

If you start reading in the middle of a stream, you can quickly find the next character boundary:

```
...10101001 11000011 01100001...
   ^        ^        ^
   cont.    2-byte   1-byte
            start    start
```

Just skip any `10xxxxxx` bytes until you find a start byte!

### 4. Backward Compatible with ASCII

ASCII characters (0-127) are encoded identically in UTF-8:

```
ASCII 'A' = 65 = 0b01000001
UTF-8 'A' = 65 = 0b01000001  (same!)
```

---

## Go Examples

### Get Byte Size of String

```go
package main

import (
    "fmt"
    "unicode/utf8"
)

func main() {
    s := "café"
    
    // Number of bytes (what len() returns)
    fmt.Println(len(s))  // 5 bytes
    
    // Number of characters (runes)
    fmt.Println(utf8.RuneCountInString(s))  // 4 characters
}
```

### Convert String to Bytes

```go
s := "café"
bytes := []byte(s)
fmt.Println(bytes)  // [99 97 102 195 169]
```

### Convert Bytes to String

```go
bytes := []byte{99, 97, 102, 195, 169}
s := string(bytes)
fmt.Println(s)  // "café"
```

### Iterate Over Characters (Runes)

```go
s := "café"

// Iterate by bytes (wrong for multi-byte characters!)
for i := 0; i < len(s); i++ {
    fmt.Printf("%d: %c\n", i, s[i])
}
// Output: 0: c, 1: a, 2: f, 3: Ã, 4: © (broken!)

// Iterate by characters (correct!)
for i, r := range s {
    fmt.Printf("%d: %c (code point: %d)\n", i, r, r)
}
// Output:
// 0: c (code point: 99)
// 1: a (code point: 97)
// 2: f (code point: 102)
// 3: é (code point: 233)
```

### Get Code Point of Character

```go
s := "é"
r := []rune(s)[0]  // Get first rune
fmt.Printf("Character: %c\n", r)     // é
fmt.Printf("Code point: %d\n", r)    // 233
fmt.Printf("Code point: U+%04X\n", r) // U+00E9
```

### Check Bytes of Each Character

```go
s := "café"

for i, r := range s {
    // Get the bytes for this character
    charBytes := []byte(string(r))
    fmt.Printf("'%c' at position %d: %v (%d bytes)\n", 
        r, i, charBytes, len(charBytes))
}

// Output:
// 'c' at position 0: [99] (1 bytes)
// 'a' at position 1: [97] (1 bytes)
// 'f' at position 2: [102] (1 bytes)
// 'é' at position 3: [195 169] (2 bytes)
```

### Validate UTF-8

```go
import "unicode/utf8"

// Valid UTF-8
s := "café"
fmt.Println(utf8.ValidString(s))  // true

// Invalid UTF-8
invalid := string([]byte{0xFF, 0xFE, 0xFD})
fmt.Println(utf8.ValidString(invalid))  // false
```

---

## Summary

| Aspect | Details |
|--------|---------|
| **Encoding** | Variable-length: 1-4 bytes per character |
| **ASCII Compatible** | First 128 characters identical to ASCII |
| **Pattern Recognition** | Prefix bits indicate byte type and length |
| **Data Bits** | 7, 11, 16, or 21 bits depending on character |
| **Self-Synchronizing** | Can detect character boundaries anywhere |
| **Go String Length** | `len()` returns bytes, not character count |

### Quick Reference

```
1 byte:  0xxxxxxx           (0-127)       ASCII
2 bytes: 110xxxxx 10xxxxxx  (128-2047)    Extended Latin, Greek, etc.
3 bytes: 1110xxxx 10xxxxxx 10xxxxxx  (2048-65535)   Most Asian scripts
4 bytes: 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx  (65536+)  Emojis
```

---

**This is why UTF-8 is the dominant character encoding on the web!** 🌍
