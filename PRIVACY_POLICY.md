# OctBot Privacy Policy

_Last updated: 16 December 2026_

OctBot is a Discord bot run by Octille, one person, as a hobby project. This page explains what it stores and why. Its website, [octbot.xyz](https://octbot.xyz), has no ads or tracking; its only cookies keep you signed in to the dashboard. OctBot never sells your data. It only shares what a feature needs to work, as described below (for example, song searches go to music services, and text read aloud goes to an outside text-to-speech service).

## What OctBot stores

OctBot only stores what it needs to run its features. All of it is tied to Discord IDs (numbers), not to your name or email.

**About you, once you use OctBot:**
- Your **game profile**: coins, bank, items, levels and XP, quests, story progress, achievements, pets, businesses, cosmetics, cooldowns, stats, and when you were last active.
- Your **reminder choices**: the reminder DMs you asked for (pings for a crop or a pet expedition, and the daily reminder) and, for the daily one, the local time you told it. If at least 5 active members of a server set one, the most common time zone among them also decides when it's night there in the game; OctBot never shows whose it is.
- Your **`/remind` reminders**: what you asked to be reminded about, when, whether it repeats, and the server and channel you set it in (to link back to the chat, or to ping you there if your DMs are closed). A reminder is deleted when you cancel it, or 2 days after it goes off (so Snooze still works); a repeating one stays until you stop it. Your time zone, if you answer "What time is it for you?", is kept with your reminder choices above.
- Your **playlists** (`/playlist`): each playlist's name and its songs (title, artist, length, the cover image's link and the song's link). You can manage them with `/playlist` or on the music page of the website. They stay until you delete them.
- **Votes on top.gg:** when you vote for OctBot, top.gg tells OctBot your Discord ID (and nothing else). OctBot saves when you last voted, your vote streak, how many days you voted this month and your total votes, to give the vote rewards. Each vote is also noted, with your Discord name, in a private channel only the bot's owner can see.
- A **log of coin and item changes** (for example "+500 coins from /work"). It's used to fix bugs, undo exploits and keep the economy fair.
- Your **level in each server** you chat in.
- An **AFK note** you set yourself with /afk, until you come back.
- **Towns:** if you open `/town`, vote or donate in a server, OctBot notes when you did it in that server, to size that town's weekly project; that's deleted after 15 days. Your vote and the fact that you donated are kept with the town until its next weekly reset (how much you gave is only in your coin and item log). The town's best catch of the week is shown with your display name and kept until a new one replaces it. The busiest-town board compares towns across servers: other servers can see a town's name (once an admin has chosen one) and its donations per active member, never who gave or which server it is. Admins can take their town off it.
- **Dungeon parties and daily best runs:** when you open or join a party, your display name appears in that server's party post and its thread. The day's best dungeon run in each area of a server is stored with the player's Discord ID and display name, shown in that server with the name and how far they got, and deleted after two days.
- **Travelling merchant:** while the merchant is in a server, OctBot keeps which items you bought from that visit, so each can be bought once. That's cleared when the merchant leaves.
- **Journal notes:** your profile keeps whether you've closed "What's new", which of Oct's introductions you've seen and on what day, and the last 3 wishlist items you found. Only you see them.
- **Likes and watering:** when you like or water a friend's showcase, OctBot stores who, whom and when for 30 days, to apply the daily limits, and checks that you both chatted in a shared server this week (from the server levels data), that you've played enough, and that your Discord account isn't brand new. Your showcase shows how many likes it has, never who gave them.

**About servers that use OctBot:**
- Server settings chosen by the server's admins: channels, level-reward roles and similar.
- If a server's moderators block someone from TTS (`/tts block`), that person's Discord ID is kept in the server's settings until they're unblocked. The DJ role and 24/7 mode are plain server settings.
- **Settings history:** each time someone changes those settings (in Discord with `/settings` or `/levels`, or on the web dashboard), OctBot records who made the change (Discord ID and the name shown at the time), which setting, the old and new value, when, and whether it was in Discord or on the web. The server's admins can see this history on the dashboard, and if the server has a mod-log channel, each change is also posted there. It's deleted after 180 days.
- Moderation records made by that server's moderators with OctBot: warnings (the reason they typed, who gave it and when) and case numbers.
- **Mod log (optional):** if a server's admins pick a mod-log channel, OctBot also posts actions from the server's audit log there (moderation and changes to the server, such as bans, voice disconnects, role or channel edits and invites): who did what, to whom or what, the reason given, and when. For deleted messages, that's who deleted whose messages and how many, never the text. These entries are only posted to that channel; OctBot doesn't store them.
- Role panels and the role each button gives.

**Messages and member lists.** OctBot doesn't download servers' member lists. Apart from TTS mode (below), it doesn't read the text of your messages: it only notices *that* you sent a message, for chat XP (at most once a minute), and who you mentioned, to point out AFK members. The only text it saves is what you type into its own commands, such as warning reasons and AFK notes.

**TTS (text-to-speech) mode.** When a server uses TTS mode, OctBot reads out messages typed by members who are in its voice channel, in that voice channel's text chat and in the channel where `/join` was used (or, if the server's admins picked channels in `/settings`, only in those), and the text people give `/tts say`. To turn a message into speech, OctBot sends **the text being read and its language** to an outside text-to-speech service, which sends back the audio. That text includes the member's display name when it's announced ("Alex said, …"), but nothing else about who wrote it: not their Discord ID or account, and not their IP address (the request comes from OctBot's server). That service handles the text under its own terms. If it doesn't answer, the speech is made on OctBot's own server instead. OctBot doesn't store or log message text or the audio, and doesn't use them for anything else. If you turn on "match my message's language", the language is detected on OctBot's own server. OctBot only remembers your TTS choices, such as opting out, the voice you picked and whether to match languages. You can opt out at any time with `/tts me off`, and a server's admins can turn TTS off for their server.

**Feedback.** If you use `/feedback`, what you type is posted to a private channel only the developer can read, with your Discord name and ID, the server you sent it from and the time, so the developer can follow up. OctBot doesn't keep it anywhere else.

**Web dashboard (octbot.xyz/dashboard).** If you sign in with Discord, OctBot asks Discord only for your name, avatar and the list of servers you're in (never your email or messages), and only uses it to show the servers you can manage:
- It stores a **session**: your Discord ID, name, @username and avatar; the names, icons and IDs of the servers where you could manage OctBot when you signed in (to list them, and to offer adding OctBot to the ones without it); the IDs of your other servers that OctBot is also in (for their music page); and when you signed in and were last active. The rest of your server list isn't kept, and neither is Discord's sign-in token (OctBot cancels it straight after reading your server list).
- **Music page:** anyone in a server with OctBot can see what's playing there, who added each song, and who's listening in OctBot's voice channel (display names and avatars, as Discord shows them; not stored). What you do on it (skip, add a song, change the volume…) is shown with your name in that server's music channel, in a message that deletes itself after about a minute (the server's admins can turn this off), and for a minute on the music page to others there. It isn't stored anywhere else, apart from short-lived counters that stop people sending too many requests.
- A session ends after 7 days, after 24 hours without use, or when you log out. It's then deleted.
- Two cookies are used: one keeps you signed in, and one lasts 10 minutes while you sign in. Neither tracks you.
- Your IP address is used only for a minute at a time, in memory, to stop too many sign-in attempts. It isn't stored.
- Avatars and server icons on the dashboard load from Discord's own servers.

**Music.** OctBot keeps the queue and recent songs in memory while it's playing in your server, and your last 10 songs from /play so it can suggest them again when you open /play (only you see them; they're gone when OctBot restarts). So music can carry on through a restart, OctBot keeps a short-lived copy of each server's player while it's playing: the songs in the queue and recently played, who added each one, the voice and text channel, and during karaoke the singer line and scores. It's deleted as soon as the music stops or OctBot leaves (and automatically within an hour if that ever fails). No lyrics, messages or searches are kept. To find and play songs, what you type in /play is sent to Spotify, YouTube and YouTube Music, SoundCloud and Deezer. Only the search words are sent, not who typed them. If a server turns on autoplay, the name of the last song's artist is searched on Spotify (and the songs found on YouTube Music or SoundCloud) when the queue ends, again without anyone's name. For lyrics (/lyrics, the Lyrics button and the dashboard's lyrics), the song's title, artist, album and length, or what you typed in /lyrics, are sent to LRCLIB (lrclib.net), again without who asked. Lyrics are kept in memory for up to 30 minutes so the same song isn't looked up twice, and are never saved.

