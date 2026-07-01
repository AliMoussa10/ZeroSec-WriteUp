# 🔐 XOR Master

## 📋 Challenge Description

This message is encrypted using an XOR operation with a one-byte key. We know the format flags always start with `ZeroSec`. Find the key, find the message.

- **Category**: CRYPTOGRAPHY  
- **Difficulty**: MEDIUM  
- **Points**: 300  

---

## 🧰 Tools Used

- `file` - Identify file type
- `strings` - Extract printable character sequences
- `exiftool` - Inspect metadata
- `xxd` - View hexadecimal data
- `python3` - Custom decryption script
- **CyberChef** - Online data transformation tool

---

## 🔍 Complete Solution

### Step 1: Download and Prepare

Download the file named `chall_6925541822f60_87fc6b9f.bin` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type:

```bash
file chall_6925541822f60_87fc6b9f.bin
```

**Expected output**:
```
chall_6925541822f60_87fc6b9f.bin: data
```

The file is identified simply as `data` - it has no specific header or extension.

---

### Step 3: Check for Plain Text

Check if the flag appears as plain text:

```bash
strings chall_6925541822f60_87fc6b9f.bin | grep -i 'ZeroSec'
```

**Output**: (no results)

The file contains no readable text - it's encrypted.

---

### Step 4: Inspect Metadata

```bash
exiftool chall_6925541822f60_87fc6b9f.bin
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_6925541822f60_87fc6b9f.bin
Directory                       : .
File Size                       : 30 bytes
File Modification Date/Time     : 2026:06:29 10:04:51+02:00
File Access Date/Time           : 2026:06:29 10:10:17+02:00
File Inode Change Date/Time     : 2026:06:29 10:04:59+02:00
File Permissions                : -rw-rw-rw-
Error                           : Unknown file type
```

The file is only **30 bytes** - a very small encrypted payload. The metadata provides no useful information.

---

### Step 5: Examine the File Content

```bash
xxd chall_6925541822f60_87fc6b9f.bin
```

**Output**:

```
00000000: 1827 302d 1127 2139 3a2d 301d 2e2d 252b  .'0-.'!9:-0..-%+
00000010: 211d 2b31 1d32 2d35 2730 2437 2e3f       !.+1.2-5'0$7.?
```

**Analysis**:
- Total size: **30 bytes**
- The data appears random but is actually the result of an **XOR operation**
- The pattern suggests a repeating key (single-byte XOR)

---

### Step 6: Find the XOR Key Using Known Plaintext

We know that the flag format always starts with `ZeroSec`. This gives us a **known plaintext** to recover the key.

#### Method 1: Manual XOR Calculation

Using the first byte of the ciphertext (`0x18`) and the first character of `ZeroSec` (`Z` = `0x5A`):

```text
0x18 ⊕ 0x5A = 0x42
```

The key is `0x42`, which is the ASCII character **`B`**.

**Verification**:
- Second byte: `0x27` ⊕ `0x65` (`e`) = `0x42` ✅
- Third byte: `0x30` ⊕ `0x72` (`r`) = `0x42` ✅

The key is confirmed: **`0x42` (ASCII 'B')**

---

### Step 7: Decrypt the Message

#### Method 1: Using Linux Command Line

```bash
# Convert hex to binary, XOR with key 0x42, and convert back
echo "1827302d112721393a2d301d2e2d252b211d2b311d322d35273024372e3f" | xxd -r -p | python3 -c "
import sys
data = sys.stdin.buffer.read()
key = 0x42
decrypted = bytes([b ^ key for b in data])
print(decrypted.decode())
"
```

**Output**:
```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, this will reveal the complete flag.

---

#### Method 2: Using a Python Script

```python
#!/usr/bin/env python3
# xor_decrypt.py

import sys

# Read the encrypted file
with open('chall_6925541822f60_87fc6b9f.bin', 'rb') as f:
    encrypted = f.read()

# Known key
key = 0x42

# Decrypt using XOR
decrypted = bytes([b ^ key for b in encrypted])

# Print the result
print(decrypted.decode())
```

**Usage**:

```bash
python3 xor_decrypt.py
```

**Output**:
```
ZeroSec{<REDACTED>}
```

---

#### Method 3: Using CyberChef
#### Using XOR
1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: Upload the file or paste the hex:
   ```
   18 27 30 2D 11 27 21 39 3A 2D 30 1D 2E 2D 25 2B 21 1D 2B 31 1D 32 2D 35 27 30 24 37 2E 3F
   ```
3. **Recipe**:
   - Add `From Hex` (if pasting hex)
   - Add `XOR` with `Key: 42` (in Hex mode)
4. **Output**: The decoded flag appears instantly

![CyberChef Decode](../images/xor-master-2.png)

#### Using XOR Brute Force

1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: upload the file :
   ```
    chall_6925541822f60_87fc6b9f.bin
   ```
3. **Recipe**: Add the `XOR Brute Force` operation
4. **Crib(Know plaintext string)**: `ZeroSec`
5. **Output**: The decoded flag appears instantly with the key 

![CyberChef Decode](../images/xor-master.png)

---

#### Method 4: One‑Liner with `xxd` and `tr`

```bash
echo "1827302d112721393a2d301d2e2d252b211d2b311d322d35273024372e3f" | xxd -r -p | perl -pe 's/(.)/chr(ord($1) ^ 0x42)/ge'
```

**Output**:
```
ZeroSec{<REDACTED>}
```

---

### Step 8: Understanding the Result

The decrypted message is:

```
ZeroSec{<REDACTED>}
```

The inner text (`<REDACTED>`) reveals a message about XOR encryption, confirming the cipher used.

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **XOR (Exclusive OR)**: A bitwise operation where two bits are compared. If they are different, the result is 1; if they are the same, the result is 0.
- **Single-byte XOR**: Each byte of the plaintext is XORed with the same key byte. If you know part of the plaintext, you can recover the key.
- **Known Plaintext Attack**: Using a known part of the plaintext (the flag prefix `ZeroSec`) to recover the encryption key.
- **Reversibility**: XOR is symmetric - applying the same key again decrypts the data.

---

## 💡 Pro Tips

- When you have a known prefix like `ZeroSec`, you can XOR the first few bytes to recover the key immediately.
- Single-byte XOR is trivial to break - always use a longer key for real encryption.
- Use `xxd -p` to convert binary to hex and `xxd -r -p` to convert hex back to binary.
- In CyberChef, the `XOR` operation accepts decimal or hex keys - make sure to select the correct format.

---

## 🔗 Alternative Methods

### Using `bc` for Hex XOR

```bash
echo "ibase=16; 18 XOR 5A" | bc
# Output: 42
```

---

## 📋 Quick Reference

| Step | Command |
|------|---------|
| **View hex** | `xxd file.bin` |
| **Known plaintext** | `ZeroSec` → `5A 65 72 6F 53 65 63` |
| **Key found** | `0x42` (ASCII `B`) |
| **Decrypt** | `python3 -c "print(bytes([b^0x42 for b in open('file.bin','rb').read()]).decode())"` |

---

## 🏁 Conclusion

This challenge demonstrates the vulnerability of single-byte XOR encryption. By knowing just 7 bytes of the plaintext (the flag prefix `ZeroSec`), we were able to recover the key and decrypt the entire message.

**Key takeaway**: XOR encryption is only secure if the key is truly random, at least as long as the plaintext, and never reused. A single-byte key is trivially broken with a known plaintext attack. Always use proper cryptographic algorithms for real security!