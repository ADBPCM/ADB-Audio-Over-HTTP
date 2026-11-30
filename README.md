# ADB-Audio-Over-HTTP
aka
# Audio Stream Source

Application for capturing audio and retransmitting over http(s)

## How to use

** By downloading and/or using the app you are agreeing to the license, privacy, terms and conditions. **

Audio Stream Source streams the sound playing on your Android phone or Mac to other devices on the same Wi-Fi network or device over https.

### Android

You need Android 12 or later.

1. Install Shizuku from https://shizuku.rikka.app/download/ or from the play store and start it by following the steps in the Shizuku app. After the phone restarts, start Shizuku again.
2. Copy `AudioStreamSource1-0.apk` to your phone and open it to install. If asked, allow installs from that source.
3. Open Audio Stream Source and tap I Agree.
4. Tap Start server. When asked, tap Continue and allow Shizuku access. A QR code appears once the server is running.
5. Choose the Network, Protocol and Format settings and then tap `Start Server`. Copy the URL or tap `open local client app`.
6. Open the stream in your app by pasting the url or saving the url in the app pop-up. Start or resume your stream.

### Mac

You need macOS 13 or later.

1. Download the Audio Stream for Mac Apple Silicon.zip and extract it. Copy `Audio Stream Source.app` to your Applications folder and open it. If macOS blocks it, go to System Settings > Privacy & Security and click Open Anyway.
2. Click Accept & Continue.
3. Under Source, choose All Mac System Audio, or choose Specific App and pick the app.
4. Click Start Server. The first time, macOS asks for Screen & System Audio Recording permission. Turn it on for Audio Stream Source in System Settings, then click Start Server again. A QR code appears once the server is running. Use the url to access the audio stream on any supported application.

### Listen

To listen on a phone, scan the QR code with its camera to open the stream in a receiver app that supports `pcmhttps://` links or copy and past the link in your supported app. To listen on a computer, use the Copy curl | ffplay button and run the command in a terminal on a computer with FFmpeg installed or open the url to access the audio stream on any supported application(such as VLC).
