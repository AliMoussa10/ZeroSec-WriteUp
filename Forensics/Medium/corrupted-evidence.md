# 🖼️ Corrupted_Evidence

## 📋 Challenge Description

Agent, we recovered this image file from a burned hard drive. The operating system won't open it and says *"File format not supported."* Our technical team suspects the header is missing or corrupted. Could you perform a hex scan to repair it and see what it contains?

**File Status**: Corrupted Header

- **Category**: FORENSIC  
- **Difficulty**: MEDIUM  
- **Points**: 150  

---

## 🧰 Tools Used

- `file` - Identify file types
- `strings` - Extract readable ASCII sequences
- `grep` - Search for specific text patterns
- `exiftool` - Inspect metadata
- `binwalk` - Analyze embedded files and data
- `pngcheck` - Validate PNG file integrity
- `xxd` - View and edit hexadecimal data
- `hexedit` - Interactive hex editor
- `tesseract` - OCR (Optical Character Recognition)

---

## 🔍 Complete Solution

### Step 1: Download and Prepare

Download the file named `chall_6925b39a59185_d6330ff9.png` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type:

```bash
file chall_6925b39a59185_d6330ff9.png
```

**Expected output**:
```
chall_6925b39a59185_d6330ff9.png: data
```

The file is identified as generic `data` - a strong indication that the header is corrupted or missing.

---

### Step 3: Search for Visible Text

Check if the flag appears as plain text within the file:

```bash
strings chall_6925b39a59185_d6330ff9.png | grep -i "ZeroSec"
```

**Output**: (no result)

If no results appear, the flag is not stored as plain text and further analysis is required.

---

### Step 4: Examine Metadata

```bash
exiftool chall_6925b39a59185_d6330ff9.png
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_6925b39a59185_d6330ff9.png
Directory                       : .
File Size                       : 2.3 kB
File Modification Date/Time     : 2026:06:28 15:53:11+02:00
File Access Date/Time           : 2026:06:28 15:53:31+02:00
File Inode Change Date/Time     : 2026:06:28 15:53:22+02:00
File Permissions                : -rw-rw-rw-
Error                           : File format error
```

The `Error: File format error` message confirms the file is malformed. Metadata inspection alone won't solve this - we need to examine the raw hex data.

---

### Step 5: Analyze with binwalk

```bash
binwalk chall_6925b39a59185_d6330ff9.png
```

**Output**:

```
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
41            0x29            Zlib compressed data, default compression
```

`binwalk` finds zlib compressed data at offset 0x29, which is characteristic of PNG files (the IDAT chunk uses zlib compression).

---

### Step 6: Validate with pngcheck

```bash
pngcheck -v chall_6925b39a59185_d6330ff9.png
```

**Output**:

```
File: chall_6925b39a59185_d6330ff9.png (2266 bytes)
  this is neither a PNG or JNG image nor a MNG stream
ERRORS DETECTED in chall_6925b39a59185_d6330ff9.png
```

`pngcheck` fails, confirming the file is not recognized as a valid PNG.

---

### Step 7: Hexdump Analysis

```bash
xxd chall_6925b39a59185_d6330ff9.png | head
```

**Output**:

