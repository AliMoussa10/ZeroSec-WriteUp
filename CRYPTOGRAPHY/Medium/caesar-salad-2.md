# 🥗 Caesar Salad

## 📋 Challenge Description

We've intercepted a secret letter from an ancient Roman general. The contents are unreadable, but the pattern looks familiar. Our analysts suspect the letters have simply been shifted.

**Your task**: Return them to their original positions.

**Encrypted Message**: (Download attached file)

- **Category**: CRYPTOGRAPHY  
- **Difficulty**: MEDIUM  
- **Points**: 100  

---

## 🧰 Tools Used

- `file` - Identify file type
- `strings` - Extract printable character sequences
- `exiftool` - Inspect metadata
- `cat` - Display file contents
- `tr` - Translate or delete characters (Caesar cipher decoding)
- **CyberChef** - Online data transformation tool

---

## 🔍 Complete Solution

### Step 1: Download and Prepare

Download the file named `chall_6925b2b575013_5f929f4f.txt` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type:

```bash
file chall_6925b2b575013_5f929f4f.txt
```

**Expected output**:
```
chall_6925b2b575013_5f929f4f.txt: ASCII text, with CRLF line terminators
```

The file is a plain text file with Windows-style line endings.

---

### Step 3: Search for Visible Text

Check if the flag appears as plain text:

```bash
strings chall_6925b2b575013_5f929f4f.txt | grep -i 'ZeroSec'
```

**Output**: (no results)

No flag visible yet - the content is encoded.

---

### Step 4: Inspect Metadata

```bash
exiftool chall_6925b2b575013_5f929f4f.txt
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_6925b2b575013_5f929f4f.txt
Directory                       : .
File Size                       : 120 bytes
File Modification Date/Time     : 2026:06:29 09:53:46+02:00
File Access Date/Time           : 2026:06:29 09:54:04+02:00
File Inode Change Date/Time     : 2026:06:29 09:53:51+02:00
File Permissions                : -rw-rw-rw-
File Type                       : TXT
File Type Extension             : txt
MIME Type                       : text/plain
MIME Encoding                   : us-ascii
Newlines                        : Windows CRLF
Line Count                      : 6
Word Count                      : 11
```

Nothing unusual in the metadata - the encoding is not hidden here.

---

### Step 5: View the File Content

```bash
cat chall_6925b2b575013_5f929f4f.txt
```

**Output**:

```
=== INTERCEPTED MESSAGE ===

MrebFrp{ebg13_vf_ernyyl_rnfl}

===========================
Hint: Caesar suka angka 13.
```

**Key observations**:
- The encrypted message is: `MrebFrp{ebg13_vf_ernyyl_rnfl}`
- The hint reads: *"Caesar suka angka 13"* - which is Indonesian for *"Caesar likes the number 13"*.
- This confirms we're dealing with a **Caesar cipher with a shift of 13** - also known as **ROT13**.

---

### Step 6: Decode the Message

ROT13 is a special case of the Caesar cipher where the alphabet is shifted by 13 positions. It's its own inverse, so applying ROT13 again decodes the text.

#### Method 1: Using Command Line

```bash
echo 'MrebFrp{ebg13_vf_ernyyl_rnfl}' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Output**:
```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, this command will reveal the complete flag.

**Explanation of the `tr` command**:
- `A-Za-z` - All uppercase and lowercase letters
- `N-ZA-Mn-za-m` - Maps A→N, B→O, ..., M→Z, N→A, ... (ROT13)

---

#### Method 2: Using CyberChef

1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: Paste the ciphertext:
   ```
   MrebFrp{ebg13_vf_ernyyl_rnfl}
   ```
3. **Recipe**: Add the `ROT13` operation
4. **Output**: The decoded flag appears instantly

![CyberChef Decode](../images/caesar-salad-2.png)

---

### Step 7: Understanding the Result

The decoded message is:

```
ZeroSec{<REDACTED>}
```

The inner text (`<REDACTED>`) reveals that the flag itself describes the cipher used!

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **Caesar Cipher**: A substitution cipher where each letter is shifted a fixed number of positions in the alphabet.
- **ROT13**: A specific Caesar cipher with a shift of 13. It's self-inverse (applying it twice returns the original text).
- **`tr` Command**: A Linux utility that translates or deletes characters - perfect for simple substitution ciphers.
- **Pattern Recognition**: The combination of letters, numbers, and curly braces in the format `{...}` immediately suggests a flag.

---

## 💡 Pro Tips

- ROT13 is often used in CTF challenges for easy decoding - it's a classic!
- The `tr` command is your best friend for simple substitution ciphers in the terminal.
- ROT13 only affects letters - numbers and symbols (`{`, `}`, `_`) remain unchanged.
- If you're unsure about the shift, try all 25 possible shifts and look for readable text.

---

## 🔗 Alternative Methods

### Python One‑Liner

```python
import codecs
cipher = "MrebFrp{ebg13_vf_ernyyl_rnfl}"
plain = codecs.decode(cipher, 'rot_13')
print(plain)
```

### Using `caesar` (if installed)

```bash
caesar -d -r 13 chall_6925b2b575013_5f929f4f.txt
```

---

## 🏁 Conclusion

This challenge demonstrates a classic Caesar cipher with a ROT13 shift. The hint explicitly tells us the key, making it straightforward to decode. The message reveals the flag, which itself references the simplicity of ROT13.

**Key takeaway**: Always read the hints - they often contain the exact solution! And remember that ROT13 is just a fun way to obscure text, not a secure encryption method.