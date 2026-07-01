# 🦈 Shark_Attack

## 📋 Challenge Description

We've successfully intercepted network communications between the hacker and their server. There appears to be suspicious data transfer, but the traffic is mixed in with normal browsing activity.

**Your task**: Analyze this packet capture file (.pcap), discover the secret communications, and obtain the flags.

**Recommended Tools**: Wireshark

- **Category**: FORENSIC  
- **Difficulty**: HARD  
- **Points**: 300  

---

## 🧰 Tools Used

- `file` - Identify PCAP file type
- `strings` - Extract readable ASCII sequences
- `grep` - Search for specific text patterns
- `exiftool` - Inspect metadata
- `xxd` - View and edit hexadecimal data
- `dd` - Low-level data manipulation
- `Wireshark` - GUI tool for analyzing network traffic
- `tshark` - Command-line Wireshark tool
- `pcapfix` - Repair corrupted pcap files

---

## 🔍 Complete Solution

### Step 1: Download and Prepare

Download the file named `chall_6925b49b47e86_6a39e64e.pcap` from the challenge page.

---

### Step 2: Basic File Inspection

First, verify the file type and general information:

```bash
file chall_6925b49b47e86_6a39e64e.pcap
```

**Expected output**:
```
chall_6925b49b47e86_6a39e64e.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 262144)
```

The file is a network packet capture (PCAP) that needs analysis using network forensics tools.

---

### Step 3: Analyze with Wireshark

Open the file in Wireshark:

```bash
wireshark chall_6925b49b47e86_6a39e64e.pcap
```

![Image](../images/shark-attack-1.png)

**Error encountered**:

```
The capture file appears to be damaged or corrupt. 
(pcap: File has 2070111571-byte packet, bigger than maximum of 262144)
```

This error indicates the capture file contains a packet header claiming a size of 2,070,111,571 bytes, which exceeds the maximum supported by the current Wireshark/libpcap version. This is typically caused by file corruption (often from transferring the file via FTP in ASCII mode instead of Binary) or a malformed packet header.

---

### Step 4: Search for Visible Text

Check if the flag appears as plain text within the file:

```bash
strings chall_6925b49b47e86_6a39e64e.pcap | grep -i "ZeroSec"
```

**Output**:

```
Flag: ZeroSec{<REDACTED>}
```

The flag is immediately visible using `strings` - it's stored as plain text in the packet payload.

---

### Step 5: Examine Metadata

```bash
exiftool chall_6925b49b47e86_6a39e64e.pcap
```

**Output**:

```
ExifTool Version Number         : 13.50
File Name                       : chall_6925b49b47e86_6a39e64e.pcap
Directory                       : .
File Size                       : 195 bytes
File Modification Date/Time     : 2026:06:28 17:16:26+02:00
File Access Date/Time           : 2026:06:28 17:16:43+02:00
File Inode Change Date/Time     : 2026:06:28 17:16:37+02:00
File Permissions                : -rw-rw-rw-
File Type                       : PCAP
File Type Extension             : pcap
MIME Type                       : application/vnd.tcpdump.pcap
PCAP Version                    : PCAP 2.4
Byte Order                      : Little-endian (Intel, II)
Link Type                       : BSD Loopback
Time Stamp                      : 2024:01:11 07:07:54.444680+02:00
```

Notice that the file size is only **195 bytes**, which is unusually small for a PCAP file. This confirms we're dealing with a minimal capture containing only a few packets.

---

### Step 6: Hexdump Analysis

```bash
xxd chall_6925b49b47e86_6a39e64e.pcap
```

**Output**:

```
00000000: d4c3 b2a1 0200 0400 0000 0000 0000 0000  ................
00000010: 0000 0400 0100 0000 aa77 9f65 08c9 0600  .........w.e....
00000020: 7900 0000 7900 0000 000c 2926 7e9c 0050  y...y.....)&~..P
00000030: 56c0 0008 0800 4500 006b 1a2b 4000 4006  V.....E..k.+@.@.
00000040: 78ca c0a8 0105 c0a8 010a 0050 c351 395e  x..........P.Q9^
00000050: 8682 1509 0e0b 5018 faf0 8305 0000 4854  ......P.......HT
00000060: 5450 2f31 2e31 2032 3030 204f 4b0d 0a53  TP/1.1 200 OK..S
00000070: 6572 7665 723a 205a 6572 6f53 6572 7665  erver: ZeroServe
00000080: 720d 0a43 6f6e 7465 6e74 2d54 7970 653a  r..Content-Type:
00000090: 2074 6578 742f 706c 6169 6e0d 0a0d 0a46   text/plain....F
000000a0: 6c61 673a 205a 6572 6f53 6563 7b70 6163  lag: ZeroSec{<REDACTED>
000000b0: 6b65 745f 6e65 7665 725f 6c69 655f 7463  <REDACTED>
000000c0: 707d 0a                                  <REDACTED>}.
```

**Analysis of the hexdump**:

- **Offset 0x00-0x1F**: Standard PCAP global header (`d4 c3 b2 a1` = magic number, version 2.4)
- **Offset 0x20**: `79 00 00 00` - **capture length (caplen) = 121 bytes** (0x79)
- **Offset 0x24**: `79 00 00 00` - **original packet length (len) = 121 bytes** (0x79)
- **Offset 0x2C-0x3F**: Packet header (timestamp, caplen, len)
- **Offset 0x40-0xC0**: Packet payload containing HTTP response

