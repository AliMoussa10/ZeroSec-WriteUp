# 🥗 Caesar Salad

## 📋 Challenge Description

Ancient Roman emperors sent this message. Looks like the letters are shifting. Can you return it to its original position?


**Cipher**: `MrebFrp{ebg13_vf_ernyyl_rnfl}` (ROT13)

- **Category**: CRYPTOGRAPHY  
- **Difficulty**: MEDIUM  
- **Points**: 100  

---

## 🧰 Tools Used

- `tr` - Translate or delete characters (Caesar cipher decoding)
- `echo` - Display text in the terminal
- **CyberChef** - Online data transformation tool
- `codecs` - Python module for ROT13 decoding

---

## 🔍 Complete Solution

### Step 1: Identify the Encoding

The ciphertext provided is:

```
MrebFrp{ebg13_vf_ernyyl_rnfl}
```

**Key observations**:

- The format `{...}` suggests this is a flag
- The prefix `MrebFrp` follows the pattern of `ZeroSec` shifted by 13 positions
- The encrypted message is a **Caesar cipher with a shift of 13** - also known as **ROT13**
- ROT13 is its own inverse: applying it twice returns the original text

Let's verify the pattern:

| Original | Ciphertext | Shift |
|----------|------------|-------|
| `Z` (0x5A) | `M` (0x4D) | +13 |
| `e` (0x65) | `r` (0x72) | +13 |
| `r` (0x72) | `e` (0x65) | +13 |
| `o` (0x6F) | `b` (0x62) | +13 |
| `S` (0x53) | `F` (0x46) | +13 |
| `e` (0x65) | `r` (0x72) | +13 |
| `c` (0x63) | `p` (0x70) | +13 |

The shift is consistently **13** - this confirms **ROT13**!

---

### Step 2: Decode the Message

#### Method 1: Using Command Line (`tr`)

The `tr` command maps letters from one set to another:

```bash
echo 'MrebFrp{ebg13_vf_ernyyl_rnfl}' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Output**:
```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, this command will reveal the complete flag.

**Explanation of the `tr` mapping**:

| Input Set | Output Set | Effect |
|-----------|------------|--------|
| `A-Z` | `N-ZA-M` | A→N, B→O, ..., M→Z, N→A, O→B, ..., Z→M |
| `a-z` | `n-za-m` | a→n, b→o, ..., m→z, n→a, o→b, ..., z→m |

This maps each letter to the letter 13 positions ahead (or behind) in the alphabet.

---

#### Method 2: Using CyberChef

1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: Paste the ciphertext:
   ```
   MrebFrp{ebg13_vf_ernyyl_rnfl}
   ```
3. **Recipe**: Search for and add the `ROT13` operation
4. **Output**: The decoded flag appears instantly

![CyberChef Decode](../images/caesar-salad-1.png)


---

#### Method 3: Using Python One‑Liner

```python
import codecs
cipher = "MrebFrp{ebg13_vf_ernyyl_rnfl}"
plain = codecs.decode(cipher, 'rot_13')
print(plain)
```

**Output**:
```
ZeroSec{<REDACTED>}
```

---

#### Method 4: Using `caesar` (if installed)

```bash
caesar -d -r 13 <<< "MrebFrp{ebg13_vf_ernyyl_rnfl}"
```

---

### Step 3: Understanding the Result

The decoded message is:

```
ZeroSec{<REDACTED>}
```

The inner text (`<REDACTED>`) reveals that the flag itself describes the cipher used! In the real challenge, the flag will be:

```
ZeroSec{<REDACTED>}
```

This is a self‑referential flag - it tells you that ROT13 is really easy to decode!

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **Caesar Cipher**: A substitution cipher where each letter is shifted a fixed number of positions in the alphabet.
- **ROT13**: A specific Caesar cipher with a shift of **13**. It's **self‑inverse** (applying it twice returns the original text).
- **`tr` Command**: A Linux utility that translates or deletes characters - perfect for simple substitution ciphers.
- **Pattern Recognition**: The combination of letters, numbers, and curly braces in the format `{...}` immediately suggests a flag.

---

## 💡 Pro Tips

- ROT13 is often used in CTF challenges for easy decoding - it's a classic!
- The `tr` command is your best friend for simple substitution ciphers in the terminal.
- ROT13 only affects letters - numbers and symbols (`{`, `}`, `_`) remain unchanged.
- If you're unsure about the shift, try all 25 possible shifts and look for readable text.
- In CyberChef, the `ROT13` operation is available in the **Encrypt / Decrypt** category.

---

## 🔗 Alternative Methods

### Using `sed` with a character table

```bash
echo 'MrebFrp{ebg13_vf_ernyyl_rnfl}' | sed 'y/ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz/NOPQRSTUVWXYZABCDEFGHIJKLMnopqrstuvwxyzabcdefghijklm/'
```

### Using `perl`

```bash
echo 'MrebFrp{ebg13_vf_ernyyl_rnfl}' | perl -pe 'tr/A-Za-z/N-ZA-Mn-za-m/'
```

### Using `python` with `string` module

```python
import string
cipher = "MrebFrp{ebg13_vf_ernyyl_rnfl}"
plain = cipher.translate(str.maketrans(
    string.ascii_uppercase + string.ascii_lowercase,
    string.ascii_uppercase[13:] + string.ascii_uppercase[:13] +
    string.ascii_lowercase[13:] + string.ascii_lowercase[:13]
))
print(plain)
```

---

## 📋 Quick Reference

| Command | Purpose |
|---------|---------|
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | ROT13 decode in Linux |
| `codecs.decode(text, 'rot_13')` | ROT13 decode in Python |
| `ROT13` operation | ROT13 decode in CyberChef |
| `caesar -d -r 13` | ROT13 decode with `caesar` tool |

---

## 🏁 Conclusion

This challenge demonstrates a classic Caesar cipher with a ROT13 shift. The encrypted message is immediately recognizable by its pattern and format. Using a simple `tr` command or CyberChef, we decode it in seconds.

**Key takeaway**: ROT13 is just a fun way to obscure text, not a secure encryption method.