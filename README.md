<img src="images/icon.png" width="64" alt="">

# Chess Queue

Play your TikTok LIVE viewers on Chess.com without keeping a list by hand. Viewers join from chat, gifts move them up, and the queue shows on your stream.

### [Download for Windows](https://github.com/rcnrqvet/tiktok-chess-queue-releases/releases/latest)

Pick the file that ends in **`.exe`**. The other files on that page are for automatic updates. Needs 64-bit Windows 10 or 11.

![The dashboard: who is playing now, the queue with Chess.com ratings, and the gift list](images/dashboard.png)

| On your stream | On your phone |
| :---: | :---: |
| <img src="images/overlay.png" width="380" alt="Stream overlay with the current player, the queue and how to join"> | <img src="images/phone.png" width="380" alt="Phone controller with the queue and a Next player button"> |

## Install

1. Run the file you downloaded.
2. Windows may show **Windows protected your PC**, because the app is not code-signed. Click **More info**, then **Run anyway**.
3. If Windows Firewall asks, allow **private networks**. Your phone needs this to reach the app.

## Set up your stream

1. **Connect.** Go LIVE on TikTok, type your TikTok username at the top of the app and click **Connect**.
2. **Copy the overlay link.** Open the **Stream overlay** tab and click **Copy widget link**.
3. **Add it to TikTok LIVE Studio.** Add a **Link** source, paste the whole link, including `#tiktok.studio` at the end, turn on **Custom resolution** and enter the size:

   | Overlay | Width | Height |
   | :--- | :---: | :---: |
   | Widget | 420 | 760 |
   | Full screen | 1080 | 1920 |

4. **Connect your phone, if you want.** Click **Phone** and scan the QR code. The phone has to be on the same Wi-Fi as the PC.

To practise before you go LIVE, use the **Test** tab. It adds pretend viewers and gifts.

## How viewers join

They type `!play` and their Chess.com username in chat, for example `!play my_chess_name`. You can change the command in **Settings**.

## What gifts do

Any gift counts by its coins, whatever its name:

| One gift worth | Example on the overlay | What it does |
| :--- | :--- | :--- |
| 5 coins or more | Finger Heart | Up 1 place |
| 20 coins or more | Perfume | Up 2 places |
| 500 coins or more | Money Gun | Straight to #1 |
| 1,000 coins or more, combos count | | Straight to #1, and 3 games in a row |

- A gift gets the highest line it reaches, so a 100-coin gift moves a viewer up 2 places.
- Combos count in full: three Finger Hearts move a viewer up 3 places. Five separate 1-coin gifts do not add up to 5.
- When several people send a top gift, the newest one takes #1 and the others move down one. Smaller gifts cannot pass them. You can change both in **Settings**.
- A gift sent before joining is saved and used when that viewer joins.
- If someone who paid for the top misses their turn, their spot is saved once for when they join again.

### Change the gifts while you are live

<img src="images/picker.png" width="380" align="right" alt="The gift list, with a picture, name and coin value for each TikTok gift">

Open the **Gifts** tab. The overlay follows every change right away.

- **Choose another gift:** click its picture and pick one from the list of 112 TikTok gifts. Search by name or coins.
- **Add a gift:** click **Add a gift**. Up to 6 fit on the stream.
- **Use a gift that is not in the list:** click **Add a gift**, then **Type my own**. It gets a gift box as its picture.
- **Change what a gift does:** edit its coins or its move, from up 1 to the top.
- **Games in a row:** set how many games, and from how many coins.

TikTok changes gifts and prices now and then. If a price in the list is out of date, type the new one over it.

<br clear="right">

## Colors

![The same overlay in the Midnight, Violet, Neon and Blossom color schemes](images/colors.png)

Open the **Stream overlay** tab and scroll down to **Colors**. The scheme is used on the overlay, in the app and on your phone, and it changes on stream right away.

- **Ready-made:** Burgundy, Midnight, Violet, Ocean, Forest, Walnut, Charcoal, Neon, Blossom and Daylight.
- **Your own:** pick four colors, for the background, the squares, the player at the board and top gifts. They stay saved as **My colors** when you try a ready-made scheme.

Text adjusts by itself so it stays readable.

## During the stream

1. **Next player** calls the first person in the queue and starts a 60-second timer.
2. **Challenge on Chess.com** opens Chess.com on the PC and sends the challenge. Next to the button you see what it sends, for example **10 min, rated**.
3. **Game started** stops the timer. If they do not show up, press **No-show** to call the next one.
4. When the game is over, press **Next player** again. If they have games in a row left, the button says **Next game**.

**Undo** takes back your last step. Gifts and joins that came in since then stay.

### Set up challenges

- Sign in to Chess.com in your normal browser first. The challenge can only be sent from there.
- Choose the time, and rated or unrated, under **Challenges** in **Settings**. It starts at 10 min, rated.
- If the challenge does not go out, turn off **Send the challenge automatically**. The page then opens with the name filled in and you send it yourself.

## Shoutouts for big gifters

<img src="images/shoutout-votes.png" width="380" align="right" alt="The overlay with a gold shoutout at the top and chat votes under the current player">

Whoever gifts 1,000 coins or more in one LIVE gets a shoutout on the overlay the first time they show up in each later LIVE. All their gifts in that LIVE count together, small ones too.

It works by itself from version 1.0.6 on. Under **Shoutouts** in **Settings** you can:

- turn it off, or change the number of coins
- add people yourself by their TikTok @username, for example big gifters from before
- remove anyone from the list

To see what it looks like, open the **Test** tab and click **Show a shoutout**.

## Chat votes on moves

Viewers type a move in chat, such as `e7`, `Qe7` or `Horse g5`, and the overlay shows the three most popular ones. Everyone has one vote, it fades after 30 seconds, and your opponent cannot vote. The app never plays a move for you.

This is off until you turn on **Show votes on stream** in the **Stream overlay** tab.

> **Important:** Chess.com does not allow help from other people during a game. Only use votes in unrated games where your opponent knows about it. While votes are on, the app sends unrated challenges.

<br clear="right">

## Updates

The app looks for a new version each time it starts and downloads it in the background. When it is ready, you can:

- **Keep streaming.** It installs the next time you quit the app.
- **Install it now.** Click **Restart and update**. The app closes, updates and opens again by itself in a few seconds.

Coming from version 1.0.0, a setup window opens one last time: click **Finish** in it.

Closing the window only hides the app next to the clock. To quit, right-click its icon there and choose **Quit Chess Queue**.

Your settings, queue and saved gifts stay as they are, and so does the overlay link in LIVE Studio.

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

Copy the link again from the **Stream overlay** tab and paste all of it, including `#tiktok.studio` at the end.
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
