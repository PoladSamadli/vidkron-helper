# Vidkron helper

A small free app for your computer. It finds and cuts short YouTube clips about your topic, so your [Vidkron](https://www.vidkron.com) videos show real footage instead of stock.

## Download

| Your computer | File |
| --- | --- |
| **Windows** 10 or 11 | [**Download for Windows**](https://github.com/PoladSamadli/vidkron-helper/releases/latest/download/vidkron-helper-windows-x64.zip) · 70 MB |
| **Mac with Apple chip** (M1 or newer) | [**Download for Apple chip**](https://github.com/PoladSamadli/vidkron-helper/releases/latest/download/vidkron-helper-macos-arm64.zip) · 90 MB |
| **Mac with Intel chip** | [**Download for Intel Mac**](https://github.com/PoladSamadli/vidkron-helper/releases/latest/download/vidkron-helper-macos-x64.zip) · 90 MB |
| **Linux** 64-bit | [**Download for Linux**](https://github.com/PoladSamadli/vidkron-helper/releases/latest/download/vidkron-helper-linux-x64.zip) · 100 MB |

Not sure which Mac? Apple menu › **About This Mac**. "Chip: Apple M…" is Apple chip, "Processor: Intel" is Intel.

**You need a Vidkron account to use it.** Vidkron is invite-only for now; you can [join the waitlist](https://www.vidkron.com/signup).

**Do you need the helper?** For Documentary, Top 10 and Explainer videos it makes them better. Doodle and Space videos are drawn, so they don't use it.

## Start it on Windows

**1. Unpack it.** Open your Downloads folder, right-click the zip and choose **Extract All…**, then **Extract**.

<img src="pictures/win-extract.png" width="330" alt="Right-click the zip file and choose Extract All">

**2. Start it.** In the new folder, double-click **vidkron-helper.exe**.

<img src="pictures/win-open.png" width="330" alt="The unpacked folder with vidkron-helper.exe marked">

**3. Windows shows a blue warning the first time.** Click the small words **More info**.

<img src="pictures/win-more.png" width="330" alt="Windows protected your PC, with More info marked">

**4. Click Run anyway.** ([Why is there a warning?](#why-does-my-computer-warn-me))

<img src="pictures/win-run.png" width="330" alt="The same window, now with a Run anyway button">

**5. Pair it.** A black window asks for a code. Open [vidkron.com/helper](https://www.vidkron.com/helper), sign in, click **Get a pairing code**, type the code into the black window and press **Enter**.

<img src="pictures/code.png" width="330" alt="The helper window asking for a pairing code">

When it says **running**, it works. Leave the window open while your videos are made; minimised is fine.

<img src="pictures/running.png" width="330" alt="The helper window saying Paired and running">

## Start it on a Mac

**1. Unpack and start.** Double-click the zip in Downloads. In the new folder, double-click **vidkron-helper**.

<img src="pictures/mac-open.png" width="330" alt="The unpacked folder with vidkron-helper marked">

**2. macOS stops it once.** Click **Done**, not Move to Bin.

<img src="pictures/mac-blocked.png" width="330" alt="vidkron-helper Not Opened, with Done marked">

**3. Allow it.** Open **System Settings › Privacy & Security**, scroll down to **Security**, click **Open Anyway** and enter your Mac password. The button stays for about an hour; if it is gone, double-click the helper again.

<img src="pictures/mac-privacy.png" width="330" alt="Privacy and Security settings with Open Anyway marked">

**4. Pair it.** A Terminal window asks for a code. Open [vidkron.com/helper](https://www.vidkron.com/helper), sign in, click **Get a pairing code**, type it into Terminal and press **Return**.

## Start it on Linux

```
unzip vidkron-helper-linux-x64.zip
cd vidkron-helper-linux-x64 && ./vidkron-helper
```

Then type the pairing code from [vidkron.com/helper](https://www.vidkron.com/helper).

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The window opens and closes at once | Unpack the whole zip first, then start the helper from the new folder. |
| That code is wrong or expired | A code works once, for 10 minutes. Get a new one. |
| yt-dlp or ffmpeg is missing or was blocked | Unpack the zip again. If your antivirus removed a file, restore it there. |
| Sign in to confirm you're not a bot | YouTube is limiting your connection for a while. Your video uses stock footage instead. Try again tomorrow. |
| This computer is no longer paired | Start the helper again and type a new code. |

Still stuck? Write to support@vidkron.com with a photo of the helper window.

## What it does on your computer

It searches YouTube, takes preview pictures, and cuts clips of at most 60 seconds for your own videos. It only calls out to Vidkron; nothing connects to your computer.

**To remove it:** delete the folder and the file `.vidkron-helper.json` in your user folder. Nothing else was installed.

### Why does my computer warn me?

Windows and macOS warn about every app without a paid signing certificate, and we don't have one yet. To check that your download is the real file, compare it with `SHA256SUMS.txt` on the [release page](https://github.com/PoladSamadli/vidkron-helper/releases/latest).

Includes [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense) and [ffmpeg](https://ffmpeg.org) (LGPL). Build details are in each zip.
