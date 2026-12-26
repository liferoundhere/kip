![Trade the day. Kip keeps the why. The line for the reason on the page of a practice trade, with a sentence said at 09:23:17.](pictures/kip.jpg)

# Kip

Kip is an AI clerk for day traders. It runs on Windows, records your screens and your voice while you trade, lines up what you said with your fills, and asks when the reason is missing. You end up with a film of the day and a page for every trade.

The name is short for Keeper In the Pit: floor traders wore a badge with a short acronym, and a trading clerk kept the record.

It gives no signals and places no orders. It never sends a key or a click to a trading platform.

**[Watch the film and ask for beta access](https://nehpets.ai/kip/)**. Its maker reads every request, and emails you when there's a place.

## Where it stands

Kip is in private beta. There's no download here and no one-click installer yet. So far it has run on one computer, mine.

The code isn't public. This page is for the [changelog](CHANGELOG.md), the known problems and your bug reports.

## What you get

![A one-page write-up of a trade: four chart pictures, the setup in the plan, a sentence picked as the reason, a row for the plan, a row for the trade, and the result in R.](pictures/page.webp)

- A film of the day with the long pauses taken out. The camera goes to the chart you're talking about.
- A page for every trade: the charts, the result, your own words, and a row for what you planned and a row for what you traded. Copy it for Tradezella, or save it as a PDF, a picture, a web page or text.
- A page for an idea you talked about and didn't trade.
- Spoken words in quotation marks, what you typed later with a dotted line, and Kip's wording plain. Click a line and the recording plays from that second.
- One status line that says whether everything works: "All set" only when every part was checked, "Almost ready" until you've tried the microphone. While you record, a small strip says in words when the microphone has been silent for five minutes, and whether it has seen a fill on each platform.
- A search through everything you said on any day you recorded.

You saved the entry, the stop, the target, even the setup you planned. But why did you take this one? If Kip isn't sure, the page says "Not said yet". It shows you up to three things you said around the entry and asks. You press "This is why" on the right one or type your own. Kip never picks.

The trade in the picture was made on a practice account in the live market: filled at 50,611, 62 points below the plan, and closed at 50,804. That's +1.93R, 193 points on a 100-point stop. The sentence under "Why I took it" was picked for this example; whether it was the reason, only the trader knows. Another trade from that morning isn't shown. It's one trade that worked, picked to show the software. It says nothing about how yours will go.

## Platforms

| Platform | How trades get in |
|---|---|
| NinjaTrader 8 | By itself, from a copy of NinjaTrader's own records |
| thinkorswim | From the account statement you export once a day |
| Lightspeed Trader | There's a reader, but it hasn't been through a real trading day |
| Anything else | It records your screens and your voice, and you type the trades in |

## Known problems

- Trading words are hard to transcribe. Expect to fix some sentences by hand.
- Recording without an NVIDIA graphics card should work, but I haven't tried it on a real day.
- Recordings are large: about 370 MB an hour with six chart windows in a quiet market, and more when it's busy.
- There's no Mac version.

## Privacy

Recordings stay on your computer, and your speech is turned into text there. Two things can leave it, and only when you choose them: the sentences you kept, as text, if Claude writes the narration, and a finished film if you upload it to YouTube.

## Get in touch

- Beta access: [the form on nehpets.ai](https://nehpets.ai/kip/#beta)
- Found a bug: [open an issue](https://github.com/liferoundhere/kip/issues/new/choose). Issues are public, so leave out account numbers and balances.
- Anything else: [Stephen@liferoundhere.com](mailto:Stephen@liferoundhere.com?subject=Kip)

---

Trading involves risk of loss. Kip gives no trading advice. NinjaTrader, thinkorswim, Lightspeed and Tradezella belong to their owners, who have nothing to do with Kip.

© 2026 Stephen Ewings. All rights reserved.
