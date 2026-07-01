# 🕵️ Meta Hunter 2

## 📋 Challenge Description

This image was taken from the hacker's hideout. However, what we need isn't the image itself, but the data left behind.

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

Download the file named `chall_692555a224eda_72fc81a2.jpg` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type to confirm it's a valid image:

```bash
file chall_692555a224eda_72fc81a2.jpg
```

**Expected output**:
```
chall_692555a224eda_72fc81a2.jpg: JPEG image data, Exif standard: [TIFF image data, big-endian, direntries=1, description=ZeroSec{<REDACTED>}], baseline, precision 8, 2560x1970, components 3
```

> **Observation**: The `file` command already reveals something interesting in the Exif description field - a potential flag!

---

### Step 3: Search for Visible Text

Check if the flag appears as plain text within the file:

```bash
strings chall_692555a224eda_72fc81a2.jpg | grep -i "ZeroSec"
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
exiftool chall_692555a224eda_72fc81a2.jpg
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_692555a224eda_72fc81a2.jpg
Directory                       : .
File Size                       : 505 kB
File Modification Date/Time     : 2026:06:24 21:24:52+02:00
File Access Date/Time           : 2026:06:28 15:18:31+02:00
File Inode Change Date/Time     : 2026:06:24 21:25:04+02:00
File Permissions                : -rw-rw-rw-
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
Exif Byte Order                 : Big-endian (Motorola, MM)
Image Description               : ZeroSec{<REDACTED>}
Image Width                     : 2560
Image Height                    : 1970
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 2560x1970
Megapixels                      : 5.0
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
identify -verbose chall_692555a224eda_72fc81a2.jpg | grep -i "description"

# Using exiv2
exiv2 -p a chall_692555a224eda_72fc81a2.jpg

# Using jhead (simpler, for JPEG only)
jhead -v chall_692555a224eda_72fc81a2.jpg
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