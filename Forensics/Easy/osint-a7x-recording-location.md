# 🎸 OSINT - A7X Recording Location

## 📋 Challenge Description

A legendary American metal band known by the acronym **A7X**. One of their albums features a very iconic opening track, often identified as the band's identity. The album is commonly known as *Nightmare*.

**Your task**: Find the name of the city where the album was recorded.

- **Category**: Forensics  
- **Difficulty**: Easy  
- **Points**: 50  

---

## 🔍 Complete Solution

### Step 1: Identify the Album and Band

A quick search with the keywords `Nightmare a7x album` immediately leads to the Wikipedia page for the album.

**Search results**:

> *Nightmare* is the fifth studio album by the American heavy metal band **Avenged Sevenfold**, released on July 23, 2010 through Warner Bros. Records. Produced by Mike Elizondo, the album debuted at number one on the Billboard 200 and was certified Platinum in the United States and Canada.

**Key details**:
- **Genre**: Heavy metal / Hard rock
- **Length**: 66:46
- **Singles**: "Nightmare", "Welcome to the Family", "So Far Away", "Buried Alive"
- **Tracklist**: Includes 11 songs, headlined by the title track and the 11-minute epic "Save Me"

---

### Step 2: Find the Recording Locations

Scrolling through the [Wikipedia page](https://en.wikipedia.org/wiki/Nightmare_(Avenged_Sevenfold_album)), we find a section detailing the **recording studios**:

- **The Pass** - located in **<REDACTED>**, California
- **Phantom Studios** - located in **Westlake Village**, California (a suburb of <REDACTED>)

The mixing was handled by Andy Wallace at a different location, but the question specifically asks for the **recording** city.

---

### Step 3: Determine the Expected City

The challenge asks for a single city.  
Although the album was recorded in two different places, one of them (The Pass) is in the city of **<REDACTED>**. This is the answer typically accepted for such challenges.

> **Note**: If the flag format replaces spaces with underscores.

---

## ✅ Final Result

```
ZeroSec{<REDACTED>}
```

> **Note**: The actual flag is redacted here. In the real challenge, following these steps will reveal the complete flag.

---

## 🧠 Key Concepts

- **OSINT (Open Source Intelligence)**: Using public sources (Wikipedia, search engines) to collect information.
- **Keyword Research**: Associating the band name and album title to quickly access relevant data.
- **Cross‑verification**: Confirming details via multiple sources (e.g., other sites like Metal Archives or Discogs) to avoid mistakes.

---

## 💡 Pro Tips

- Use quotes in your search (`"Avenged Sevenfold" "Nightmare" "recording"`) to narrow results.
- Wikipedia album pages almost always contain studio and location information.
- If the answer is a city, double‑check the spelling, capitalization, and any special characters (spaces, hyphens) to match the flag format.
- Some CTF platforms expect the answer in lowercase or with underscores instead of spaces - always check the hint or challenge description.

---

## 🔗 Alternative Sources

If you can't find the information on Wikipedia, you can:

- Check the band's official website or the album's dedicated page.
- Look for interviews where band members discuss the recording process.
- Use music databases like **Discogs** or **Metal Archives**.
- Search for "Nightmare recording sessions" or "Avenged Sevenfold Nightmare studio".

---

## 🏁 Conclusion

This easy OSINT challenge demonstrates the importance of effectively using online resources to answer a simple but precise question. The key is to use the right keywords and verify the details carefully.

**Key takeaway**: A good Wikipedia search often solves music‑related puzzles quickly. Always remember to check the studio information section on album pages - it's a goldmine for this type of challenge!