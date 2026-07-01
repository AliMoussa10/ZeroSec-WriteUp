# 🔍 AMBASOLVE LOH YAH

## 📋 Challenge Description

Last night I was sent a strange message in the form of a picture from Mas Rusdi. When I looked at it, it turned out there was a hidden message from Mas Amba who was screaming back and forth in the middle of the night. It turned out that the voice had a sentence that looked strange. Can you help me to decipher Mas Amba's secret message that Mas Rusdi sent?

- **Category**: FORENSIC  
- **Difficulty**: HARD  
- **Points**: 500  

---

## 🧰 Tools Used

- `7z` - Extract compressed archives
- `file` - Identify file types
- `strings` - Extract printable character sequences
- `exiftool` - Read and manipulate metadata
- `pngcheck` - Validate PNG file integrity
- `xxd` - View and edit hexadecimal data
- `binwalk` - Analyze embedded files and data
- `zsteg` - Extract hidden data from PNG images
- `bc` - Command-line calculator
- Python - Custom decryption script

---

## 🔍 Complete Solution

### Step 1: Download and Extract

Download the file named `chall_695340679717f_6be60616.zip` from the challenge page.

Extract the compressed file:

```bash
7z x chall_695340679717f_6be60616.zip
```

**Expected output**:
```
...
Everything is Ok
```

This decompresses the archive and creates a file named `ambasolve.png`.

---

### Step 2: Basic File Inspection

Verify the file type:

```bash
file ambasolve.png
```

**Expected output**:
```
ambasolve.png: data
```

---

### Step 3: Search for Visible Text

```bash
strings ambasolve.png | grep -i "ZeroSec"
```

**Output**: (no results)

The flag isn't directly visible in the binary data.

---

### Step 4: Examine Metadata

```bash
exiftool ambasolve.png
```

**Output**:

```
ExifTool Version Number         : 13.55
File Name                       : ambasolve.png
Directory                       : .
File Size                       : 679 kB
File Modification Date/Time     : 2025:12:30 04:36:44+02:00
File Access Date/Time           : 2026:06:29 14:45:01+02:00
File Inode Change Date/Time     : 2026:06:29 14:44:05+02:00
File Permissions                : -rw-r--r--
Error                           : File format error
```

The `File format error` confirms the file is corrupted.

---

### Step 5: Validate with pngcheck

```bash
pngcheck -v ambasolve.png
```

**Output**:

```
zlib warning:  different version (expected 1.3.1, using 1.3.2)

File: ambasolve.png (765957 bytes)
  this is neither a PNG or JNG image nor a MNG stream
ERRORS DETECTED in ambasolve.png
```

The file is not recognized as a valid PNG.

---

### Step 6: Hexdump Analysis

```bash
xxd ambasolve.png | head
```

**Output**:

```
00000000: 8260 42ae 444e 4549 0000 0000 aa16 01a3  .`B.DNEI........
00000010: bd06 a8fd 0b81 000c 0602 0018 0c04 0030  ...............0
00000020: 1808 0060 3010 00c0 6020 0180 c040 0301  ...`0...` ...@..
00000030: 8080 0603 0100 0c06 0200 180c 0400 3018  ..............0.
00000040: 0800 6030 1000 c060 2001 80c0 4003 0180  ..`0...` ...@...
00000050: 8006 0301 000c 0602 0018 0c04 0030 1808  .............0..
00000060: 0060 3010 00c0 6020 0180 c040 0301 8080  .`0...` ...@....
00000070: 0603 0100 0c06 0200 180c 0400 3018 0800  ............0...
00000080: 6030 1000 c060 2001 80c0 4003 0180 8006  `0...` ...@.....
00000090: 0301 000c 0602 0018 0c04 0030 1808 0060  ...........0...`
```

```bash
xxd ambasolve.png | tail
```

**Output**:

