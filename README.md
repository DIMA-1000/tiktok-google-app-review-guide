# TikTok and Google app review: problems you may run into, and platform rules to check

![TikTok and Google review problems](cover.png)

Hi everyone. Getting an app approved by TikTok or Google is easy to get wrong. Here is what to prepare, from the demo videos to the screens and permissions, so you don't lose weeks on a second try.

While building our plugins, we also found mistakes: places where we did not follow the rules of **LinkedIn, Xero, QuickBooks, WhatsApp, Meta, Google Search Console, Klaviyo, Mailchimp, Omnisend, eBay or Supabase**.

None of them were dramatic. But if you use these platforms, check your own project.

**In this article:** [TikTok](#tiktok) · [Google](#google-youtube-and-other-google-user-data) · [Platform rules](#platform-rules-worth-checking) · [Official pages](#official-pages)

> Checked on December 29, 2026. Rules change, so read the official pages before you submit. This is not official advice from any platform.

## TikTok

Start with the demo videos. The reviewer sees your app through them, so it pays to plan them before you press record.

### How long it takes

- **App review:** several days to two weeks.
- **Direct Post audit** (needed for public posts): a separate step. I found no stated time.

### Requirements

**Demo videos**

- At least 1, at most 5.
- Up to 50 MB each.
- Show the whole flow and every product and scope you selected.
- If your app was never approved, record in Sandbox.
- The domain in the video must match the website URL you submit.

**Website**

- You need a real, complete website.
- Privacy Policy and Terms links must be visible without opening a menu.

**Posting screen**

- Show the creator's nickname and a preview.
- No default for "who can view".
- Comment, Duet and Stitch unchecked.
- Commercial content disclosure off.
- Music Usage Confirmation line before the publish button.

### Where it is easy to go wrong

- Before the audit, no more than 5 users can post in 24 hours.
- A screen recording gets big fast. One of ours was 173 MB.
- Until the audit, posts are visible to the author only. The account must also be private when posting.
- A scope you selected but did not show can delay the review. Remove what you don't need.
- A landing page or a login page is not enough as a website.

### A five-video set, one topic each

Five is a limit, not a requirement. Your set depends on your features.

#### 1. Login and publish

Home page with Privacy and Terms → connect TikTok → TikTok's permission screen → account name → your own video → review screen → settings with no defaults → content disclosure → consent → Publish → status → the post in TikTok.

**How:** one screen recording on the computer.

#### 2. Draft upload

- **Computer:** pick a video → send to TikTok drafts → confirm → status.
- **Phone:** TikTok notification → video opens in the editor → leave without posting.

**How:** record the computer part and the phone part separately. Then join them into one file.

#### 3. Commercial Music Library

Pick country and genre → preview → choose a track → publish → show the post with the track name.

**How:** record on the computer with sound on, so the preview can be heard.

#### 4. Stats and disconnect

Followers → list of your public videos with numbers → the same video in TikTok → disconnect the account.

**How:** before recording, publish at least one public video from the TikTok app.

#### 5. Photo and scheduled post

2–3 of your own photos → a photo post has only the Comment toggle → set a time → confirm → show the published post.

**How:** record, then cut out the waiting.

### How to record

You don't need special software. Your computer and your phone can already do it.

- **Windows:** `Win + Alt + R` (Xbox Game Bar) starts and stops recording.
  - Files go to `Videos\Captures`.
  - It records the app window, not the whole desktop.
- **Android:** use "Screen record" in the quick settings panel. The file appears in your gallery.
- **iPhone:** add "Screen Recording" to Control Center and tap it to start. The video is saved to Photos.
- **Before you start:** turn on Do Not Disturb and close anything private. No emails, passwords or keys on screen.

### How to join computer and phone parts

Some demos need both screens: you click on the computer, then show what arrived on the phone. Put both parts into one file, so one story takes one of your five slots.

No command line? Clipchamp on Windows can put the two clips on one timeline. Or use ffmpeg:

```
ffmpeg -i computer.mp4 -i phone.mp4 -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30[a];[1:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30[b];[a][b]concat=n=2:v=1:a=0[v]" -map "[v]" -c:v libx264 -crf 20 -pix_fmt yuv420p -movflags +faststart draft.mp4
```

This command makes a video without sound.

### How to make a file smaller

Compress a copy and keep the original:

```
ffmpeg -i original.mp4 -vf fps=30 -c:v libx264 -crf 20 -maxrate 2500k -bufsize 5000k -pix_fmt yuv420p -c:a aac -b:a 64k -movflags +faststart small.mp4
```

With this, our 173 MB recording became 9 MB, and the text stayed sharp.

## Google (YouTube and other Google user data)

Google also wants a demo video, and this one lives on YouTube.

If your demo has a computer part and a phone part (for example, two screen recordings), join them **before** you upload. YouTube Studio's editor can't merge two videos into one.

### How long it takes

- **Brand verification:** often a few minutes, can be 2–3 business days.
- **Sensitive scopes:** up to 10 days.
- **Restricted scopes:** several weeks, and a security assessment may be required.

### Requirements

**Demo video**

- Upload it to YouTube as Unlisted and paste the link into the form.
- Show the full OAuth grant flow in English.
- The consent screen must show your app name.
- The address bar must show your OAuth client ID.
- Show what every sensitive or restricted scope does.

**Domain and privacy**

- Before requesting data access, verify your domain in Search Console and publish branding.
- Keep the Privacy Policy on the same domain.
- Explain in it what you do with Google user data.

### Where it is easy to go wrong

- The address bar with the client ID is cropped or unreadable. Record the whole browser window.
- You ask for wide scopes. Ask for the narrowest ones and justify each.
- You request data access before the branding is published.

## Platform rules worth checking

These are the places we are adjusting in our own project. Your project may have the same.

### Data and AI (LinkedIn, Xero, QuickBooks)

- LinkedIn limits even using its Marketing API data as AI input.
- Xero and Intuit ban training AI models on data from their APIs.
- Check this before you connect an AI.

### Messaging (WhatsApp, Meta)

- WhatsApp requires opt-in.
- WhatsApp messaging limits are shared by all numbers in a business portfolio.
- Meta's `HUMAN_AGENT` tag is for manual replies by a person, not for bots.

### Video specs

Frame rate, size and format limits differ between platforms, and between organic posts and ads. Check them before uploading.

### API limits (for example, Google Search Console)

- Mind the quotas and read every result page.
- Search Analytics also has a daily row cap.

### Email and SMS (Klaviyo, Mailchimp, Omnisend)

Send marketing only to people who agreed to receive it.

### Money and deletion (stores, eBay)

- Don't change a price if the currency is unknown.
- eBay requires you to subscribe to account deletion notifications, or opt out, before your first production call.

### Security (for example, Supabase)

- Never put secret keys in a browser, an app or source control.
- Keep links with secrets out of shared caches.

## Official pages

Worth reading before you submit:

- https://developers.tiktok.com/doc/app-review-guidelines
- https://developers.tiktok.com/doc/content-sharing-guidelines
- https://developers.tiktok.com/doc/getting-started-faq
- https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification
- https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification
- https://learn.microsoft.com/en-us/linkedin/marketing/developer-ai-policy

Good luck with your review!

## About me

I'm a Ukrainian developer who has since moved from Ukraine to another country. I have been involved in AI development for several years. I work on a project with 30+ plugins for AI, including ChatGPT and Claude.

As an independent developer, I also have more than 8 apps on the App Store and more than 20 Android apps.

I haven't spent much time on GitHub or used it much, but I decided to change that. This is my first article here.

#TikTok #Google #YouTube #ChatGPT #Claude #LinkedIn #WhatsApp #Meta #Xero #QuickBooks #Klaviyo #Mailchimp #Omnisend #eBay #Supabase #AppReview #AI
