# 🐱 SI BOBBY ISTANA - CTF

## 📋 Challenge Description

> Hey, I'm Bobby. The best hacker's cat. My master will give you a top score to whoever finds him.
>
> He keeps everything inside me that is not visible on the surface.
>
> My master is very expressive with his many random signs, but they have hidden meanings.
>
> There is one sentence that is useful for you to use, so that it becomes the key.
>
> The signs are many and varied. It's not easy to decipher them without this magical sentence.
>
> I hope you are observant and careful in looking at it.

**Task**: Find out Bobby's master's cell phone number.

**Flag Format**: `ZeroSec{CTF_08xxxxxx}`

- **Category**: FORENSIC  
- **Difficulty**: Easy  
- **Points**: 130  

---

## 🧰 Tools Used

- `7z` – Extract compressed archives
- `file` – Identify file types
- `strings` – Extract printable character sequences
- `exiftool` – Read and manipulate metadata
- **CyberChef** – Online data transformation tool
- **TXTMoji** – Online emoji cipher decoder
- **UserFinder** – OSINT username search tool
- **Nexfil** – OSINT username search tool

---

## 🔍 Complete Solution

### Step 1: Download and Extract

Download the file named `challenge_69b40bc09371c_773c3a2a.zip` from the challenge page.

Extract the compressed file:

```bash
7z x challenge_69b40bc09371c_773c3a2a.zip
```

**Expected output**:
```
...
Everything is Ok
```

This decompresses the archive and creates a file named `Pi7_edited-620765387-295401085-ab80a44e-e09f-4526-ac99-e3b24918b224.jpeg`.

---

### Step 2: Analyze the Clues

| Clue | Meaning |
|---|---|
| **"Bobby"** | The cat keeps "everything not visible on the surface" → hidden data |
| **"Random signs with hidden meanings"** | Metadata contains encoded information |
| **"One sentence that will be the key"** | A password/phrase is needed to decode |
| **"The signs are many and varied"** | Multiple layers of encoding |

---

### Step 3: Basic File Inspection

Verify the file type:

```bash
file Pi7_edited-620765387-295401085-ab80a44e-e09f-4526-ac99-e3b24918b224.jpeg
```

**Expected output**:
```
Pi7_edited-620765387-295401085-ab80a44e-e09f-4526-ac99-e3b24918b224.jpeg: JPEG image data, Exif standard: [TIFF image data, big-endian, direntries=3, manufacturer="wihebat" and this is also strong], baseline, precision 8, 338x338, components 3
```

---

### Step 4: Examine Metadata

```bash
exiftool Pi7_edited-620765387-295401085-ab80a44e-e09f-4526-ac99-e3b24918b224.jpeg
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : Pi7_edited-620765387-295401085-ab80a44e-e09f-4526-ac99-e3b24918b224.jpeg
Directory                       : .
File Size                       : 7.4 kB
File Modification Date/Time     : 2026:03:02 07:51:16+02:00
File Access Date/Time           : 2026:06:29 13:18:06+02:00
File Inode Change Date/Time     : 2026:06:29 13:12:56+02:00
File Permissions                : -rw-r--r--
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
Exif Byte Order                 : Big-endian (Motorola, MM)
Make                            : "wihebat" and this is also strong
Artist                          : "Joko" Is powerfull words
Warning                         : Invalid EXIF text encoding for UserComment
User Comment                    : 8J+Yq/Cfkarwn5G38J+ZhvCfkZjwn5Go8J+YsvCfkbLwn5GV8J+RkfCfkaXwn5G48J+RkvCfmLLwn5Gm8J+RtPCfmYnwn5i48J+Zh/CfkbPwn5mC8J+Yt/CfkZjwn5mF8J+Rk/CfmLPwn5iz8J+ZhvCfkZTwn5Gi8J+RuvCfkaTwn5G68J+RlfCfkbHwn5GR8J+RsfCfmYbwn5G28J+Rq/CfkbPwn5Gm8J+YtPCfkbjwn5Go8J+RlfCfkbfwn5Gt8J+RmvCfmYjwn5mN8J+YtfCfkbLwn5Gu
JFIF Version                    : 1.01
Resolution Unit                 : inches
X Resolution                    : 72
Y Resolution                    : 72
Image Width                     : 338
Image Height                    : 338
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 338x338
Megapixels                      : 0.114
```

**Key observations**:

| Field | Value | Meaning |
|-------|-------|---------|
| **Make** | `"wihebat" and this is also strong` | First clue → "wihebat" |
| **Artist** | `"Joko" Is powerfull words` | Second clue → "Joko" |
| **User Comment** | Base64-encoded string | Contains hidden emoji data |

---

### Step 5: Decode the User Comment

The `User Comment` field contains a Base64-encoded string. Let's decode it.

#### Method 1: Using CyberChef