```
000baf70: 1e5f d76d d559 7dfe 57e7 ec79 a803 e378  ._.m.Y}.W..y...x
000baf80: 477b 733d a4ef 1dd3 cf38 2220 2227 de3d  G{s=.....8" "'.=
000baf90: d1e7 c8ee 8886 e675 d9b7 33ce 1a22 6bd9  .......u..3.."k.
000bafa0: 2fff bfe7 ff0a 3e14 2850 a142 1012 e127  /.....>.(P.B...'
000bafb0: 1671 4494 8ed7 1874 cce1 42a2 9048 c483  .qD....t..B..H..
000bafc0: f509 e9ad 4c5e 8ebd 977a 0af4 e752 76af  ....L^...z...Rv.
000bafd0: bf20 258f 3adc 9669 7dec 9c78 5441 4449  . %.:..i}..xTADI
000bafe0: dfa7 0b00 43c1 d3e8 0000 0006 0838 0400  ....C........8..
000baff0: 0080 0700 0052 4448 490d 0000 000a 1a0a  .....RDHI.......
000bb000: 0d47 4e50 89                             .GNP.
```

**Key observation**:

| Position | Normal PNG | This File |
|----------|------------|-----------|
| Start | `89 50 4E 47` (PNG) | `44 4E 45 49` (DNEI) |
| End | `49 45 4E 44` (IEND) | `0D 47 4E 50 89` (GNP) |

The file starts with **DNEI** (reverse of IEND) and ends with **GNP** (reverse of PNG). The entire file is **byte-reversed**!

---

### Step 7: Fix the File

Since the file is byte-reversed, we need to reverse it back to normal.

#### Using Python

```python
# fix_png.py
data = open('ambasolve.png','rb').read()
open('fixed.png','wb').write(data[::-1])
```

**Run**:

```bash
python3 fix_png.py
```

---

### Step 8: Verify the Fixed File

```bash
pngcheck -v fixed.png
```

**Output**:

```
zlib warning:  different version (expected 1.3.1, using 1.3.2)

File: fixed.png (765957 bytes)
  chunk IHDR at offset 0x0000c, length 13
    1920 x 1080 image, 32-bit RGB+alpha, non-interlaced
  chunk IDAT at offset 0x00025, length 763871
    zlib: deflated, 32K window, default compression
  chunk IEND at offset 0xba810, length 0
  additional data after IEND chunk
ERRORS DETECTED in fixed.png
```

```bash
file fixed.png
```

**Output**:
```
fixed.png: PNG image data, 1920 x 1080, 8-bit/color RGBA, non-interlaced
```

The file is now a valid PNG image with dimensions 1920×1080.

---

### Step 9: Search for Hidden Data

```bash
strings fixed.png | grep -i "ZeroSec"
```

**Output**: (no results)

```bash
exiftool fixed.png
```

**Output**:

```
ExifTool Version Number         : 13.55
File Name                       : fixed.png
Directory                       : .
File Size                       : 766 kB
File Modification Date/Time     : 2026:06:29 15:00:41+02:00
File Access Date/Time           : 2026:06:29 15:00:52+02:00
File Inode Change Date/Time     : 2026:06:29 15:00:41+02:00
File Permissions                : -rw-r--r--
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 1920
Image Height                    : 1080
Bit Depth                       : 8
Color Type                      : RGB with Alpha
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
Warning                         : [minor] Trailer data after PNG IEND chunk
Image Size                      : 1920x1080
Megapixels                      : 2.1
```

---

### Step 10: Analyze with binwalk

```bash
binwalk fixed.png
```

**Output**:

```
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 1920 x 1080, 8-bit/color RGBA, non-interlaced
41            0x29            Zlib compressed data, default compression
763928        0xBA818         PNG image, 640 x 480, 8-bit/color RGB, non-interlaced
764052        0xBA894         Zlib compressed data, default compression
```

There is an embedded PNG image inside the main image!

---

### Step 11: Extract Hidden Data with zsteg

```bash
zsteg fixed.png
```

**Output**:

