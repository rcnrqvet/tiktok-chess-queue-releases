<img src="images/icon.png" width="64" alt="">

# Chess Queue

Play your TikTok LIVE viewers on Chess.com without keeping a list by hand. Viewers join from chat, everyone gets a fair turn, and the queue shows on your stream.

### [Download for Windows](https://github.com/rcnrqvet/tiktok-chess-queue-releases/releases/latest)

Pick the file that ends in **`.exe`**. The other files on that page are for automatic updates. Needs 64-bit Windows 10 or 11.

![The dashboard: who is playing now, the queue with Chess.com ratings, and the rules for the order](images/dashboard.png)

| On your stream | On your phone |
| :---: | :---: |
| <img src="images/overlay.png" width="380" alt="Stream overlay with the current player, the queue and how to join"> | <img src="images/phone.png" width="380" alt="Phone controller with the queue and a Next player button"> |

## Install

1. Run the file you downloaded.
2. Windows may show **Windows protected your PC**, because the app is not code-signed. Click **More info**, then **Run anyway**.
3. If Windows Firewall asks, allow **private networks**. Your phone needs this to reach the app.

## Set up your stream

1. **Connect.** Go LIVE on TikTok, type your TikTok username at the top of the app and click **Connect**.
2. **Copy the overlay link.** Open the **Overlay** tab and click **Copy widget link**.
3. **Add it to TikTok LIVE Studio.** Add a **Link** source, paste the whole link, including `#tiktok.studio` at the end, turn on **Custom resolution** and enter the size:

   | Overlay | Width | Height |
   | :--- | :---: | :---: |
   | Widget | 420 | 760 |
   | Full screen | 1080 | 1920 |

4. **Connect your phone, if you want.** Click **Phone** and scan the QR code. The phone has to be on the same Wi-Fi as the PC.

To practise before you go LIVE, use the **Test** tab. It adds pretend viewers, puzzles and thank-yous. Clear the queue afterwards.

## How viewers join

They type `!play` and their Chess.com username in chat, for example `!play my_chess_name`. You can change the command in **Settings**.

## Who plays next

Everyone joins for free, and gifts never change the order.

| Rule | What it does |
| :--- | :--- |
| First game | Whoever has not played in this LIVE goes ahead of everyone who has |
| Regulars | Viewers who chat or join the queue in 3 or more of your LIVEs start 2 places higher |
| Puzzles | The first right answer in chat moves up 2 places |
| Second chance | Whoever misses their turn can join again and gets #2, once per LIVE |

- The next player is never passed.
- Regulars are counted from version 1.1.0 on, so the first ones appear in your third LIVE after the update.
- You can change these rules or turn them off in the **Order** and **Puzzle** tabs, also while you are live. The overlay follows right away.
- **Games for each player** in the **Order** tab gives everyone more than one game in a row.

### Why gifts do not count

TikTok can take away a LIVE's monetization for gift baiting, and for offering something in exchange for gifts, follows or likes. Versions before 1.1.0 gave places for gifts, so please update.

Nobody outside TikTok can promise what is allowed, and what you say on stream counts too. Do not offer a place for a gift, a follow, a like or a share. TikTok's own pages: [LIVE Monetization Guidelines](https://www.tiktok.com/live/creators/en-US/rules_and_guidance/live_monetization_guidelines) and [LIVE feature guidelines](https://www.tiktok.com/live/creators/en-US/live-feature-guidelines).

The **Order** tab also has a head start for followers. It is off for the same reason.

## Puzzles

<img src="images/puzzle.png" width="380" align="right" alt="The overlay with a chess puzzle, the time left and the next three players">

Open the **Puzzle** tab and click **Start a puzzle**. A position where one move is checkmate appears on your stream for 60 seconds.

- Viewers type the move in chat, such as `Queen b5` or `Qb5`. Everyone has one try.
- The first right answer moves up 2 places. If that viewer is not in the queue yet, they move up when they join.
- Each viewer can win once per LIVE.
- **Show me the answer** shows it only to you.

120 puzzles are built in. The time and the number of places are in the same tab.

<br clear="right">

## Colors

![The same overlay in the Midnight, Violet, Neon and Blossom color schemes](images/colors.png)

Open the **Overlay** tab and scroll down to **Colors**. The scheme is used on the overlay, in the app and on your phone, and it changes on stream right away.

- **Ready-made:** Burgundy, Midnight, Violet, Ocean, Forest, Walnut, Charcoal, Neon, Blossom and Daylight.
- **Your own:** pick four colors, for the background, the squares, the player at the board and highlights such as puzzle winners. They stay saved as **My colors** when you try a ready-made scheme.