1. Go to [CyberChef](https://gchq.github.io/CyberChef/)
2. **Input**: Paste the User Comment:
   ```
   8J+Yq/Cfkarwn5G38J+ZhvCfkZjwn5Go8J+YsvCfkbLwn5GV8J+RkfCfkaXwn5G48J+RkvCfmLLwn5Gm8J+RtPCfmYnwn5i48J+Zh/CfkbPwn5mC8J+Yt/CfkZjwn5mF8J+Rk/CfmLPwn5iz8J+ZhvCfkZTwn5Gi8J+RuvCfkaTwn5G68J+RlfCfkbHwn5GR8J+RsfCfmYbwn5G28J+Rq/CfkbPwn5Gm8J+YtPCfkbjwn5Go8J+RlfCfkbfwn5Gt8J+RmvCfmYjwn5mN8J+YtfCfkbLwn5Gu
   ```
3. **Recipe**: Add `From Base64` operation
4. **Output**: A sequence of emojis:

![Image](../images/si-bobby-istana---ctf.png)

#### Method 2: Using Command Line

```bash
echo '8J+Yq/Cfkarwn5G38J+ZhvCfkZjwn5Go8J+YsvCfkbLwn5GV8J+RkfCfkaXwn5G48J+RkvCfmLLwn5Gm8J+RtPCfmYnwn5i48J+Zh/CfkbPwn5mC8J+Yt/CfkZjwn5mF8J+Rk/CfmLPwn5iz8J+ZhvCfkZTwn5Gi8J+RuvCfkaTwn5G68J+RlfCfkbHwn5GR8J+RsfCfmYbwn5G28J+Rq/CfkbPwn5Gm8J+YtPCfkbjwn5Go8J+RlfCfkbfwn5Gt8J+RmvCfmYjwn5mN8J+YtfCfkbLwn5Gu' | base64 -d
```

**Output**:
```
😫👪👷🙆👘👨😲👲👕👑👥👸👒😲👦👴🙉😸🙇👳🙂😷👘🙅👓😳😳🙆👔👢👺👤👺👕👱👑👱🙆👶👫👳👦😴👸👨👕👷👭👚🙈🙍😵👲👮
```

---

### Step 6: Decode the Emoji Cipher

The emoji sequence is an encrypted message. Using the clues from the metadata:

- **Key 1**: `wihebat` (from Make field)
- **Key 2**: `Joko` (from Artist field)

Combine them to get the key: **`Jokowihebat`**

#### Using TXTMoji

1. Go to [TXTMoji](https://txtmoji.com/)
2. **Ciphertext**: Paste the emoji sequence
3. **Key**: Enter `Jokowihebat`
4. **Mode**: Emoji cipher decryption

**Output**:

![Image](../images/si-bobby-istana---ctf-2.png)

The decrypted message reveals the username: **`<REDACTED>`**

---

### Step 7: OSINT Investigation

Now we need to find the phone number associated with this username. Use OSINT tools:

#### Using UserFinder

```bash
git clone https://github.com/mishakorzik/UserFinder
cd UserFinder
bash UserFinder.sh
```

#### Using Nexfil

```bash
pip install nexfil
nexfil -u  <REDACTED>
```

---

### Step 8: Find the Phone Number

Visit the Instagram profile:

```
instagram.com/<REDACTED>
```

**Instagram Bio**:
```
@t.me/<REDACTED> for transactions
Mr. Bobby's cell phone number: <REDACTED>
```

The cell phone number is directly visible in the Instagram profile bio!

![Image](../images/si-bobby-istana---ctf-3.png)
---

## ✅ Final Result

```
ZeroSec{CTF_<REDACTED>}
```

> **Note**: The actual phone number and flag are redacted here. In the real challenge, following these steps will reveal the complete flag.


---

## 🧠 Key Concepts

- **Metadata Forensics**: Analyzing EXIF data to find hidden information.
- **Base64 Encoding**: Decoding binary data from text representation.
- **Emoji Cipher**: Using emojis as a substitution cipher with a key.
- **OSINT (Open Source Intelligence)**: Gathering information from public sources.
- **Username Correlation**: Finding associated accounts across platforms.

---

## 💡 Pro Tips

- Always check EXIF metadata first – it often contains hidden clues.
- Combine multiple clues to form a single key (e.g., `wihebat` + `Joko` = `Jokowihebat`).
- Use OSINT tools to find associated accounts and profiles.
- Check social media bios for direct information.

---

## 🏁 Conclusion

This challenge demonstrates a multi‑step forensic and OSINT investigation:

1. Extracting hidden data from image metadata
2. Decoding Base64 to reveal emoji ciphertext
3. Decrypting emojis using a key derived from metadata
4. Performing OSINT to locate the target's online presence
5. Finding the phone number in a social media profile

**Key takeaway**: Information is often hidden in plain sight across multiple layers and platforms. Being observant and using the right tools is essential!