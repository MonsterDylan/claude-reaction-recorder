# Reaction Recorder

A Claude app that films you while you watch, pause and react to a video. One MP4 comes out, with you, the video and both sounds already lined up.

**[Download the app file and the prompt](https://github.com/MonsterDylan/claude-reaction-recorder/releases/latest/download/reaction-recorder.zip)**

## What it does

- Your camera fills the frame. The video you're reacting to sits in a small window you can drag, resize, play and pause.
- Records wide (1920x1080) or vertical (1080x1920).
- Mixes your mic and the video's sound.
- Saves your take as you go, so a crash doesn't cost you the recording.
- Your recordings stay on your computer. The app doesn't upload them.
- After the first time, your camera and mic come on when you open the app. Close the app to turn them off.

## Set it up

You need the Claude desktop app (Mac or Windows) and a paid Claude plan.

1. Download the zip and unzip it.
2. Open the Claude desktop app, click the **Code** tab, and choose the unzipped folder.
3. Paste in everything from `prompt.txt` and send it.
4. Claude reads the file, tells you what it does, and asks before it turns on your camera and mic.
5. Open the page it makes and click **Install as app**.

## Good to know

- Built and tested on a Mac. Windows should work but hasn't been tested.
- "Install as app" is a beta feature. You need to be online and signed in to Claude to open the app.
- The page loads two things from the web: [Mediabunny](https://github.com/Vanilagy/mediabunny) 1.66.4 (MPL-2.0) from jsDelivr, which tidies up the MP4, and the Archivo font from Google Fonts.
- Only react to videos you have the right to use.

MIT License. Made by Dylan Watkins ([@dylan_j_watkins](https://instagram.com/dylan_j_watkins)) with Claude.