**Karaoke.** During /karaoke, the singer line, the songs picked, the votes and the scores are kept in memory only and are gone when karaoke ends. To limit karaoke XP to 3 songs a day, OctBot stores your Discord ID, the server's ID, the date (UTC) and how many of your songs earned XP that day. That record is deleted automatically when the day ends.

## Data from the original OctBot (2021–2022)

The original OctBot's data was kept when the bot came back:
- Profiles of players who were active then were converted to the new bot. Converted profiles are stored like any other profile (see above).
- **Every other old profile is deleted 12 months after the relaunch** (26 November 2026), if its player hasn't used OctBot again by then. Until then, the profile is only kept so that it can be converted if that player comes back.

## Where it's stored and who can see it

- The data is stored with MongoDB Atlas, and the bot runs on Google Cloud.
- Backups are kept for 30 days, on the bot's server and in private storage at Backblaze.
- Only the bot's owner can access the database. Other players see only what the bot shows in Discord, such as your balance, level or profile card.

## How long it's kept

- Your profile and logs are kept while OctBot runs, so your progress isn't lost.
- Server settings stay if the bot is removed from a server, so they're still there if it's added back.
- Dashboard sessions are deleted 7 days after you sign in at the latest (above).
- The settings history is deleted 180 days after each change.
- **If you delete your Discord account,** OctBot deletes your data within about a week, the same as if you'd asked (see "Delete your data" below).
- You can ask for deletion at any time (below).

## Your choices

- **Delete your data:** email [support@octbot.xyz](mailto:support@octbot.xyz) with your Discord user ID. Your profile, logs, server levels, karaoke records, and your town, dungeon and like records will be deleted within 30 days (and we can send you a copy of them first). Warnings a server's moderators gave you belong to that server's moderation records: ask that server's staff. In servers' settings histories, the changes you made are kept for those servers, but your ID and name are replaced with "Deleted user".
- **Server data:** a server owner can email [support@octbot.xyz](mailto:support@octbot.xyz) to have their server's settings and records deleted, including its settings history.
- **Questions:** [support@octbot.xyz](mailto:support@octbot.xyz).

OctBot isn't meant for anyone under the minimum age to use Discord in their country.

## Changes

If this policy changes, the date at the top changes too. Big changes are announced in the bot.
