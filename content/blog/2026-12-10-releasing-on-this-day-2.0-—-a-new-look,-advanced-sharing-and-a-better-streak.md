---
  title: Releasing On This Day 2.0 — A New Look, Advanced Sharing and a Better Streak
  date: 2026-12-10T13:30:00.000+01:00
  tags: ["development","app-development","onthisday"]
  permalink: /blog/releasing-on-this-day-2.0-—-a-new-look,-advanced-sharing-and-a-better-streak/index.html
  summary: "On This Day 2.0 is a complete redesign: a cover photo for every year, bold poster type, an onboarding to make it yours, and advanced sharing features for several services (Bluesky, some.pics,...)."
  _social_post: "Where were you a year ago today? On This Day 2.0 is a complete redesign. 🚀\n\n#OnThisDay #IndieDev #Photography"
---

[On This Day Rewind 2.0](https://apps.apple.com/us/app/on-this-day-rewind/id6754617354) is the biggest update since the launch in April. The whole app got a new look - every year now opens with a big cover photo, dates and years are set in a bold poster type, and the colorful accents gave way to a bolder, more minimal look. On top of that, you can now post your photos to more services than Mastodon, edit a photo's location, and much more.

The new design and the bump in the major version also led me to fully rethink the screenshots of the app that I publish to the App Store. I had to annoy my wife several times to tell me which of the images and texts would be great and in the end I think they turned out pretty good. You'll see a couple of them throughout the post here.

![A peach-colored banner for On This Day Rewind. In the middle, the app icon and the headline "Where were you a year ago today?" in large black poster type. On the left, an iPhone shows the new grid for December 8 with a 67 day streak, a cover photo of springboks on red desert dunes labeled "1 year ago" and "2025", and smaller desert photos below. On the right, an iPhone shows a fullscreen photo of four people silhouetted against a sunset, dated "Dec 8, 2018" at 17:08, with a map of Antibes, France below.]({{ baseUrl }}/assets/2026-12-10-on-this-day-2-0-header.png)

To be honest, after releasing 1.7 I did not intend to do a full redesign. First I was working on improving some things, but then one evening I just thought I would try to make a few changes to the design. I wanted to get rid of the generic SwiftUI look (not that this is not good) to add some personality to my passion project. I wanted to give it a more bold but also minimal look to stand out but at the same time not get in the way of your photos. That experiment went well for a few views and grew from there - I didn't expect it to be so much work, but I'm happy I invested the time since I really enjoy the new look. I hope you do too.

I really want to thank all beta testers who provided valuable feedback and opinions on the redesign - without you it would not look the way it does now and I just can't find all the bugs on my own 😶‍🌫️

## A New Look

The grid now looks more like a magazine. Each year starts with a cover photo, the photos run edge to edge, and the year sits on top in large poster type. Locked years keep their sharp poster year with a white unlock button.

You can choose between two layouts:

- **Covers:** every year opens with a big cover photo, followed by the rest of the photos of that year.
- **Mosaic:** same-size tiles, with the year in a small glass pill so it covers less of the first photo.

On wide screens like an iPad in landscape, the cover takes the left half and the year's first photos fill the right half.

![App Store screenshot with the headline "Where were you a year ago today?" and the line "Your photos from this date, year by year." on a peach background. Below, an iPhone shows the redesigned grid: a "67 day streak" pill and buttons for filter, select and settings at the top, the date "Dec 8" in large poster type, a full-width cover photo of springboks on red dunes with "1 year ago" and "2025" on it, and the first row of smaller photos below.]({{ baseUrl }}/assets/2026-12-10-on-this-day-2-0-new-look.png)

Every other screen then had to follow, and hopefully I didn't forget anything 😀 From the date at the bottom to the glass pill in the fullscreen view, the photo details and the settings - every single screen was adapted.

## Set Up the Look

While building this and gathering feedback I also noticed that not every change is noticed by every user (no surprise :D). That's why I started with the *What's New* screen a few releases back.

For 2.0 I took this to another level - when you open 2.0 for the first time, a short onboarding lets you pick the layout, the font and the photo size before you see your photos. These steps show a schematic preview of what they change so you see what you're changing. If you want to change it later, Settings has a "Show Onboarding" button that opens it again.

Of course you can change all those things in Settings > Image Grid (which also allows you to choose different fonts).

![Four iPhone screenshots of the new onboarding side by side. The first reads "On This Day 2.0 - Your past years, on this day." with a "Set it up" button. The second, "Layout", lets you choose between Covers and Mosaic with a schematic preview. The third, "Type", switches between the fonts Poster, Serif and Classic, previewed on the year 2019. The fourth, "Photos", has a slider for the photo size and options for the gap between photos from None to 6 pt.]({{ baseUrl }}/assets/2026-12-10-on-this-day-2-0-onboarding.png)

## Advanced Sharing (Pro)

In 1.7 you could post your oldest photo of the day to Mastodon. With 2.0 this grows into Advanced Sharing. You can now post to Pixelfed, Bluesky, Micro.blog, some.pics and a Pika blog - and to several of them at once. This is really neat since you just type your "comment" on the image once and every service will receive it.

I really want to thank all users who started posting their old shots on Mastodon - it's so cool to open Ivory from time to time and be surprised by so many different images from your past 🫶

If you like, the date is burned into the photo as a dark tag in poster type in the bottom left corner. The sharing preview shows exactly the text that ends up on the photo.

You can even choose to use this as the main "sharing" interface when you share an image from the fullscreen view (Settings > Advanced Sharing > Use for Share in fullscreen) so posting your shots is even easier. If you don't want to post to a supported service, you can always tap "Other app…" and the stock Share Sheet will be opened.

![App Store screenshot with the headline "Send it to whoever was there." and the line "Share the photo with its date on it." on a light blue background. A shared photo of four people silhouetted against an orange sunset at the sea lies tilted on top of an iPhone, with a dark tag reading "Dec 8, 2018" in its bottom left corner.]({{ baseUrl }}/assets/2026-12-10-on-this-day-2-0-sharing.png)

If you have suggestions for further services I should support - let me know :) 