**The Problem**: The caplen and len are both set to 121 (0x79), but the actual packet data extends to 155 bytes. This mismatch causes Wireshark to read a truncated packet and then interpret the remaining bytes as a new (corrupted) packet header, leading to the "2070111571-byte packet" error.

---

### Step 7: Attempt Automated Repair with pcapfix

```bash
pcapfix -d chall_6925b49b47e86_6a39e64e.pcap
```

**Output**: 

`pcapfix` attempts to repair the file but may not fully resolve the length mismatch.

> **Note**: If pcapfix completes but the file still shows the same error, manual correction is required.

---

### Step 8: Manually Repair the Packet Headers

The packet length values need to be corrected to match the actual packet size (155 bytes = 0x9B in hexadecimal).

```bash
# Backup the original file
cp chall_6925b49b47e86_6a39e64e.pcap chall_original.pcap

# Correct caplen (capture length) at offset 0x20
printf "\x9b\x00\x00\x00" | dd of=chall_6925b49b47e86_6a39e64e.pcap bs=1 seek=32 count=4 conv=notrunc

# Correct len (original packet length) at offset 0x24
printf "\x9b\x00\x00\x00" | dd of=chall_6925b49b47e86_6a39e64e.pcap bs=1 seek=36 count=4 conv=notrunc
```

**Explanation**:
- `0x20` (32 decimal) - Offset of caplen in the packet record
- `0x24` (36 decimal) - Offset of len in the packet record
- `0x9B` (155 decimal) - Correct packet size (121 bytes original + 34 extra bytes)

---

### Step 9: Verify the Repaired File

```bash
xxd chall_6925b49b47e86_6a39e64e.pcap | head -5
```

**Expected output**:

```
00000000: d4c3 b2a1 0200 0400 0000 0000 0000 0000  ................
00000010: 0000 0400 0100 0000 aa77 9f65 08c9 0600  .........w.e....
00000020: 9b00 0000 9b00 0000 000c 2926 7e9c 0050  ..........)&~..P
00000030: 56c0 0008 0800 4500 006b 1a2b 4000 4006  V.....E..k.+@.@.
00000040: 78ca c0a8 0105 c0a8 010a 0050 c351 395e  x..........P.Q9^
```

The caplen and len fields are now `9b 00 00 00` (155 bytes), matching the actual packet size.

---

### Step 10: Open in Wireshark

```bash
wireshark chall_6925b49b47e86_6a39e64e.pcap
```

**Result**: The file now opens without errors. There is a single packet - an HTTP response. Click on it to view the full HTTP payload in the packet details pane.

![Image](../images/shark-attack-2.png)


---

### Step 11: Extract the Flag from Wireshark

1. In Wireshark, select the only packet
2. Expand the **Hypertext Transfer Protocol** section
3. View the **Line-based text data** containing the flag

**Alternative**: Extract the flag directly from the hexdump:

```bash
strings chall_6925b49b47e86_6a39e64e.pcap | grep -i "ZeroSec"
```

**Output**:

```
Flag: ZeroSec{<REDACTED>}
```

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **PCAP Structure**: PCAP files consist of a global header followed by zero or more packet records. Each packet record has a header (timestamp, caplen, len) and the packet data.
- **caplen vs len**: `caplen` is the number of bytes captured; `len` is the original packet size. If `caplen < len`, the packet was truncated. If `caplen > len`, the header is corrupted.
- **Hexadecimal Editing**: Using `dd` to patch binary data at specific offsets is a powerful forensic technique.
- **Network Forensics**: Analyzing PCAP files requires understanding packet structure and knowing how to repair corrupted captures.

---

## 💡 Pro Tips

- Always verify PCAP integrity with `xxd` before jumping into Wireshark.
- When Wireshark reports a "packet larger than maximum," it's almost always a corrupted length field.
- Transfer PCAP files using **Binary mode** (SFTP, SCP, or FTP Binary) to avoid ASCII mode corruption.
- Use `strings` as a quick win - often the flag is plainly visible.
- `pcapfix` can repair many common PCAP issues, but manual editing may be required for complex corruption.

---

## 🔗 Alternative Methods

### Using Python to Repair the PCAP

```python
#!/usr/bin/env python3
import struct

with open('chall_6925b49b47e86_6a39e64e.pcap', 'rb') as f:
    data = bytearray(f.read())

# Correct packet length at offset 0x20 (caplen) and 0x24 (len)
new_len = 0x9B  # 155 bytes

# Write new length values (little-endian)
for offset in [0x20, 0x24]:
    data[offset:offset+4] = struct.pack('<I', new_len)

with open('repaired.pcap', 'wb') as f:
    f.write(data)

print("✅ PCAP repaired successfully!")
```

---

## 🏁 Conclusion

This challenge demonstrates the importance of understanding PCAP file structure and being able to manually repair corrupted packet captures. By analyzing the hexdump, identifying the length field mismatch, and using `dd` to patch the corrupted bytes, we restored the file and extracted the flag.

**Key takeaway**: When PCAP files fail to open, don't give up - the data is usually still there, just hidden behind a few corrupted bytes that need fixing!