# 💀 Legenda Ambatukam

## 📋 Challenge Description

A man named Mas Amba was caught by residents cocking his illegal firearm. Residents' suspicions arose because Mas Amba frequently made strange shouts:

> *Ambatukam… Ambatublow… Ambatufish… ahhhh!*

Shortly afterward, a loud explosion was heard. Nearby residents, including Mas Rusdi, immediately rushed to the source of the sound.

When he arrived at the location, Mas Rusdi was shocked: Mas Amba's body had been torn apart by the explosion.

There is a paper that says:

```
8ef84c40db955fdd9e6e5cb1884ce4a2e891e7c5783af02339e7177078909bf7
```

When asked by other residents, Mas Rusdi described the incident with horror: a **"cruootttt"** sound was heard, like blood spurting from Mas Amba's body.

The sound of **"cruootttt"** seemed to be the key to Mas Amba's death.

Truly, this story is tragic-but Mas Amba's words before the explosion are now legendary in the village: *Ambatukam… Ambatublow… Ambatufish.*

- **Category**: CRYPTOGRAPHY  
- **Difficulty**: MEDIUM  
- **Points**: 60  

---

## 🧰 Tools Used

- **CyberChef** - Online data transformation tool
- **Python 3** - Custom decryption script
- **OpenSSL** - Command-line encryption/decryption tool
- **xxd** - Hexadecimal conversion utility

---

## 🔍 Complete Solution

### Step 1: Analyze the Clues

The narrative is filled with hidden hints pointing to the encryption method. The phrase `Truly, this story is tragic-but Mas Amba's words before the explosion are now legendary in the village: Ambatukam… Ambatublow… Ambatufish.` contains the key clues.

**Contextual Analysis:**

- **Amba** is a tragic heroine from the ancient Indian epic, the Mahabharata. Her story involves being abducted by Bhishma, rejected by her chosen lover Salva, and ultimately seeking vengeance through severe penance, leading to her rebirth as Shikhandi, who plays a key role in Bhishma's death in the Kurukshetra war.
- **Hootie & The Blowfish** is an American rock band formed in the 1990s. The band's name is a humorous coincidence derived from two friends, Hootie and The Blowfish.

### Clue Analysis Table

| Word in Narrative | Meaning |
|---|---|
| `Ambatu`**`blow`** | **Blowfish** cipher |
| `Ambatu`**`fish`** | Confirmation → **Blowfish** |
| `"cruootttt"` | **Key** for decryption |
| Ciphertext: 64 hex chars | 32 bytes = multiple of 8 ✅ (Blowfish block size = 8 bytes) |

### How We Determined It's Blowfish

1. **Direct Word Hints**: The words "blow" and "fish" are explicitly mentioned in the shouts. Combining them gives **Blowfish**.
2. **Block Size Check**: Blowfish operates on 64-bit (8-byte) blocks. The ciphertext length is 32 bytes → 32 ÷ 8 = 4 blocks → ✅ matches Blowfish.
3. **Key Provided**: The word **"cruootttt"** is explicitly stated as the key.
4. **Cipher Type**: Blowfish is a symmetric-key block cipher, making it suitable for this type of challenge.

### Blowfish Definition

Blowfish decryption is the reverse of its encryption process, utilizing the same symmetric key to convert ciphertext back into plaintext. It operates on 64-bit blocks of data and uses a Feistel network structure consisting of 16 rounds of substitution and permutation.

To decode data, the algorithm performs the following steps:

- **Key Schedule**: The secret key (32 to 448 bits) is expanded into subkeys stored in P-array and S-boxes, a process identical to encryption setup.
- **Reversed Operations**: The ciphertext is split into two 32-bit halves, and the Feistel network is applied backwards, walking through the P-array in reverse order (from P18 to P3) compared to encryption.
- **Mathematical Reversal**: Each round uses XOR operations and modulo additions; since XOR is its own inverse, these steps effectively undo the encryption transformations to retrieve the original data.

Online tools and programming libraries (like Java's Cipher or OpenSSL's BF_decrypt) handle this complexity by requiring the input ciphertext, the original secret key, and the specific mode of operation (e.g., ECB, CBC) used during encryption.

---

### Step 2: Decrypt with CyberChef