```
[?] 2029 bytes of extra data after image end (IEND), offset = 0xba818
extradata:0         .. file: PNG image data, 640 x 480, 8-bit/color RGB, non-interlaced
    00000000: 89 50 4e 47 0d 0a 1a 0a  00 00 00 0d 49 48 44 52  |.PNG........IHDR|
    00000010: 00 00 02 80 00 00 01 e0  08 02 00 00 00 ba b3 4b  |...............K|
    00000020: b3 00 00 00 47 74 45 58  74 43 6f 6d 6d 65 6e 74  |....GtEXtComment|
    00000030: 00 31 34 35 32 36 31 32  31 37 31 39 33 33 33 39  |.145261217193339|
    00000040: 37 30 30 30 39 32 32 37  34 31 30 38 31 31 34 36  |7000922741081146|
    00000050: 37 34 31 37 37 30 34 32  38 37 32 39 31 34 34 37  |7417704287291447|
    00000060: 32 35 36 34 35 34 30 34  31 39 38 39 33 33 37 33  |2564540419893373|
    00000070: e9 8f 94 3e 00 00 07 61  49 44 41 54 78 9c ed d5  |...>...aIDATx...|
    00000080: 31 01 00 20 0c c0 30 c0  bf e7 e1 82 1e 24 0a fa  |1.. ..0......$..|
    00000090: 75 cf cc 02 00 de 3a 75  00 00 fc c8 80 01 20 60  |u.....:u...... `|
    000000a0: c0 00 10 30 60 00 08 18  30 00 04 0c 18 00 02 06  |...0`...0.......|
    000000b0: 0c 00 01 03 06 80 80 01  03 40 c0 80 01 20 60 c0  |.........@... `.|
    000000c0: 00 10 30 60 00 08 18 30  00 04 0c 18 00 02 06 0c  |..0`...0........|
    000000d0: 00 01 03 06 80 80 01 03  40 c0 80 01 20 60 c0 00  |........@... `..|
    000000e0: 10 30 60 00 08 18 30 00  04 0c 18 00 02 06 0c 00  |.0`...0.........|
    000000f0: 01 03 06 80 80 01 03 40  c0 80 01 20 60 c0 00 10  |.......@... `...|
chunk:0:IHDR        .. file: Adobe Photoshop Color swatch, version 0, 1920 colors; 1st RGB space (0), w 0x438, x 0x806, y 0, z 0; 2nd RGB space (0), w 0, x 0, y 0, z 0
b2,r,lsb,xy         .. text: "UUUUUUUUUP"
b2,b,lsb,xy         .. text: "lZP:NI9>T"
b4,r,lsb,xy         .. text: "wveUDD332\"#4DVgx"
b4,b,lsb,xy         .. text: "ffUTC3\"\""
```

We can see in the `Comment` field there is an encoded text: `145261217193339700092274108114674177042872914472564540419893373`.

---

### Step 12: Decode the Hidden Number

```bash
echo "obase=16; 145261217193339700092274108114674177042872914472564540419893373" | bc | xxd -r -p
```

**Output**:
```
ZeroSec{<REDACTED>}
```

---

### Step 13: Python Alternative

```python
python3 << 'EOF'
secret = 145261217193339700092274108114674177042872914472564540419893373

# Convert to bytes (big-endian)
data = secret.to_bytes((secret.bit_length() + 7) // 8, 'big')

# Decode as UTF-8
flag = data.decode('utf-8', errors='ignore')
print(f"FLAG: {flag}")
EOF
```

**Output**:
```
FLAG: ZeroSec{<REDACTED>}
```

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

---

## 🧠 Key Concepts

- **Byte Reversal**: The entire file was reversed, corrupting the PNG header and footer.
- **PNG Structure**: PNG files start with `89 50 4E 47` and end with `49 45 4E 44` (IEND).
- **Hexdump Analysis**: Using `xxd` to inspect raw file data and identify corruption.
- **zsteg**: Tool for extracting hidden data from PNG images (LSB steganography).
- **Big Integer Encoding**: A large decimal number can represent binary data.

---

## 💡 Pro Tips

- When a PNG file won't open, always check the hexdump first.
- Look for reversed magic bytes (`DNEI` instead of `IEND`) - this indicates byte reversal.
- Use `zsteg` to extract LSB-steganographed data from PNG images.
- Numbers in metadata fields are often encoded data - try converting them to bytes.

---

## 🔗 Alternative Methods


```python
# One-liner to convert the number to flag
python3 -c "secret=145261217193339700092274108114674177042872914472564540419893373; print(secret.to_bytes((secret.bit_length()+7)//8,'big').decode())"
```

---

## 🏁 Conclusion

This challenge demonstrates a multi‑layer forensic investigation:

1. **File corruption**: The PNG was byte-reversed
2. **File repair**: Reversing the bytes restored the valid PNG
3. **Steganography**: Hidden data was extracted using `zsteg`
4. **Encoding**: A large integer was converted to bytes to reveal the flag

**Key takeaway**: Always examine the raw hex data when a file is corrupted - the structure often reveals the exact nature of the corruption!