---
Name: Box Office
Status: pwnd
Level: Medium
Category: Forensics
Resources: MP4 File
Link: https://tryhackme.com/room/sq2-box-office-4npjbgdt
---
# The Challenge
![](../../assets/thm_aoc26_box_office_00.png)

So what do we know:
- there is a video message from the Yeti we can download
- the flag format is **ABC-DEFGH**
- there is something hidden inside the video file that we need to find to get the flag

# Examining the video message

**File**: box_office.mp4
**Size**: 9.853.382 Bytes (~9.85MB)

There are now a few things we can do with the video message to find out more about where the flag is and how to get it:
- watching the video to see if there is any hidden message in the images of the video
- looking at the metadata of the video using the videoplayer itself or tools like `exiftool`
- extract hidden files in the video message using tools like `binwalk`
- using `strings`to see if the flag pattern is anywhere in the binary data or if there are any other information hidden

The first two options did not give us any valuable information so lets head over to extracting hidden files using `binwalk`

## Binwalk

First lets look at what `binwalk` finds
  ```bash
  binwalk box_office.mp4
  ```
![](../../assets/thm_aoc26_box_office_01.png)
We do find four possible signatures
- YAFFS filesystem (starting at 0x8DD9)
- JBOOT STAG header (starting at 0xAAF1B)
- QNX4 Boot Block (starting at 0x667E4E)
- JBOOT STAG header (starting at 0x8B873D)

The YAFFS header seems to be a false positive because when examining the data of the YAFFS filesystem region, there are certain MP4 structures to be found which indicate that binwalk just interpreted it as a possible YAFFS filesystem
```bash
xxd -s 0x667e4e -l 256 box_office.mp4
```
![](../../assets/thm_aoc26_box_office_02.png)
see the bytes like **sb/gp**, **roll**, **meta**, **mdat** etc.. All typical for MP4 files

Now what can we read from that? Lets look at the **mdat** part.
![](../../assets/thm_aoc26_box_office_04.png)
- the **mdat** data begins at offset **0x8E69**
- 4 bytes data for the size: **0x0095AE1E**
- 4 bytes date for the type: **0x6D646174** = **mdat**
- start of the **mdat** data is 0x8E69 and end of the **mdat** data is  **0x0096C87** (offset + size)
Now if we compare where the **mdat** begins and where it ends with the other found signatures we see that they are inside the **mdat** data which should give us the information that they might be false positive

## Leftover Data

But what does seem weird is that there is some bytes left at the end of the file
- file Size: 9.853.382 bytes
- end of **mdat**: 9.845.895 bytes
- difference: 7.487 bytes

Lets extract this part
```bash
dd if=box_office.mp4 of=rest.bin bs=1 skip=9845895 status=progress
```
and then look at it
```bash
strings -a rest.bin | less
```

## The hidden message

The first few rows are already very interesting
![](../../assets/thm_aoc26_box_office_03.png)
Seems like the Yeti left a hidden message for us in the video message
```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

# Overwriting the data
Lets create a copy of the video message first, so that in the case we do damage to it we still have the original one and can just create a copy of it again.
```bash
cp box_office.mp4 copy_box_office.mp4
```

Now, the message we found says something about **bending the first bytes** and **64 runes overwrite**. Also we have a **128 character** long hex string which is exactly **64 bytes**. This should give us the hint that we might should replace the first 64 bytes of the video file with these 64 bytes from the message.

But before we do that lets check if these bytes might mean anything when translating it from hex using cyberchef.
![](../../assets/thm_aoc26_box_office_05.png)
Looks like an ELF file header. Interesting.

Using any hex editor of our choice we can replace the first 64 bytes with the ELF file header.
![](../../assets/thm_aoc26_box_office_06.png)
Safe the file as **copy_box_office.elf**
```bash
file copy_box_office.elf
```
![](../../assets/thm_aoc26_box_office_07.png)
Since we have an executable here we can just execute it (after giving it the correct permissions using chmod +x copy_box_office.elf)
![](../../assets/thm_aoc26_box_office_08.png)

And look at that. There was a game hidden inside the video file.
To complete the game and get the code we are looking for you can either:
- play the game
- use AI to help you
