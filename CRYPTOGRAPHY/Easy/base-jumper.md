# 🧩 Base Jumper

## 📋 Challenge Description

We intercepted this message from an adversary's network. It looks like a jumble of random letters, but it ends with an equals sign (=). You know what to do.

**Cipher**: `WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259`

- **Category**: CRYPTOGRAPHY  
- **Difficulty**: Easy  
- **Points**: 50  

---

## 🧰 Tools Used

- `echo` - Output text to the terminal
- `base64` - Encode/decode Base64 data
- **CyberChef** - Online tool for data transformation

---

## 🔍 Complete Solution

### Step 1: Identify the Encoding

The ciphertext provided is:

```
WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259
```

**Key observations**:
- The string is composed of **uppercase and lowercase letters**, **numbers**, and ends with an equals sign (`=`)
- The `=` padding character is a strong indicator of **Base64 encoding**
- The pattern `WmVyb1` is a known Base64 encoding of `ZeroS` - a strong clue!

---

### Step 2: Decode the Message

#### Method 1: Using Command Line

```bash
echo 'WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259' | base64 -d
```

**Output**:
```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, this command will reveal the complete flag.

---

#### Method 2: Using CyberChef

1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: Paste the ciphertext:
   ```
   WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259=
   ```
3. **Recipe**: Add the `From Base64` operation
4. **Output**: The decoded flag appears instantly

![CyberChef Decode](../images/base-jumper.png)

---

### Step 3: Understanding the Result

The decoded message is:

```
ZeroSec{<REDACTED>}
```


This is actually a **teaching moment** - the flag itself tells us that Base64 is **encoding, not encryption**!

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **Base64 Encoding**: A binary-to-text encoding scheme that represents binary data in an ASCII string format using 64 characters (`A-Z`, `a-z`, `0-9`, `+`, `/`).
- **Padding**: The `=` character at the end of Base64 strings indicates that the original data length is not a multiple of 3 bytes.
- **Encoding vs. Encryption**: 
  - **Encoding** is reversible without a key - it just transforms data format.
  - **Encryption** requires a key to decrypt.
  - Base64 is **encoding**, not encryption!
- **Pattern Recognition**: Base64 strings often end with `=` and contain a mix of alphanumeric characters.

---

## 💡 Pro Tips

- Base64 strings **always** use characters from the set `A-Z`, `a-z`, `0-9`, `+`, `/`, and `=`.
- A string ending with `=` is almost certainly Base64.
- You can quickly test if a string is Base64 by decoding it - if the output is readable, it's likely Base64.
- Use `base64 -d` on Linux/macOS or `certutil -decode` on Windows.
- Remember: `echo` automatically adds a newline. Use `echo -n` if you want to avoid trailing newline issues.

---

## 🔗 Alternative Methods

### Python One‑Liner

```python
import base64
cipher = "WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259"
print(base64.b64decode(cipher).decode())
```

### PowerShell

```powershell
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("WmVyb1NlY3tiYXNlNjRfaXNfbm90X2VuY3J5cHRpb259"))
```

### Online Tools

- [CyberChef](https://gchq.github.io/CyberChef/) - Recipe: `From Base64`
- [Base64 Decode](https://www.base64decode.org/)

---

## 🏁 Conclusion

This simple challenge demonstrates the importance of recognizing common encoding patterns. The `=` padding and the mix of characters immediately point to Base64, and decoding reveals the flag in plain text.

**Key takeaway**: Base64 is **not** secure encryption - it's just a way to represent binary data as text. Anyone with a decoder can read it!