```
00000000: 0000 0000 0000 0000 0000 000d 4948 4452  ............IHDR
00000010: 0000 0258 0000 0064 0802 0000 00d5 23d9  ...X...d......#.
00000020: 7400 0008 a149 4441 5478 9ced dc6d 8c5d  t....IDATx...m.]
00000030: 451d c7f1 3367 e63c ecf2 2001 9514 6b6c  E...3g.<.. ...kl
00000040: 1034 bcf2 01df 60d4 48b0 4f96 9a6a 218a  .4....`.H.O..j!.
00000050: 692a c6a2 85c6 486a 7da0 56ab 42d8 961a  i*....Hj}.V.B...
00000060: 45d3 b4b4 4053 a5da d84a 8b2d 8442 d117  E...@S...J.-.B..
00000070: 1865 8186 4883 be21 c417 50cb 0b9f 4aa4  .e..H..!..P...J.
00000080: e79c 9933 67cc dcbd db6e efbd fbd0 75d3  ...3g....n....u.
00000090: 7633 df4f 36cd dd3d 3373 fe67 9a9c dfce  v3.O6..=3s.g....
```

**Analysis of the hexdump**:

- **Offset 0x00**: Eight null bytes (`00 00 00 00 00 00 00 00`) - these should be the PNG signature.
- **Offset 0x08**: `00 00 00 0D` - this is the IHDR chunk length (13 bytes), correctly positioned.
- **Offset 0x0C**: `49 48 44 52` - this is the ASCII string "IHDR", correctly positioned.

The file has the IHDR chunk at the correct offset, but the PNG signature (first 8 bytes) is missing and replaced with null bytes.

### 📊 PNG File Structure Reference

**PNG signature (8 bytes)**:

```
89 50 4E 47 0D 0A 1A 0A
```

This translates to:
- `89` - Non-ASCII byte to prevent misinterpretation as text
- `50 4E 47` - "PNG" in ASCII
- `0D 0A` - Windows-style line ending (CRLF)
- `1A` - DOS end-of-file marker
- `0A` - Unix line ending (LF)

**Chunk structure**:
- **Length** (4 bytes) - Size of the chunk data
- **Type** (4 bytes) - Chunk type (e.g., IHDR, IDAT, IEND)
- **Data** (variable) - Chunk-specific data
- **CRC** (4 bytes) - Checksum for error detection

---

### Step 8: Repair the Header

We need to replace the first 8 bytes with the correct PNG signature.

```bash
hexedit chall_6925b39a59185_d6330ff9.png
```

In the hex editor, modify the first 8 bytes from `00 00 00 00 00 00 00 00` to `89 50 4E 47 0D 0A 1A 0A`.

**After modification**:

```bash
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
```

Save the changes by pressing `Ctrl+X`, then `Y` to confirm.

---

### Step 9: Verify the Repaired File

```bash
pngcheck -v chall_6925b39a59185_d6330ff9.png
```

**Output**:

```
File: chall_6925b39a59185_d6330ff9.png (2266 bytes)
  chunk IHDR at offset 0x0000c, length 13
    600 x 100 image, 24-bit RGB, non-interlaced
  chunk IDAT at offset 0x00025, length 2209
    zlib: deflated, 32K window, default compression
  chunk IEND at offset 0x008d2, length 0
No errors detected in chall_6925b39a59185_d6330ff9.png (3 chunks, 98.7% compression).
```

✅ **Success!** The file is now a valid PNG image with dimensions 600×100 pixels.

---

### Step 10: View the Image

```bash
display chall_6925b39a59185_d6330ff9.png
```

Or use `feh`, `eog`, or any image viewer.

---

### Step 11: Extract Text (if needed)

If the image contains text, use OCR:

```bash
tesseract chall_6925b39a59185_d6330ff9.png output.txt
cat output.txt
```

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **File Signatures (Magic Bytes)**: Every file format has a unique header that identifies its type. For PNG, it's `89 50 4E 47 0D 0A 1A 0A`.
- **Chunk Structure**: PNG files are organized into chunks - IHDR (header), IDAT (image data), and IEND (end marker).
- **Hex Editing**: Manually modifying binary data to repair corrupted files.
- **Forensics Workflow**: Use `file` → `xxd` → identify signature → repair → verify with `pngcheck`.

---

## 💡 Pro Tips

- Always verify file signatures with `xxd -l 16` to inspect only the first 16 bytes.
- Use `pngcheck -v` to validate PNG integrity - it will tell you exactly what's wrong.
- `hexedit` is safer than `vim` for binary files; `ghex` is a GUI alternative.
- Keep a list of common file signatures handy for quick reference.
- After repair, always run validation tools to confirm the fix worked.

---

## 🔗 Alternative Methods

If `hexedit` is not available:

### Using `dd` and `echo`

```bash
# Create a file with the PNG signature
echo -ne "\x89\x50\x4e\x47\x0d\x0a\x1a\x0a" > header.bin

# Concatenate the header with the rest of the file
cat header.bin <(tail -c +9 chall_6925b39a59185_d6330ff9.png) > repaired.png
```

### Using Python

```python
with open('chall_6925b39a59185_d6330ff9.png', 'rb') as f:
    data = f.read()

# PNG signature
header = b'\x89\x50\x4e\x47\x0d\x0a\x1a\x0a'

# Replace first 8 bytes
fixed = header + data[8:]

with open('repaired.png', 'wb') as f:
    f.write(fixed)
```

---

## 🏁 Conclusion

This challenge demonstrates the importance of understanding file structures and using hex analysis to repair corrupted data. By identifying the missing PNG signature and restoring it with a hex editor, we recovered the image and revealed its hidden contents.

**Key takeaway**: When a file's header is corrupted, the data is still there - it just needs the right magic bytes to be recognized. Always inspect the raw hex data when standard tools fail!