<img src="pictures/icon.png" width="96" alt="FlipScout icon">

# FlipScout: free MM2 trade analyzer

A free trade analyzer and trade checker for Murder Mystery 2 (MM2) on Windows. Press **Alt+T** in a trade and it tells you what both sides are worth and who comes out ahead.

**Why I made it:** I hated going back and forth between tabs to compare values in the middle of a trade. While I was checking, people would quit because I took too long. FlipScout gives you the answer without leaving the game.

**[Download FlipScout](https://github.com/ux3rv/FlipScout/releases/latest)** · [Join the Discord](https://discord.gg/mmhYJJ4xd3) · [Website](https://ux3rv.github.io/FlipScout/)

[![A 3D trade card made by FlipScout. It tilts while the number counts up to +144, next to a large ice crossbow.](pictures/card.webp)](https://ux3rv.github.io/FlipScout/)

**FlipScout is still in beta.** It needs improvements and can get things wrong, so check a trade yourself before you accept. Found a problem? [Tell us on Discord](https://discord.gg/mmhYJJ4xd3).

FlipScout turns your trades into 3D cards like this one. [Tilt one yourself on the website](https://ux3rv.github.io/FlipScout/).

**Is it a virus?** 0 of 70 virus scanners flagged it. [See the VirusTotal scan](https://www.virustotal.com/gui/file/8d48de2a7d9edaada3122a14490b09214a7bbd128f51a6e075e7862edd37f179) of the 4.13.0 download from December 31, 2026.

![A trade in Murder Mystery 2 with a value on every item and a panel that says: You'd lose value. Ask for about 147 more, or take something out.](pictures/scan-after.webp)

## Everything it does

**In a trade**

- Puts a value on every item, adds up both sides and says who comes out ahead
- Says what to ask for, what to add or what to take out
- Compares demand, so you know if what you get is easy to trade on
- Warns about items that are dropping, jump around in price or are new event items
- Keeps watching while the trade is open, with a red bar and a sound if they take something back out
- Marks an item it isn't sure about instead of guessing

**In an inventory**

- Theirs: a green outline on items worth asking for, and what you could offer for each one
- Theirs: fair offers that weigh value, demand and rarity, also when someone owns a lot
- Theirs: a purple outline on anything from your wishlist
- Yours: what to keep and what to get rid of
- Saves your items as you scroll, with how many you have
- Your mouse on an item shows its value on both lists, demand, rarity and how steady the price is

**Plan**

- Realistic trades that gain you value with the items you own
- Steps to split one big item, then combine up to a better one
- Small steps toward a goal you pick
- Pick what you'd give and see what to ask for
- Copies a trade message to paste in chat
- Makes a trade ad for Discord, as a picture and a message, and warns you if you ask for too much or too little

**Progress**

- What your items are worth, on a chart day by day
- Trade history with what you gained on each one, and your last 7 days
- Price changes over 14 days, and a notification when your items, goal or wishlist change price
- A short summary after you close Roblox
- Notes on players: mark them as good or to avoid

**Values**

- Search more than 1,000 items
- See which items are going up and going down, and by how much
- Use MM2Values, Supreme Values or the average of both
- New prices every 2 hours while it's open

**Share**

- Turn a trade, your week or your portfolio into a 3D card that tilts, and save it as a picture, GIF or video
- Hide your items, the values or your nickname first
- A profile with a nickname, picture, bio and favorite items that stays on your PC

**Make it yours**

- Pick a background and color, or use your own
- Change the shortcuts, sounds and how close counts as fair
- Move the result card, resize it or make it see-through

| Home | Plan |
| --- | --- |
| ![Home page with what your items are worth](pictures/home.webp) | ![Plan page with trades to look for](pictures/plan.webp) |

**New in 4.13: clearer answers.** The result says if it's a good or bad trade, and why. If you overpay for something more people want, it can still say "Good trade, worth the overpay". Items that are losing value get a red tag in the trade.

**New in 4.9: trade ads.** Pick what you give and what you want, then paste the picture and the message in a Discord trading channel.

![The trade ad maker, with Harvester for Corrupt and Immortal and a check that says it's fair for both sides](pictures/trade-ad.webp)

The pictures use sample items.

## Install

1. Download `FlipScout.exe` from the [latest release](https://github.com/ux3rv/FlipScout/releases/latest).
2. Open it. There's nothing to install. Tested on Windows 11.
3. Open your inventory in MM2, press Alt+T and scroll through each tab. Your items are saved.

**Windows may say it doesn't know the app.** FlipScout is new and isn't signed by a company. Only download it from this page. Each release lists the file's SHA-256, so you can check you have the real one. It should match the one on the [VirusTotal scan](https://www.virustotal.com/gui/file/8d48de2a7d9edaada3122a14490b09214a7bbd128f51a6e075e7862edd37f179):

    certutil -hashfile FlipScout.exe SHA256

| Keys | |
| --- | --- |
| Alt+T | Scan what's open |
| Alt+Shift+T | Hide everything |
| Alt+C | Copy a trade message for the item under your mouse |

## Is it safe?

It only looks at your screen. It never clicks, types or trades for you, never changes Roblox, and never asks for a Roblox login. Your items and history stay on your PC. It goes online to get item values and pictures, and to ask GitHub if there's a newer version. You download that yourself.

## Help

Ask in the [Discord server](https://discord.gg/mmhYJJ4xd3). Follow FlipScout on [TikTok](https://www.tiktok.com/@flipscoutmm2), [Instagram](https://www.instagram.com/flipscoutmm2/) and [YouTube](https://www.youtube.com/@flipscoutmm2).

## Credits

Made by uxerv. © 2026 uxerv, all rights reserved. Free to download and use. You may not copy it, change it, re-upload it or release it as your own. See [LICENSE](LICENSE).

Values come from [mm2values.com](https://www.mm2values.com), and Supreme Values through [rblxvalue.com](https://rblxvalue.com).

Not affiliated with Roblox, Nikilis or any value site.
