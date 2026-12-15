<div align="center">

<img src="images/icon.png" width="96" alt="">

# Clipper

**Clips and edits for YouTube Shorts, made on your own PC.**

Paste a link, or just describe the edit you want. Clipper finds the moments, cuts them to vertical,<br>
adds captions or text on the beat, and lets you check everything before it goes anywhere.

[**Download for Windows**](https://github.com/Enes-Kalayci/clipper/releases/latest/download/ClipperSetup.exe) · [What's new](https://github.com/Enes-Kalayci/clipper/releases) · [Questions](#questions)

<img src="images/demo.gif" width="620" alt="Three vertical clips with captions that light up word by word, each in its own font and colours">

</div>

## Four ways to make something

| | |
|---|---|
| **Talking** | Finds the strong moments in podcasts, interviews and streams from what is being said |
| **Gameplay** | Finds the loud, hectic moments and puts the facecam on top of the game |
| **Trailer** | Cuts on the scene changes, keeps subtitles that are already in the video, and translates the ones that aren't |
| **Edit** | Cuts the best shots to the beat of a song, with flashes, zooms, shakes and text that pops in on the hits |

<img src="images/clipper.png" alt="Checking clips one at a time: a big preview, the clips in a strip beside it, and Keep and Skip buttons">

## New: describe an edit

Type what you want, like *"a cool emotional Spider-Man edit about Gwen"*. Clipper asks a few quick questions about
whatever is unclear, like which movies or what feeling it should end on. Then it searches YouTube, watches the videos,
picks the right moments and downloads only those seconds, never whole movies or episodes. It can find the song for
you too.

Edits made this way use other people's scenes and music, so they are **just for you**. They go into your
**My edits** folder and Clipper never publishes them.

<img src="images/edit.png" width="720" alt="An edit described in a chat, with two questions from Clipper and answers to tap, and the song set to Find a song on YouTube">

## What else it does

- **Checks with you first.** You go through the clips one at a time and press **Keep** or **Skip**, or K and X on the keyboard. Publish sends the ones you kept.
- **Home shows what needs you**, like a clip to submit to a campaign before its 30 minutes run out, and what Clipper is busy with.
- **Changes save by themselves.** A new look or text shows in the preview straight away while Clipper remakes the clip.
- **Publishes to YouTube** with one button, with a daily limit so you never post too much.
- **Paid campaigns.** Paste a Content Rewards campaign link and Clipper reads the brief, saves the rules, hashtags, ad label and logo, and downloads the campaign's videos into their own folder.
- **Watches channels for you.** Add YouTube channels you may clip, and Clipper makes clips from their new videos in the background, also when its window is closed.
- **Gets only the part you need.** Put the times after a link, like `https://youtube.com/watch?v=... 1:02:10-1:04:30`.
- **Every clip gets its own look.** Fonts and colours that fit what is on screen, or pick a mood yourself.
- **AI that watches the video** to choose the best moments, where each one ends, and the titles. You can use Google Gemini's free plan.

<img src="images/home.png" alt="Home: what needs you, what Clipper is working on, and a box to paste a link">

<img src="images/look.png" width="300" alt="Choosing a mood for a clip, shown as tiles in their own fonts and colours">

## Install it

1. Download [`ClipperSetup.exe`](https://github.com/Enes-Kalayci/clipper/releases/latest/download/ClipperSetup.exe) and open it.
2. Windows may say that it protected your PC. Click **More info** and then **Run anyway**. See [below](#why-does-windows-warn-me) for why.
3. Open Clipper. The first time, it downloads the video and speech tools, with a progress bar.

**You need** 64-bit Windows 10 or 11 and up to 5 GB of free space. An Nvidia graphics card makes it faster, but it works
without one. The download is about 220 MB, or 1.5 GB with Nvidia support, plus a speech model the first time you make clips.

## Make your first clip

1. Paste a link, or drop a video file into Clipper.
2. Choose what kind of video it is and click **Make clips**. For an edit, choose **Edit**, describe it or paste the videos, and pick a song.
3. Go to **To check**. Watch each clip, fix the words, the length or the look, and press **Keep** or **Skip**.
4. Press **Publish** for the clips you kept, after connecting YouTube in **Settings**. Or download them.

## Questions

#### Why does Windows warn me?

Clipper isn't signed with a paid certificate, so Windows doesn't know who made it. If your antivirus reacts, please
[open an issue](https://github.com/Enes-Kalayci/clipper/issues) with its name and what it said. You don't have to turn it off.

#### Are my videos sent anywhere?

Making clips and edits happens on your own PC. Something is only sent when you use a feature that needs it:

- **Publishing** sends the clip to [Upload-Post](https://www.upload-post.com), which puts it on your YouTube channel.
- **The AI**, if you turn it on, gets a small, low quality copy of the video, a few pictures and what is said, so it can pick moments and write titles. With Google Gemini that goes to Google.
- **Describing an edit** sends your description and answers to the AI, and searches YouTube.

Clipper also goes online to download videos, songs, tools and updates.

#### Does it cost anything?

Clipper is free. Publishing uses your own Upload-Post account, and the AI uses your own key. Both have free plans
with limits. On Gemini's free plan, one described edit uses about 8 of your daily requests.

#### How do I update it?

Clipper tells you when there is a new version. Click **Update** and it does the rest. Your clips and settings stay.

#### How do I remove it?

Uninstall it in Windows like any other program. It asks before it deletes any clips.

#### Which videos can I use?

Only publish clips of videos you made yourself, campaign footage, or videos you have permission to use. Edits from
movie scenes or songs found on YouTube stay in **My edits**, for you only.

## Something wrong?

Open **Settings**, click **Open the log**, and [tell me what happened](https://github.com/Enes-Kalayci/clipper/issues).
Read the log before you share it, because it can contain names of your files.

<sub>Made by Enes Kalayci. Built on FFmpeg, faster-whisper, yt-dlp, OpenCV and other open source projects.</sub>
