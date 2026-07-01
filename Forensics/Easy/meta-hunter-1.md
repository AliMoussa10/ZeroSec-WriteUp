# 🕵️ Meta Hunter

## 📋 Challenge Description

An informant sent this landscape photo as proof of the meeting location. However, he claims the coordinates are hidden within the photo's **"soul."** 

**Assignment**: Don't be fooled by the image. Examine its metadata.

- **Category**: Forensics  
- **Difficulty**: Easy  
- **Points**: 50  

---

## 🧰 Tools Used

- `file` - Determine file type
- `strings` - Extract printable character sequences
- `grep` - Text search utility for filtering output
- `exiftool` - Read and manipulate metadata

---

## 🔍 Complete Solution

### Step 1: Download and Prepare

Download the file named `chall_6925b5aaa125b_878269fe.jpg` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type to confirm it's a valid image:

```bash
file chall_6925b5aaa125b_878269fe.jpg
```

**Expected output**:
```
chall_6925b5aaa125b_878269fe.jpg: JPEG image data, JFIF standard 1.01, aspect ratio, density 1x1, segment length 16, Exif Standard: [TIFF image data, big-endian, direntries=1, description=ZeroSec{<REDACTED>}], baseline, precision 8, 400x400, components 3
```

> **Observation**: The `file` command already reveals something interesting in the Exif description field - a potential flag!

---

### Step 3: Search for Visible Text

Check if the flag appears as plain text within the file:

```bash
strings chall_6925b5aaa125b_878269fe.jpg | grep -i "ZeroSec"
```

**Output**: 
```
ZeroSec{<REDACTED>}
```

The flag is present as a readable string, confirming it's stored in the metadata.

---

### Step 4: Examine Metadata in Detail

For a complete view of all metadata fields, use `exiftool`:

```bash
exiftool chall_6925b5aaa125b_878269fe.jpg
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_6925b5aaa125b_878269fe.jpg
Directory                       : .
File Size                       : 3.8 kB
File Modification Date/Time     : 2026:06:24 21:23:04+02:00
File Access Date/Time           : 2026:06:28 14:58:38+02:00
File Inode Change Date/Time     : 2026:06:24 21:23:15+02:00
File Permissions                : -rw-rw-rw-
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.01
Resolution Unit                 : None
X Resolution                    : 1
Y Resolution                    : 1
Exif Byte Order                 : Big-endian (Motorola, MM)
Image Description               : ZeroSec{<REDACTED>}
Image Width                     : 400
Image Height                    : 400
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 400x400
Megapixels                      : 0.160
```

🎯 **Key point**: The `Image Description` field contains the flag. This field is often used for captions or notes, making it a common hiding spot for metadata challenges.

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **Metadata**: Data about data - information embedded within files that describes properties like author, date, camera settings, and custom comments.
- **Exif (Exchangeable Image File Format)**: A standard for storing metadata in image files, particularly JPEG and TIFF.
- **Image Description**: A metadata field intended for captions or descriptions - often overlooked but can contain hidden messages.
- **`exiftool`**: A powerful command-line tool for reading, writing, and manipulating metadata across hundreds of file types.

---

## 💡 Pro Tips

- Use `exiftool -a -u` to display **all** metadata, including duplicate and unknown tags that might be hidden.
- Always check the `Image Description`, `Comment`, `Artist`, and `Copyright` fields - these are common hiding spots.
- If the flag isn't visible with a basic `strings` scan, try using `exiftool -b -ImageDescription` to extract only that specific field.
- Remember that metadata can be added or modified with `exiftool -ImageDescription="Your Text" file.jpg`.

---

## 🔗 Alternative Methods

If `exiftool` is not available, you can use:

```bash
# Using identify from ImageMagick
identify -verbose chall_6925b5aaa125b_878269fe.jpg | grep -i "description"

# Using exiv2
exiv2 -p a chall_6925b5aaa125b_878269fe.jpg

# Using jhead (simpler, for JPEG only)
jhead -v chall_6925b5aaa125b_878269fe.jpg
```

For GUI-based inspection, online tools like [exifdata.com](https://exifdata.com) or [metapicz.com](https://metapicz.com) can also display metadata.

---

## 🔗 Additional Resources

You can also use online tools to analyze steganography in images:

- [AperiSolve](https://www.aperisolve.com/) - Online steganography analysis tool

---

## 🏁 Conclusion

This challenge demonstrates how easily information can be hidden in plain sight within image metadata. By using simple command-line tools like `strings` and `exiftool`, we can extract valuable data that might otherwise go unnoticed.

**Key takeaway**: When analyzing files in CTF challenges, always examine the metadata.