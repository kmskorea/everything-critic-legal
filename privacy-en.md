---
title: "Etch Privacy Policy"
---

[한국어](privacy-ko)

# Etch Privacy Policy

Announced: December 26, 2026 · Effective: January 25, 2027

Until the effective date, the [previous policy](https://github.com/kmskorea/everything-critic-legal/blob/03477c203612da163b5ababa1d7253d2028eaa9f/privacy-en.md) applies. Section 14 lists what changed.

Minseo Kim (individual operator) ("we", "us") runs Etch ("the Service"). This policy explains what information the Service collects, why, where it is kept, who can see it, who processes it for us, and when it is deleted. It is written to meet Korea's Personal Information Protection Act (PIPA) and to give you a plain description for the App Store privacy details.

## 1. Summary

- We **do not use advertising or third-party analytics tools.** To improve the app we count **only how often** screens and features are used, on our own server, and you can turn this off in Settings.
- We **do not sell your information or share it for marketing.**
- Your records are saved **on your phone first**. When you sign in, they sync to **our server (Supabase)**.
- **You choose who sees each record.** The default is **"Only me."** Only records you set to "Friends" or "Public" are shown to other users.
- Location (latitude and longitude) is only attached to a record **if you allow location access.** Other users see only a **neighborhood name** (for example "Seongbuk-gu"), never the coordinates.
- You can **delete your account inside the app.** Doing so deletes your account and records from our server.

## 2. Information we collect

We receive the information below when you enter it, choose it, or use the app. We do not collect national ID numbers, phone numbers, birth dates, gender, or payment information. We do not ask for your real name, but if your Google account uses it, it may be passed to us when you sign in with Google.

### A. Account and sign-in (required)

| Information | When | Notes |
|---|---|---|
| Email address | Email sign-up or sign-in; signing in with Apple, Google, or Kakao | With Google or Kakao we receive the email address of that account. With Sign in with Apple we receive the email address Apple gives us, which may be an Apple-generated relay address if you choose "Hide My Email." We do not ask Apple for your name. |
| Google or Kakao account profile | Signing in with Google or Kakao | Google sends your account name and the address of your profile picture; Kakao sends your Kakao nickname and the address of your profile picture, together with your email. They are stored with your account in our authentication system. We do not use them as your nickname or profile photo in the app, and we do not show them to other users. |
| Password | Email sign-up | Stored in our authentication system in hashed (one-way encrypted) form. We cannot read it. |
| Sign-in verification | Signing in | A 6-digit code sent to your email, or the identity token Apple, Google, or Kakao issues. The user identifier from the company you signed in with is linked to your account. We never receive your Google or Kakao password. |
| Session information | After sign-in | Kept on your phone so you stay signed in. |

### B. Profile

| Information | Required? |
|---|---|
| Nickname (1–20 characters) | Required |
| Trademark (the object and color shown on your profile) | Required (chosen during first setup) |
| Reminder time, whether first setup is finished, the "also save photos to Photos" setting | Required (defaults apply) |
| Profile photo (a JPEG up to 2 MB, kept in a separate photo storage that any signed-in user can view; if you set one, it is shown instead of your trademark) | Optional |
| Profile cover photo (a JPEG kept in the same storage as the profile photo, viewable by any signed-in user) | Optional |
| Profile bio (up to 150 characters) and a link (up to 120 characters) | Optional |

### C. Records you create

| Information | Details |
|---|---|
| Photos, drawings, link thumbnails | Photos you take or pick, drawings you make, preview images from links |
| Name, comment, link address | Name up to 80 characters, comment up to 200 |
| Scores and score history | 0.0–5.0 in 0.1 steps, and when you changed them |
| Collections | Collection name (up to 30 characters), visibility, tag, per-collection reminder settings |
| Record details | When it was recorded, how it was captured (app camera, album, drawing, link), when it was captured, photo filter and tone |
| Location (optional) | If you allow location access: latitude and longitude where it was captured (including the location saved in a photo you pick from your library), a pin you moved on the map, a place description you typed (up to 120 characters), and a neighborhood name |
| Price (optional) | An amount and currency you type on a record. Only you can see it. This is not payment information or purchase history. |
| Wishlist (Gems) | Marks on other people's records you saved |
| Visibility | "Only me / Friends / Public" for each record |

### D. Friends, Groups, and interaction

| Information | Details |
|---|---|
| Friendships and invite codes | 6-digit invite codes (expire after 7 days) and their use. To stop guessing, we count wrong code attempts in the last hour. |
| Groups | Group name (up to 30 characters), members, Group collections, posted records and photos, scores members give and the comments they leave with them, chat messages (up to 500 characters), invitations |
| Comments and replies | Up to 300 characters |
| Shakas (reactions) | Which record you sent them to, how many, and when. Stars and stickers (reactions) left in earlier versions may also remain on our server. |
| Mini-game (Whack-a-Mole) | Your best score and when you set it, and the start time of a game, kept briefly to check the score. Nothing is stored if you do not play. |
| Reports and blocks | Your list of blocked users; what you report, the reason, and any note (up to 300 characters) |
| Digging history | Records you flipped past or snagged in Digging, and when (so we do not show the same record again) |
| Activity check time | How far you have read in your notification inbox |
| Abuse protection | To stop spam and code guessing, we count how many times each kind of action is done, and when. |

### E. Notifications

- Your push notification address (Expo push token) and the app language you chose, registered when you allow notifications.
- You can use the Service without allowing notifications.

### F. Automatically generated information

- When our server and sign-in system run, our server provider's systems may automatically record connection logs such as IP address, connection time, and device or app details. These logs are kept under the server provider's own rules; we do not collect them ourselves.
- **Usage statistics:** For each account and day, we keep how many times the app was opened, how long it was used, the phone type (iOS or Android), the app version, and how often a fixed list of screens and features was used (for example starting and finishing a rating, first-setup steps, and search). We do not include which records or people you viewed, what you searched for, what you wrote, your photos, or your location. Turn it off in Settings > Language & camera > Usage statistics; we then stop collecting it and delete what was collected.
- The Service does not use cookies, advertising identifiers, or third-party analytics or crash-reporting tools.

### G. Stored only on your phone (not sent to our server)

Language setting, your last sign-in method, a cache of neighborhood names derived from coordinates, a list of changes not yet uploaded, and scheduled reminders.

### H. Phone permissions

| Permission | Used for | If you decline |
|---|---|---|
| Camera | Taking a photo of what you want to rate; reading QR codes | You can still record from album photos, drawings, or links. |
| Photos | Picking an album photo for a record (the app only receives the photos you pick); saving your photos to the Photos app (optional) | Only album features stop working. |
| Location (only while using the app) | Adding a place to a record | You can record without a place. |
| Notifications | Tidy-up reminders; comments, shakas, invitations | You just won't get notifications. |

You can change permissions in your phone's Settings at any time. The Service does not collect location in the background.

## 3. How we use information

- Identify you, sign you in, keep your account, and prevent misuse
- Store records, photos and scores, and sync them between your phones
- Provide friends, Groups, comments, shakas, Digging and the mini-game ranking, and apply the visibility you chose
- Send push notifications (Group invitations, new Group records, new ratings and comments on Group records, comments, shakas)
- Handle reports and blocks and check violations of the Terms of Service, to keep the Service safe
- Respond to questions, send notices, and handle outages
- Improve the Service using usage statistics (finding screens where people get stuck). We do not use them for advertising or to evaluate you.

We do not use information for other purposes. If that changes, we will tell you first and ask for consent where required.

## 4. What other users can see

Records you make visible can be seen by other users. Please read this carefully.

| Visibility | Who sees it | What they see |
|---|---|---|
| Only me (default) | You | Stored on our server but not shown to other users. The exception is a record you post to a Group, which that Group's members can see. |
| Friends | Users you are friends with | The record's photo, name, score, comment, when it was recorded, neighborhood name, and collection name. Friends can leave comments and shakas. |
| Public | **Every signed-in user** of the Service, even if you are not friends | The same information, shown on your profile and in Digging. Anyone can comment, send shakas, or add it to their Wishlist. |
| Group | Members of that Group | Posted records and photos, names, scores and members' ratings and comments, chat, and member nicknames |

- Your **profile** shows your nickname, your profile photo (or your trademark if you have not set a photo), your cover photo (if you chose one), your bio and link (if you entered them), and how many other people have added your records to their wishlists (we do not say who). We do not show your record count.
- A **price** you type on a record is shown **only to you**, whatever the record's visibility. It is not passed on when you post to a Group.
- **Shakas** appear as a combined count to people who can see the record. Only the record's owner is told who sent them and how many.
- The **mini-game (Whack-a-Mole) ranking** shows your nickname and best score to **every signed-in user** of the Service, even if you are not friends. People who have blocked each other do not see each other there.
- **Latitude and longitude and the place description you typed are not sent to other users.** Only the neighborhood name is. When the app saves or uploads a photo, the photo file carries no capture location (GPS) data.
- **Members of a Group can save photos posted to that Group to the Photos app on their own phone.** A saved copy stays on their phone even if you remove the record from the Group or delete your account.
- Anyone with a Group invite code can join that Group, even if you are not friends. Share the code only with people you trust.
- Someone who has already seen your content may have captured it (for example by screenshot), and we cannot undo that. Think before you share.
- If a photo shows another person's face or personal information, get their consent or do not share it.

## 5. How long we keep information

We keep information **until you delete your account**, and then delete it without delay. When you delete a record or comment, we delete it from the server as well (and your other phones follow when they sync). However, if you posted a record to a Group, its photo, title, score and comment stay on the Group post after you delete the record. Choose "Remove from group" on the post to stop showing them.

| Category | Retention |
|---|---|
| Account, profile, records, photos, scores, friends, Groups, comments, notification address, and everything else in section 2 | Until you delete your account |
| Records on a phone you sign out of | Removed from the phone when you sign out. Your records stay on the server while your account exists and come back when you sign in again. |
| **Reports** other users made about you | When you delete your account, the target's identity is blanked, but the report is kept for 6 months to keep the Service safe, then deleted. |
| Marks showing a record was hidden by us (record ID and reason) | 6 months (only the record ID and reason remain; nothing that identifies you) |
| Usage statistics | 180 days. Deleted right away when you turn them off or delete your account. |
| Server provider connection logs | The period set by the server provider |
| Backups | We do not keep server backups. |

If a law requires us to keep certain information for a period, we keep it separately for that period.

## 6. Sharing with third parties

We **do not provide your personal information to third parties** beyond what this policy describes, except:

- when you separately consent, or
- when the law requires it, or an investigative authority asks by the procedure the law sets.

Records you set to "Friends" or "Public" appear to other users because you chose that. It is not sharing with third parties.

## 7. Service providers and transfers abroad

To run the Service we use the companies below. Their servers may be outside Korea, so your information may be **transferred abroad**.

| Recipient (contact) | What they do | Information transferred | Country | When and how | Retention |
|---|---|---|---|---|---|
| Supabase, Inc. (via supabase.com) | Sign-in authentication, database and photo storage, server functions, sign-in code emails | Everything stored on the server (section 2) | South Korea (Seoul) | Each time you use the app, over an encrypted (HTTPS) connection | Until you delete your account |
| Expo (650 Industries, Inc.) and Apple Inc. | Delivering push notifications (Expo's notification server passes them to Apple's notification service) | Push token, notification text (sender nickname, record name, Group name, the start of a comment), app language | United States and other places where they operate | Each time a notification is sent | Until the notification is delivered |

- If you refuse the transfer, the features that use the server and push cannot work, so you cannot use the Service. To refuse, delete your account in the app or ask us under section 9.
- We manage our providers by contract so they cannot use information outside the work we give them.

### Apple services you use

When you choose Sign in with Apple, or get the app through TestFlight or the App Store, Apple processes information under its own privacy policy. Your phone may also send coordinates to Apple's mapping service to turn them into a neighborhood name or to show a map. That is governed by Apple's privacy policy; we do not receive that information from Apple.

### Google and Kakao sign-in

When you choose to sign in with Google or Kakao, that company's sign-in page opens, and Google LLC or Kakao Corp. processes the sign-in and connection details under its own privacy policy. We receive only the information listed in section 2.A, and we do not send your records or photos to these companies. You can disconnect the app in your Google or Kakao account settings. Your account with us remains after you disconnect, so delete it in the app if you want it removed.

## 8. Deletion

- **When:** When the retention period ends, when you delete your account, or when the purpose has been met, we delete information without delay.
- **How:** When you delete your account, the app first deletes your photos from our server's photo storage. Then the server deletes your account and what is attached to it (profile, collections, records, score history, friendships, push address, comments, shakas, stars and stickers, mini-game score, wishlist, records, ratings and chat you posted in Groups, co-collects, blocks, reports you made, Digging history, usage statistics, and more). Finally the app deletes the records and photos on your phone. Electronic files are deleted in a way that cannot be recovered.
- Information we keep for a period stated in section 5 is deleted the same way when that period ends.
- Records, ratings, and chat you posted in shared spaces such as Groups are also deleted when you delete your account.

## 9. Your rights and how to use them

You may at any time ask to see, correct, delete, or stop the processing of your personal information, or withdraw your consent.

- **In the app:** Edit or delete your nickname, profile, records and comments; change visibility; manage blocked users; turn off notifications; **delete your account** under Settings → My account (this erases your information on the server and on your phone); sign out.
- **By email:** Write to minseo081445@gmail.com to ask to see, correct, delete or stop processing, or to get a copy of your information. We will respond within 10 days. Please write from the email address you signed up with so we can confirm it is you.
- A representative may make a request with a power of attorney.
- If we must refuse under the law (for example, to protect another person's rights or because of a legal retention duty), we will tell you why.

## 10. Children under 14

The Service is for people **aged 14 or older.** The sign-up screen asks you to confirm this. We have no process for obtaining a legal guardian's consent, so if we learn that someone under 14 has signed up, we will delete the account and its information without delay. If you think a child under 14 has an account, write to minseo081445@gmail.com.

## 11. Security measures

- **Only you read and write your data:** Every table on our server has access rules (row-level security) so you can only reach your own data. Other users' records reach you only through server functions that check visibility.
- **Private photo storage:** Photos are stored without a public address and can be read only by you and by users your visibility setting allows.
- **Encryption in transit:** The app and server communicate over an encrypted connection (HTTPS).
- **Password protection:** Passwords are stored hashed.
- **Abuse prevention:** Too many wrong invite-code attempts in a short time are blocked.
- **Limited operator access:** We open the server only when needed to handle a report or an outage, and we give access accounts only to people who need them. Currently the server administrator is the operator alone, and only the operator uses the administrator account.
- **Few people handle data:** The people who handle personal information are limited to the operator and anyone strictly necessary.

No method is 100% secure. If we learn of a data breach, we will notify you and report it without delay as the law requires.

## 12. Privacy officer

| | |
|---|---|
| Name | Minseo Kim |
| Title | Operator |
| Email | minseo081445@gmail.com |

Send questions, complaints, and requests for remedy about personal information to the contact above. We will answer without delay.

## 13. Where to seek remedy

If you need to report or consult about a privacy violation, you can contact the bodies below in Korea.

- Personal Information Infringement Report Center (KISA): privacy.kisa.or.kr, dial 118
- Personal Information Dispute Mediation Committee: kopico.go.kr, 1833-6972
- Supreme Prosecutors' Office cybercrime investigation: spo.go.kr, dial 1301
- National Police Agency cyber bureau: ecrm.police.go.kr, dial 182

## 14. Changes to this policy

If this policy changes, we will explain the changes in the app or on this page 7 days (30 days for unfavorable or important changes) before they take effect. We will give earlier notice for changes that are unfavorable or important, and ask for consent again where needed.

- Announced: December 26, 2026
- Effective: January 25, 2027

What changed this time:

- The Service's name changed from Everything Critic to Etch. "Crews" are now called "Groups."
- We newly collect usage statistics to improve the app. You can turn this off in Settings, and we delete the data after 180 days.
- We added the information we receive when you sign in with Google or Kakao.
- We added profile and cover photos, prices on records, shakas, and mini-game scores and ranking.
- We added the counts we keep to stop spam and code guessing.
- We explained comments on Group ratings, saving Group photos, and that a Group post remains after you delete your record.
- We removed levels and co-collect, which no longer exist.

## 15. For users outside Korea

The Service is operated from Korea and your information may be processed in the countries listed in section 7. If you live outside Korea, you can use the same rights described in section 9 by writing to our contact email. This policy is also the description we give Apple for the App Store privacy details: we collect your contact information (email address, and the account name if you sign in with Google or Kakao), user content (photos, text, comments, chat, and mini-game scores), your friend connections in the app, precise location (optional), identifiers (user ID, push token), and usage data (how often screens and features are used), all linked to your account and used only to run, personalize, and improve the Service, and we do not track you across other companies' apps or websites.
