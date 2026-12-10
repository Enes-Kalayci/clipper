<div align="center">

<img src="images/icon.png" width="96" alt="">

# Clipper

**Turn long videos into captioned vertical clips, on your own PC.**

[**Download for Windows**](https://github.com/Enes-Kalayci/clipper/releases/latest/download/ClipperSetup.exe) · [What's new](https://github.com/Enes-Kalayci/clipper/releases)

<img src="images/demo.gif" width="620" alt="Three vertical clips with captions that light up word by word, each in its own font and colours">

</div>

## What it does

You give it a video. Clipper finds the best moments, cuts them to vertical, adds captions and shows you the result. You
check every clip, change what you want, and publish it to YouTube with one button.

| | |
|---|---|
| **Talking** | Finds strong moments in podcasts, interviews and streams from what is being said |
| **Gameplay** | Finds the loud, hectic moments and can put the facecam on top of the game |
| **Trailer** | Cuts on the scene changes, where the talking and the music take a break |

- Captions that light up word by word, in ten fonts and any colour
- Follows the person who is talking, so nobody ends up outside the picture
- Does several videos in a row while you do something else
- Saves hashtags, rules and ad labels for paid campaigns
- Writes titles for you with AI, if you want it to

<img src="images/clipper.png" alt="Clipper with three finished clips ready to check">

## Install it

1. Download [`ClipperSetup.exe`](https://github.com/Enes-Kalayci/clipper/releases/latest/download/ClipperSetup.exe) and open it.
2. Windows may say that it protected your PC. Click **More info** and then **Run anyway**. See [below](#why-does-windows-warn-me) for why.
3. Open Clipper. The first time, it downloads the video and speech tools, with a progress bar.

**You need** 64-bit Windows 10 or 11 and up to 5 GB of free space. An Nvidia graphics card makes it faster, but it works
without one. The download is about 220 MB, or 1.5 GB with Nvidia support, plus a speech model the first time you make clips.

## Make your first clip

1. Paste a link, or drop a video file into Clipper.
2. Choose what kind of video it is and click **Make clips**.
3. Watch the clips. Fix the words, the length or the look.
4. Download them, or connect YouTube in **Settings** and publish from Clipper.

<img src="images/look.png" width="300" alt="Choosing a mood, font and colours for one clip, with a preview">

## Questions

#### Why does Windows warn me?

Clipper isn't signed with a paid certificate, so Windows doesn't know who made it. If your antivirus reacts, please
[open an issue](https://github.com/Enes-Kalayci/clipper/issues) with its name and what it said. You don't have to turn it off.

#### Are my videos sent anywhere?

Making clips happens on your own PC. Something is only sent when you use a feature that needs it:

- **Publishing** sends the clip to [Upload-Post](https://www.upload-post.com), which puts it on your YouTube channel.
- **AI titles with Google Gemini** send four pictures from each clip and what is said in it to Google.

Clipper also goes online to download videos, tools and updates.

#### Does it cost anything?

Clipper is free. Publishing uses your own Upload-Post account, which has a free plan with a monthly limit.

#### How do I update it?

Clipper tells you when there is a new version. Click **Update** and it does the rest. Your clips and settings stay.

#### How do I remove it?

Uninstall it in Windows like any other program. It asks before it deletes any clips.

#### Which videos can I use?

Only clip videos you made yourself or have permission to use.

## Something wrong?

Open **Settings**, click **Open the log**, and [tell me what happened](https://github.com/Enes-Kalayci/clipper/issues).
Read the log before you share it, because it can contain names of your files.

<sub>Made by Enes Kalayci. Built on FFmpeg, faster-whisper, yt-dlp, OpenCV and other open source projects.</sub>