Text adjusts by itself so it stays readable.

## During the stream

1. **Next player** calls the first person in the queue and starts a 60-second timer.
2. **Challenge on Chess.com** opens Chess.com on the PC and sends the challenge. Next to the button you see what it sends, for example **10 min, rated**.
3. **Game started** stops the timer. If they do not show up, press **No-show** to call the next one.
4. When the game is over, press **Next player** again. If they have another game left, the button says **Next game**.

**Undo** takes back your last step. Joins and puzzle wins that came in since then stay.

### Set up challenges

- Sign in to Chess.com in your normal browser first. The challenge can only be sent from there.
- Choose the time, and rated or unrated, under **Challenges** in **Settings**. It starts at 10 min, rated.
- If the challenge does not go out, turn off **Send the challenge automatically**. The page then opens with the name filled in and you send it yourself.

## Welcomes and thank-yous

<img src="images/welcome-votes.png" width="380" align="right" alt="The overlay with a gold welcome at the top and chat votes under the current player">

**Welcomes** appear on the overlay when a viewer becomes a regular, and at their 10th, 25th, 50th, 100th, 200th and 300th LIVE. Under **Welcomes** in **Settings** you can turn them off, or add people by their TikTok @username to welcome them in every LIVE.

**Thank-yous** go to everyone who sends a gift, and they are the same for every gift, small or large. When several people send gifts close together, they share one thank-you. You can turn this off in the **Order** tab.

## Chat votes on moves

Viewers type a move in chat, such as `e7`, `Qe7` or `Horse g5`, and the overlay shows the three most popular ones. Everyone has one vote, it fades after 30 seconds, and your opponent cannot vote. The app never plays a move for you.

This is off until you turn on **Show votes on stream** in the **Overlay** tab. A running puzzle takes the place of the votes.

> **Important:** Chess.com does not allow help from other people during a game. Only use votes in unrated games where your opponent knows about it. While votes are on, the app sends unrated challenges.

<br clear="right">

## Updates

The app looks for a new version each time it starts and downloads it in the background. When it is ready, you can:

- **Keep streaming.** It installs the next time you quit the app.
- **Install it now.** Click **Restart and update**. The app closes, updates and opens again by itself in a few seconds.

Coming from version 1.0.0, a setup window opens one last time: click **Finish** in it.

Closing the window only hides the app next to the clock. To quit, right-click its icon there and choose **Quit Chess Queue**.

Your settings and queue stay as they are, and so does the overlay link in LIVE Studio. When you update to 1.1.0, places saved with gifts are removed. The **Activity** tab names who had one, so you can add them by hand.

## If something goes wrong

<details>
<summary><b>It will not connect to TikTok</b></summary>

Start your LIVE first, then click **Connect**. Check the spelling of your username too.
</details>

<details>
<summary><b>Chess.com asks me to log in when I send a challenge</b></summary>

Log in to Chess.com in the browser that opened, then press **Challenge on Chess.com** again.
</details>

<details>
<summary><b>The phone cannot open the page</b></summary>

Put the phone on the same Wi-Fi as the PC; mobile data and most guest networks do not work. If it still fails, open **Allow an app through Windows Firewall** and tick **Private** for Chess Queue.
</details>

<details>
<summary><b>The overlay is empty or has stopped</b></summary>

The app has to be running on the same PC as LIVE Studio. If you reset the overlay link in **Settings**, copy the new one into LIVE Studio.
</details>

<details>
<summary><b>LIVE Studio says the URL is incorrect</b></summary>

Copy the link again from the **Overlay** tab and paste all of it, including `#tiktok.studio` at the end.
</details>

<details>
<summary><b>The overlay still shows the old look after an update</b></summary>

Refresh the Link source in LIVE Studio. The link itself stays the same.
</details>

<details>
<summary><b>LIVE Studio stutters</b></summary>

Turn off **Hardware acceleration** in **Settings** and restart the app.
</details>

<details>
<summary><b>How do I remove it?</b></summary>

Uninstall Chess Queue from Windows Settings. Your queue and settings stay in `%APPDATA%\Chess Queue` in case you come back; delete that folder to remove them too.
</details>

Still stuck? [Report a problem](https://github.com/rcnrqvet/tiktok-chess-queue-releases/issues/new/choose).

---

This page holds the downloads only. Chess Queue is not made by or connected to TikTok or Chess.com.
