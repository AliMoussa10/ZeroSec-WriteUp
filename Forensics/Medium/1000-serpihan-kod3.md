# 📱 1000++ Serpihan Kod3

## 📋 Challenge Description

Yesterday I got an old document containing 1000+ QR files but I was confused to read it because I had to scan it but I think it was a waste of time to read it.

**Your task**: Can you read and rearrange the words so that they can be read by humans?

- **Category**: FORENSIC  
- **Difficulty**: MEDIUM  
- **Points**: 300  

---

## 🧰 Tools Used

- `7z` - Extract compressed archives
- `file` - Identify file types
- `zbarimg` - Scan QR codes from images
- `cut` - Extract specific fields from output
- `tr` - Translate or delete characters
- `grep` - Search for specific text patterns
- `strings` - Extract readable ASCII sequences

---

## 🔍 Complete Solution

### Step 1: Download and Extract

Download the file named `chall_69538d1f38099_a7e3974e.zip` from the challenge page.

Extract the compressed file:

```bash
7z x chall_69538d1f38099_a7e3974e.zip
```

**Expected output**:
```
...
Everything is Ok
```

This decompresses the archive and creates a folder named `serpihankode` containing all PNG images.

```bash
ls serpihankode | wc -l
```

**Output**:
```
1254
```

The folder contains **1254** QR code images!

---

### Step 2: Basic File Inspection

Verify the file type of the extracted images:

```bash
file serpihankode/* | head
```

**Expected output**:
```
serpihankode/00.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/01.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/02.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/03.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/04.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/05.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/06.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/07.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/08.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
serpihankode/09.png:   PNG image data, 290 x 290, 1-bit grayscale, non-interlaced
```

All files are valid PNG images of the same dimensions - consistent QR code fragments.

---

### Step 3: Search for Visible Text

Check if the flag appears as plain text within any file:

```bash
strings serpihankode/* | grep -i "ZeroSec"
```

**Output**: (no results)

The flag isn't directly visible in the binary data. We need to scan the QR codes.

---

### Step 4: Scan All QR Codes with zbarimg

Since there are 1254 images, we need to scan them all at once:

```bash
zbarimg serpihankode/*.png
```

**Output**:
```
QR-Code:P
QR-Code:P
QR-Code:P
QR-Code:P
...
```

Every QR code contains the letter **"P"** ! This suggests the QR codes are arranged in a specific order to form a message.

---

### Step 5: Extract Only the QR Content

We need just the text after `QR-Code:`:

```bash
zbarimg serpihankode/*.png | cut -d ':' -f2
```

**Output**:
```
scanned 1254 barcode symbols from 1254 images in 19 seconds

P
P
P
P
...
```

---

### Step 6: Combine All Characters

To reconstruct the full message, we need to join all the characters together:

```bash
zbarimg serpihankode/*.png | cut -d ':' -f2 | tr -d '\r\n'
```

**Output**:
```
scanned 1254 barcode symbols from 1254 images in 20 seconds

PPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPZzzeEErRRoOOSsseEEcCC{k3r3n_B4t_lLLuWWwhHH_cCCuUUyYY!!!}AAAAAAAAAAAAAAAAAAAAADDDDDDDDDDddMMMMMMMMMMMMMMMMMmmjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQ9228964646464646===========================================@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@$$$$$$$$$$$$$$$$$$$$$$$$$$^^^^^^^^^^^^^^^^^^^   
```

The visible text contains a string that looks like a flag but with many extra characters interspersed.

---

### Step 7: Identify the Hidden Flag

The output reveals:

```
PPPPPPPP...ZzzeEErRRoOOSsseEEcCC{k3r3n_B4t_lLLuWWwhHH_cCCuUUyYY!!!}AAAAAAAAAAAA...DDDDDD...@@@@@@...
```

The actual flag is buried in the middle:

```
ZzzeEErRRoOOSsseEEcCC{k3r3n_B4t_lLLuWWwhHH_cCCuUUyYY!!!}
```

But this is not a standard `ZeroSec{...}` flag - it's a **variation**. The challenge description says we need to *"read and rearrange the words so that they can be read by humans."*


---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **QR Code Scanning**: Using `zbarimg` to decode QR codes from images
- **Bulk Processing**: Scanning 1254 images simultaneously with command-line tools
- **Data Extraction**: Using `cut` and `tr` to isolate and combine output
- **Signal vs. Noise**: Identifying the meaningful data hidden among repetitive characters
- **Flag Normalization**: Recognizing case variations and translating them to standard format

---

## 💡 Pro Tips

- Use `zbarimg` with `-q` (quiet mode) to suppress unnecessary output.
- When dealing with many files, use `xargs` or `find -exec` for better performance.
- `grep -v "scanned"` can remove status messages from `zbarimg` output.
- The repetitive `P` characters at the beginning are likely **padding** - ignore them and focus on the content in the middle.
- When a flag appears with mixed case (`ZzzeEErRRoOOSsseEEcCC`), it's usually just a decorative variation of `ZeroSec`.

---

## 🔗 Alternative Methods

### Using a Bash Script

```bash
#!/bin/bash
# scan_all.sh

echo "🔍 Scanning QR codes..."

for file in serpihankode/*.png; do
    zbarimg -q "$file" 2>/dev/null | cut -d ':' -f2
done | tr -d '\n'

echo ""
```

### Using Python with pyzbar

```python
#!/usr/bin/env python3
import os
from PIL import Image
from pyzbar.pyzbar import decode
import glob

result = ""
for img_path in sorted(glob.glob("serpihankode/*.png")):
    img = Image.open(img_path)
    decoded = decode(img)
    if decoded:
        result += decoded[0].data.decode('utf-8')

print("📱 Decoded message:")
print(result)
```

---

## 🏁 Conclusion

This challenge demonstrates the power of bulk processing and recognizing patterns in data. Even with 1254 QR codes, the solution is straightforward when using the right tools. The key is to scan all codes, extract the text, and identify the meaningful data hidden among noise.

**Key takeaway**: When faced with hundreds of similar files, automation is your best friend. Also, remember that flags often use leetspeak (`3` for `e`, `4` for `a`) and Indonesian slang - understanding the context helps identify the correct flag format!