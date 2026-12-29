<img src="images/icon.png" width="64" alt="">

# Chess Queue

Play your TikTok LIVE viewers on Chess.com without keeping a list by hand. Viewers join from chat, gifts move them up, and the queue shows on your stream.

### [Download for Windows](https://github.com/rcnrqvet/tiktok-chess-queue-releases/releases/latest)

Pick the file that ends in **`.exe`**. The other files on that page are for automatic updates. Needs 64-bit Windows 10 or 11.

![The dashboard: who is playing now, the queue with Chess.com ratings, and recent gifts](images/dashboard.png)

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
3. **Add it to TikTok LIVE Studio.** Add a **Link** source, paste the link, turn on **Custom resolution** and enter the size:

   | Overlay | Width | Height |
   | :--- | :---: | :---: |
   | Widget | 420 | 760 |
   | Full screen | 1080 | 1920 |

4. **Connect your phone, if you want.** Click **Phone** and scan the QR code. The phone has to be on the same Wi-Fi as the PC.

To practise before you go LIVE, use the **Test** tab. It adds pretend viewers and gifts.

## How viewers join

They type `!play` and their Chess.com username in chat, for example `!play my_chess_name`. You can change the command in **Settings**.

| Gift | Coins | What it does |
| :--- | :---: | :--- |
| Finger Heart | 5 | Up 1 place |
| Scented Candle | 20 | Up 2 places |
| Rock Star | 299 | Straight to #1 |

- Combos count in full: three Finger Hearts move a viewer up 3 places.
- A gift sent before joining is saved and used when that viewer joins.
- Finger Heart and Scented Candle cannot pass someone who used Rock Star. You can turn this off in **Settings**.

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
<summary><b>The phone cannot open the page</b></summary>

Put the phone on the same Wi-Fi as the PC; mobile data and most guest networks do not work. If it still fails, open **Allow an app through Windows Firewall** and tick **Private** for Chess Queue.
</details>

<details>
<summary><b>The overlay is empty or has stopped</b></summary>

The app has to be running on the same PC as LIVE Studio. If you reset the overlay link in **Settings**, copy the new one into LIVE Studio.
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