## Change a Photo's Location (Pro)

You can now add, change or remove a photo's location right from the photo details. Remember the elephants in San Francisco from the last post? Now I can fix that 😆

The map in fullscreen also got a new button that opens a bigger map where you can switch to a satellite view or open it in Maps, too.

![App Store screenshot with the headline "Oh. That day." and the line "The photo, the minute you took it, and the place on a map." on an orange background. An iPhone shows the fullscreen view with the date "Dec 8, 2018" and the time 17:08 in a glass pill at the top, a sunset photo of four people in the middle, and a map below with a pin, a bubble reading "Antibes, France" and a button to expand the map.]({{ baseUrl }}/assets/2026-12-10-on-this-day-2-0-fullscreen-map.png)

## The Streak

The streak now counts up with a subtle animation when you open the app for the first time on a day, and it pulses and glows when you reach a milestone. Tap it to see a streak page with your last 14 days.

And if you already opened the app on a day, you won't get the daily reminder anymore. If you'd rather get it anyway, turn off "Skip If Already Opened" in the Notification settings.

## Smaller Things

- A day without photos shows a preview of the nearest days that do have some.
- The free trial starts with one tap on a locked year.
- A tip card shows up at the top of Settings now and then.

## Fixes & Polish

- The grid no longer jumps up when you select photos.
- The date on a shared photo is the day the app lists the photo on, not the next day in the photo's time zone.
- Sections no longer repeat when you scroll fast, and photos stay in their own year.
- "Share your oldest photo" also hides until tomorrow after you share with "Other app…".

That's 2.0. As always, let me know what you think - and keep your ideas coming 😊
