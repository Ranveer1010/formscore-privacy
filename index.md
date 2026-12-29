---
title: FormScore Privacy Policy
---

*Last updated: December 29, 2026*

FormScore ("the app") gives Taekwondo students automatic feedback on videos of their forms. This policy explains what information the app collects, how it is used, who it is shared with, and how you can delete it.

FormScore shows no ads, and it does not sell your information.

## 1. Information we collect

This section is about people with an account. Children under 13 use the app without one, and we don't collect information about them; see [section 8](#8-children).

**Account information**
- Your email address and password, used to create and sign in to your account. Passwords are handled by Firebase Authentication. The app developer cannot see your password.

**Profile information**
- Your name, belt rank, selected school (dojo) and its address, the form you are currently working on, and your dojo's form list (each form's name and YouTube link).

**Videos you submit for grading**
- When you choose a video from your photo library, it is graded on your iPhone. It is never uploaded. See [section 3](#3-how-your-video-is-handled) for what happens to it.

**Grading results**
- For each grading: the date, belt, form name, reference video link, scores, written feedback, recommended drills, stance measurements, and how many coach-chat messages you sent.

**Custom forms**
- The name and YouTube link of any custom reference form you choose to save to your library.

**Feedback you send**
- If you use "Send Feedback" in Settings, your message is stored along with your email address, account ID and the app version.

**Coach chat**
- The coach is an AI, not a person. Messages you type, together with that grading's form name, belt rank, scores and written feedback, are sent to Anthropic's Claude API to generate a reply. Your video, name and email are not sent. The app does not save chat messages; it only stores how many you sent.

## 2. Information that stays on your device

- **Face ID login:** if you turn this on, your email and password are saved in your iPhone's Keychain and unlocked with Face ID. Your Face ID data is handled entirely by iOS and is never available to the app.
- **Photo library:** the app asks for photo library access so you can pick a video. It only reads the video you choose.
- **Practice reminders:** these are local notifications scheduled on your device.
- **Widgets and Apple Watch:** a small summary (streak, practice dates, recent scores) is copied to your Home Screen widgets and your paired Apple Watch so they can display it.
- **Grading:** your video is graded on your iPhone. Google's MediaPipe software, which runs inside the app, finds your body position in each frame, and Apple's Vision framework detects kihaps (yells) from your lips. Only the picture is used, not the sound.
- **Measuring your dojo's form videos:** for forms found on YouTube, the app plays each reference video in a hidden player on your iPhone and measures it the same way. The frames are only held in memory while they are measured; no video is downloaded or saved. Only the resulting numbers (body positions, kihap timings, move count) are kept, on your device.

## 3. How your video is handled

1. Your video is read and graded on your iPhone. It is not uploaded anywhere.
2. After a successful grading, the temporary copy the app made on your iPhone is deleted. The original video in your photo library is never changed.

The app developer never receives your video.

## 4. How we use your information

- To grade your videos and show you feedback
- To show your history, progress charts, streak, widgets and watch data
- To enforce daily usage limits (gradings per day, chat messages per grading)
- To read and respond to feedback you send
- To show the developer and dojos how the app is being used (see [section 5](#5-who-we-share-it-with))

## 5. Who we share it with

The app relies on these services, and only shares information with them as needed to work:

- **Google Firebase** (Authentication and Cloud Firestore): stores your account, profile, grading history, custom forms and feedback. [Firebase privacy information](https://firebase.google.com/support/privacy)
- **Anthropic (Claude API):** only if you use the coach chat. Receives your chat messages and that grading's form name, belt rank, scores and written feedback, and returns replies. [Anthropic privacy policy](https://www.anthropic.com/legal/privacy)
- **Apple Maps:** when you search for your dojo, the zip code you type is sent to Apple's map service to find nearby schools. [Apple privacy policy](https://www.apple.com/legal/privacy/)
- **YouTube and your dojo's website:** after you pick a dojo, the app looks for its form videos by visiting the dojo's website and YouTube pages, including a YouTube search for the dojo's name and city. Reference videos are YouTube links, and the app loads them from YouTube to play or measure them. These sites see these visits like any other visit, including your IP address. No account information is sent to them.
- **Cloudflare (cdnjs):** the Flappy Bird waiting game loads part of its code from here. It sees this like any other visit, including your IP address. [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/)
- **Your dojo:** FormScore has a dashboard for dojos. If your dojo has a login for it, that login can access the profile (name, belt rank, dojo and its form list) and grading history of students who picked that dojo. The dashboard shows them as group charts. It doesn't give access to your email address, your password, your videos or what you typed in the coach chat.

The app developer can also see profiles, grading history and feedback messages, to run the app and see how it is used.

We do not sell your information or share it with advertisers. We do not use outside analytics or tracking tools.

## 6. How long we keep it

- **Videos:** the app's temporary copy is deleted right after a successful grading (see [section 3](#3-how-your-video-is-handled)).
- **Account, profile, grading history and custom forms:** kept until you delete them or delete your account.
- **Feedback messages:** kept until the developer deletes them.

## 7. Your choices and deleting your data

- **Settings > Reset Trends** deletes all of your grading history.
- **Settings > Delete Account** deletes your account, your profile, your grading history, your saved custom forms, and the Face ID login saved on your device.
- To have feedback messages you sent deleted, or to ask what information we hold about you, contact us (see [section 10](#10-contact)).
- You can turn off photo access, Face ID and notifications at any time in your iPhone's Settings app.

## 8. Children

FormScore may be used by Taekwondo students who are under 18.

Before someone can create an account, the app asks for their birth month and year. The date is only used on the phone to work out their age. It is not saved or sent to us. If they are under 13, the phone remembers only that.

**Children under 13 use FormScore without an account, after a parent or guardian allows it on the phone.** In that mode:

- We don't ask for a name, email address or dojo, and nothing about the child is sent to us, to their dojo or to the services in [section 5](#5-who-we-share-it-with).
- Videos are graded on the phone and never uploaded.
- The belt rank, scores, feedback and streak are only saved on that phone (and shown on its widgets and paired Apple Watch). The phone's own backups may include them.
- The coach chat, dojo search, YouTube links, feedback form and the Flappy Bird game are turned off.
- **Settings > Erase Everything and Leave** deletes all of it.

If you are a parent and believe your child has given us information, for example by creating an account, contact us and we will delete it.

## 9. Security

Information is sent over encrypted connections (HTTPS) and stored with Google's services. Each user's data is stored under their own account. No system is perfectly secure, but we take reasonable steps to protect your information.

## 10. Contact

Questions or requests about this policy:
**[ranveer.app.dev@gmail.com](mailto:ranveer.app.dev@gmail.com)**

## 11. Changes to this policy

If this policy changes, the "Last updated" date at the top will change. Significant changes will be noted in the app.