1. **Go to** [CyberChef](https://gchq.github.io/CyberChef/)

2. **Input**: Paste the ciphertext:
   ```
   8ef84c40db955fdd9e6e5cb1884ce4a2e891e7c5783af02339e7177078909bf7
   ```

3. **Recipe** (Build step by step):

   **Operation 1**: `From Hex`
   - Converts the hex string to raw bytes

   **Operation 2**: `Blowfish Decrypt`
   - **Key**: `cruootttt` (the key from the narrative)
   - **Mode**: `CBC` (Cipher Block Chaining)
   - **IV**: `0000000000000000` (8 null bytes)
   - **Input format**: `Raw`
   - **Output format**: `Raw`

   **Operation 3**: `Drop Bytes`
   - **Number of bytes**: `8`
   - **From start**: Checked

4. **Result**:

   ![Image](../images/legenda-ambatukam.png)

   The first 8 bytes are **corrupt** (garbage), but the flag starts at byte 8!

---

### Step 3: Why the First Block is Corrupt

### Understanding CBC Mode

In CBC (Cipher Block Chaining) mode, decryption works like this:

```
Decrypt CBC:
  Block[0] = Decrypt(CT[0]) XOR IV
  Block[1] = Decrypt(CT[1]) XOR CT[0]
  Block[2] = Decrypt(CT[2]) XOR CT[1]
  Block[3] = Decrypt(CT[3]) XOR CT[2]
  ...
```

**The Problem**: We don't know the original IV. We used `0000000000000000` as a guess.

- **Block 0**: `Decrypt(CT[0]) XOR IV` → Since IV is wrong, this block is **garbage**
- **Block 1**: `Decrypt(CT[1]) XOR CT[0]` → No IV needed! ✅ **Correct**
- **Block 2**: `Decrypt(CT[2]) XOR CT[1]` → ✅ **Correct**
- **Block 3**: `Decrypt(CT[3]) XOR CT[2]` → ✅ **Correct**

The flag starts at **byte 8** (Block 1), so we can safely skip the first block!

---

### Step 4: Python Alternative

```python
#!/usr/bin/env python3
# pip install pycryptodome
from Crypto.Cipher import Blowfish

ciphertext = bytes.fromhex("8ef84c40db955fdd9e6e5cb1884ce4a2e891e7c5783af02339e7177078909bf7")
key = b"cruootttt"

# Blowfish CBC with null IV
cipher = Blowfish.new(key, Blowfish.MODE_CBC, iv=b'\x00' * 8)
raw = cipher.decrypt(ciphertext)

# Skip first 8 bytes (corrupt block)
flag = raw[8:].rstrip(b'\x00').decode('ascii')

print(f"Flag: {flag}")
```

**Output**:
```
Flag: ZeroSec{<REDACTED>}
```

---

### Step 5: Command Line Alternative

```bash
echo "8ef84c40db955fdd9e6e5cb1884ce4a2e891e7c5783af02339e7177078909bf7" | \
xxd -r -p | \
openssl enc -d -bf-cbc -K $(echo -n "cruootttt" | xxd -p) -iv 0000000000000000 -nopad | \
tail -c +9
```

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **Blowfish**: A symmetric-key block cipher with 64-bit block size, designed by Bruce Schneier.
- **CBC Mode**: Cipher Block Chaining mode where each plaintext block is XORed with the previous ciphertext block.
- **IV (Initialization Vector)**: If the IV is unknown, only the first block is corrupted during decryption.
- **Block Size**: Blowfish operates on 8-byte blocks, so ciphertext length must be a multiple of 8.

---

## 💡 Pro Tips

- When a challenge references **"blow"** and **"fish"**, think **Blowfish cipher** immediately.
- **"cruootttt"** is a phonetic hint for the **key**.
- In CBC mode, an incorrect IV only corrupts the first block - the rest of the plaintext can still be recovered.
- Blowfish block size is 8 bytes, so ciphertext length must be a multiple of 8.

---

## 📋 Quick Reference

| Item | Value |
|---|---|
| **Cipher** | Blowfish |
| **Mode** | CBC |
| **Key** | `cruootttt` |
| **IV** | `0000000000000000` |
| **Block Size** | 8 bytes |

---

## 🏁 Conclusion

This challenge demonstrates how narrative clues can point directly to the encryption method. The words **"blow"** and **"fish"** are clear hints to the **Blowfish** cipher, and **"cruootttt"** is explicitly the key. In CBC mode, an unknown IV only corrupts the first block - by skipping it, we recover the complete flag.

**Key takeaway**: Always pay attention to embedded hints in the challenge description. The names and words used are often deliberate clues to the solution!