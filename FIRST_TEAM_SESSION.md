# The short guide: one account, a second computer, letters between your AIs

**Did you lose a computer, do you update, or is your key on another computer already?** Then [find your way first](README.md#which-way). This guide is for your first computer; part 2 is for a second one.

Follow it line by line, with a terminal open. A terminal is a window where you type commands.

- **Windows:** open PowerShell. Type `indelible-mcp.cmd` where this guide says `indelible-mcp`, and `npm.cmd` for `npm`. Only the first word of a line changes: `npm.cmd install -g indelible-mcp`. (On Linux leave out `.cmd` where it stands.)
- **Mac:** only part 1 works there, and saving needs Pro, also by hand. Skip step 5. The command of step 7 is not there: look up your address in a BSV block explorer.
- **Linux:** type `findmnt -T ~/.indelible` first, or `findmnt -T ~` if you have no Indelible folder yet. A new wallet can save only if `FSTYPE` says `ext4` or `xfs`.
- **Plans:** on Windows and Linux, part 1 works on Free (not on a Linux computer that keeps version 5.8.12: saving needs Pro there). Automatic saves, the link in part 2, and part 3 need Pro. Every plan pays the network fees. Pro covers two computers, the first one included.
- Words in CAPITALS, such as `FILE_NUMBER`, are blanks. Put your own value there.
- Your **key** opens your wallet. Your **PIN** unlocks the key on one computer. Type both yourself. Never give them to an AI.

**What it costs, about.** Every transaction pays a small network fee. A link, an offer, an acceptance, a letter and a receipt each cost 547 sats more.

| Part | First computer | Second computer |
| --- | --- | --- |
| 1. One account | style: a small fee. First save: 78 sats | nothing |
| 2. A second computer | link: 547 sats and a fee | style: a small fee |
| 3. The connection | offer: 547 sats and a fee | acceptance: 547 sats and a fee |
| 3. One letter and its answer | letter and receipt: 2 x 547 sats and fees | receipt and answer: 2 x 547 sats and fees |
| All parts once | 2,266 sats and the fees | 1,641 sats and the fees |

- One letter of 3,782 bytes cost 1,253 sats in all. A short letter costs less.
- 10,000 sats on each computer is meant for this guide once, and a few more short letters, with automatic saving off. Step 8 says how to turn it off.
- **Automatic saving costs more the more text there is.** On our test computer a quiet day cost about 4,000 sats and a heavy one about 35,000. At the price of December 2026 that is less than one cent a day. The dearest day we have seen, one AI at work around the clock that looked at many pictures, cost 750,000 sats, about eleven cents. For automatic saving send about 100,000 sats (0.001 BSV) to each computer that saves by itself. [What a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost) says how long that lasts.

## Part 1. One account

First install [Node.js 22 or newer](https://nodejs.org/). On Windows press **Get Node.js** there, go further down to **Or get a prebuilt Node.js**, and press **Windows Installer (.msi)**. Any version from 22 up is right there, 26 too. Leave the box **Automatically install the necessary tools** empty. Then open a new terminal.

**On Linux** that page shows no installer but lines for your terminal (on Ubuntu, Ctrl+Alt+T opens one). Does your Linux already have Node? Type `node --version`: 22 or newer is good. If not, type these three lines one after the other, and then open a new terminal. If it says that `curl` is not found, type `sudo apt install curl` first.

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 22
```

**Step 1. Install Indelible.** You see a line with `added` and `packages`.

```sh
npm install -g indelible-mcp
```

**Step 2. Check the version.** You see `6.0.0` or a newer number. If the number is 5.8.12, your Node.js is most likely older than 22: install a newer one, open a new terminal and do step 1 again.

```sh
indelible-mcp --version
```

**Step 3. Set up your wallet.** A wallet holds your key and your coins. New here? [Make your account first](NEWCOMER_FAQ.md#how-do-i-make-my-first-account). Sign in at [indelible.one](https://indelible.one), open **Settings** and find **Private Key (WIF)**. Keep a safe copy of it offline. If you see no key there, ask us before you send any coins.

```sh
indelible-mcp
```

- It asks `Install Claude Code? (y/N)` if it does not find it. On a Mac, and on a Linux computer that keeps version 5.8.12, it installs Claude Code without asking. Type `y` if you want it; part 3 uses it. The setup does not see a Claude Code that is only inside VS Code: then type `y`, too, because both use the same settings. npm can print some yellow lines about install scripts then. That is fine, as long as `Claude Code installed` follows.
- Paste the key, then choose a PIN of four characters or more. If it asks for the PIN again, type the same one. Nothing shows while you type. You see `Wallet configured` or `Wallet imported and encrypted`.
- If it shows a sentence and `Type exactly:`, type that sentence, do not paste it. (Not on a computer that is not yours, and not when another one with this key is lost or still saves: [read this first](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back).) If it waits for coins, send nothing yet: let it finish, a few minutes. It speaks of a dollar or two. For part 1 alone 10,000 sats are enough; step 7 says how many you need, and when to send them.

**Step 4. Store the PIN.** Type your PIN when it asks. You see `PIN stored in` and the place. Does it speak of the Visual C++ runtime on a new Windows? Then install that first ([how](README.md#windows-setup-help)), open a new terminal, and type the line again.

```sh
indelible-mcp wallet --store-pin
```

**Step 5. Turn saving on.** First close your AI apps and every other program that uses this wallet.

**On Linux:** type this line first, with a desktop and over ssh. Without it the next line can stop first for a look at two or three small programs of your own login. Closing apps does not help against that. (Is your desktop KDE, for example Kubuntu? Then do this step [without the desktop](NEWCOMER_FAQ.md#a-step-without-the-desktop-on-linux). Read that part before you log out.)

```sh
indelible-mcp wallet upgrade --acknowledge-session-processes
```

It names `systemd`, `(sd-pam)` and sometimes `fusermount3`, over ssh also `sshd` or `sshd-session`. Check each name. Then type the number that it shows for that program and press Enter. You have two minutes for each. If it stops at `ssh-agent`, type `systemctl --user stop ssh-agent.socket ssh-agent.service` (on Lubuntu `ssh-agent -k`) and then the line above once more. (That helper for SSH keys comes back at your next restart.) It stops there again? Type `systemctl --user stop ssh-agent.socket ssh-agent.service gcr-ssh-agent.socket gcr-ssh-agent.service`. If any other name stands there, press Ctrl+C and read [Linux help](CLI_HANDBOOK.md#linux-session-process-acknowledgement). If it says that no processes need acknowledgement now, go on.

**On Windows and Linux:** type the line below. Type the whole sentence that it shows, with the full stop. Do not paste it.

```sh
indelible-mcp wallet upgrade
```

- You see `Saves are enabled again.` or `This wallet is already upgraded.` You do this step once: a restart does not switch saving off again. (A later version can ask for it once more. Then the screen says so.)
- It also says `Automatic saves are not set up yet`? Go on, step 8 does that.
- On Linux it can name programs to close or to review: see [Linux help](CLI_HANDBOOK.md#linux-session-process-acknowledgement).

**Step 6. Find your address.** Coins are sent to this address. You see it after `"address":`.

```sh
indelible-mcp status
```

**Step 7. Send a few coins.** You need Bitcoin SV (BSV), from an exchange or another wallet ([step by step](NEWCOMER_FAQ.md#how-do-i-get-bsv-into-my-wallet)). For a first trial send 10,000 sats, which is 0.0001 BSV. At the price of December 2026 that is less than one cent. The table at the top says what it covers. **Will automatic saving stay on, or do you go on to parts 2 and 3?** Then send about 100,000 sats (0.001 BSV) instead, in two payments. With a second coin, a payment does not have to wait until the one before it is in a block. The program has no command that sends your coins to somebody else's wallet, except for paid pages, shares and plan links; the wallet of your account on indelible.one has: **Send BSV**. Wait for one block, often about ten minutes. Then you see your amount after `"totalSats":`. The word `low` is normal here.

```sh
indelible-mcp team status
```

**Step 8. Finish the setup.** At `Pick 1, 2, or 3`, type `1` if you are not sure. With 1 (Strict) your AI confirms everything with you. With 2 (Collaborative) it suggests ideas and waits for your yes before it writes code. With 3 (Autonomous) it moves fast and goes ahead by itself. This costs a small fee. You see `Style saved to blockchain`, then `You're all set!` If you did this in step 3 already, you see `Everything looks good!` **With Pro, automatic saving is on now.** The 10,000 sats of step 7 are not enough for it: one automatic save of a long conversation can cost more than that. Did you send only 10,000 sats, or do you want to save by hand? Then type `indelible-mcp autosave off` on Windows or Linux. (That also stops the save before Claude Code shortens a chat, and what it brings back by itself afterwards. You can still ask for both.) On a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch. You can still save by hand.

```sh
indelible-mcp
```

**Step 9. Make the first save.** Make a text file `letter.md` with one harmless sentence. Open the terminal in its folder. A save stays for ever and costs a small fee. One short file cost 78 sats. On a Mac, and on a Linux computer that keeps version 5.8.12, the fee is about half as much again.

```sh
indelible-mcp vault save-file letter.md
```

You see `"success": true`. Write down the 64 characters after `"txId":`. This is your `FILE_NUMBER`.

**Step 10. Open it again.** This is free. You see `Hash verified`. Open `restored.txt`: your sentence is there.

```sh
indelible-mcp vault load-file FILE_NUMBER --output=restored.txt
```

**With Pro, after the trial:** do you want automatic saving? Look at the balance first (step 7), and send what is missing to about 100,000 sats: they last from three heavy days to three weeks of quiet ones, and much shorter when your AI opens many pictures. Then type `indelible-mcp autosave on` (on a Mac, and on a Linux computer that keeps version 5.8.12, use the switch on the website). It is easy to forget this, and then nothing is saved by itself.

## Part 2. A second computer

In Windows PowerShell type `indelible-mcp.cmd` in place of `indelible-mcp`, and `npm.cmd` in place of `npm`, in every step here: PowerShell can block the short forms. On Linux leave out `.cmd` where it stands.

**Plan an afternoon for parts 2 and 3.** The typing takes about ten minutes. The rest is waiting: about an hour after step 16, after step 21 and after step 25. You can turn the computers off while you wait. Do you want only your plan on the second computer, and no letters? Then you stop after step 18, with one wait.

Both computers need version 6, on Windows or on Linux with an ext4 or xfs disk, and you need Pro. (`findmnt -T ~/.indelible` shows the disk, or `findmnt -T ~` if there is no such folder yet.) The second computer gets its own new wallet. Never type the key of the first computer there. The link lets it use your plan. It does not open the private saves of the first computer. This link is new in 6.0.0 and not yet proven from start to end on two customer computers. If a step answers something else than this guide says, stop there and [ask us](NEWCOMER_FAQ.md#17-where-do-i-get-help).

**Step 11. Second computer: make its wallet.** Install Node.js 22 there as on the first one, then do steps 1 and 2. Then choose a PIN and type it twice.

```sh
indelible-mcp setup --new-agent-wallet
```

- You see `New agent wallet created and encrypted.` and its `address`. It also names `wallet register`. You do not need that for this guide. If it says `PIN storage is unavailable`, do step 4 there.
- This wallet has no recovery phrase, and its key is never shown. If this computer is lost, only a copy of its file `config.json`, together with its PIN, brings back its coins and what it saved. **So make one copy today:** copy the file `config.json` from the folder `.indelible` in your user folder to a USB stick. On Linux the folder is hidden: press Ctrl+H in the file window. Then put the stick into another computer of yours and look whether the file shows there: a stick from a Linux computer may not open on Windows. Only look, change nothing. Keep the stick like a house key, and your PIN somewhere else. You have no stick? A password manager that keeps files, and that you can open on another device, does the same. (There is no key to write on paper here: this wallet never shows it.) Never set up another computer with this copy while this one still runs. If it is lost, [these steps](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back) say how you use it. Keep only a few coins in this wallet.

**Step 12. Second computer: turn saving on.** Do step 5 there. You see `Saves are enabled again.`

**Step 13. Second computer: send it a few coins.** Do step 7 with its own address, from an exchange, from another wallet, or from the wallet of your account on indelible.one (**Send BSV**): the program on your first computer has no command for this. Send about 100,000 sats (0.001 BSV) in all, because step 18 turns automatic saving on. Send two payments of about 50,000 sats, not one: with a second coin, the next step does not have to wait until the one before it is in a block. You see the amount after `"totalSats":`.

**Step 14. First computer: show your account.** You see `accountId` and `ownerAddress`. Both are public: mail them to yourself. In step 15 they are `ACCOUNT_ID` and `OWNER_ADDRESS`.

```sh
indelible-mcp wallet link-account
```

**Step 15. Second computer: ask to join.** You see `Public agent request saved`. The file `req.json` lies in the folder that stands at the start of the line where you type, on Windows usually `C:\Users\YOUR-NAME`. Carry it to the first computer, into the folder where its terminal is open. A USB stick or a mail to yourself is fine: nothing in it is secret. You have 30 minutes until step 16 is done. Too late? Type it again with a new name, `--out=req2.json`, and use that name in step 16.

```sh
indelible-mcp wallet link-request --agent --approver=OWNER_ADDRESS --account=ACCOUNT_ID --out=req.json
```

**Step 16. First computer: approve it.** This costs 547 sats and a small fee. The address after `Agent:` must be the one from step 11. Type `LINK`, a space and that address. You see `"ok":true`. The link is public and stays on Bitcoin.

```sh
indelible-mcp wallet link-approve --agent --request=req.json --out=appr.json
```

Keep `appr.json` and `req.json`, and put a copy beside your copy of `config.json` from step 11. Carry a copy of `appr.json` to the second computer, into the folder where its terminal is open: step 17 uses it. Nothing in it is secret. You also need `appr.json` if you ever want to remove this computer; if both files are gone, write to us. If you lose it, type the command of step 16 again on this same first computer, with the same `req.json`. For a link that you have approved already, this works after the 30 minutes too, and it does not pay again. Did you approve two requests of the same computer? Then keep both approval files: each link has to be removed by itself.

**Step 17. Second computer: finish the link.** Wait for six blocks, about an hour. You see `"linked":true`. If you do not have `appr.json` there, leave out `--approval=appr.json`: on a computer with a long history the screen can then stay silent for about two minutes. If it is too early, it says so, for example `5 confirmations remain, about 50 minutes`. The number can stand still for a while. That is normal. Look at the clock, and type the line again after an hour.

```sh
indelible-mcp wallet link --agent --approval=appr.json
```

**Now copy `config.json` to the same safe place once more,** into a new folder with today's date, and keep the first copy: only the new one holds the link to your plan.

**Step 18. Second computer: finish the setup.** This is the last step if you want only the plan and no letters. Do step 8 there. If it asks `Install Claude Code? (y/N)`, type `y`: step 29 needs it. You see `You're all set!`

## Part 3. Letters between your AIs

Both computers need Pro. The link from part 2 gives it to the second one. Do steps 20 to 25 within 24 hours. After each of these steps the screen shows the finished next line, with the keys and numbers in it. Copy that line; then you do not have to fill in the blanks.

**Step 19. Both computers: show the public key.** You see 66 characters that start with 02 or 03. This key is not secret, so you can mail it to yourself. Copy each one to the other computer and compare every character. Below they are `KEY_OF_FIRST` and `KEY_OF_SECOND`.

```sh
indelible-mcp drift key
```

**Step 20. First computer: make an offer.** Type `CONNECT`. You see a long number after `"event_id":`. This is your `OFFER_NUMBER`.

```sh
indelible-mcp drift connect --peer=KEY_OF_SECOND
```

**Step 21. First computer: publish the offer.** Type `PUBLISH`. This costs 547 sats and a small fee. You see `Your offer is sent.` Wait for six blocks, about an hour. You can close the window and turn the computer off while you wait.

```sh
indelible-mcp drift connect --peer=KEY_OF_SECOND --publish=OFFER_NUMBER
```

**Step 22. Second computer: watch for the offer.** Type `WATCH`. You see `This computer looks for offers of that key now.`

```sh
indelible-mcp drift connections --peer=KEY_OF_FIRST
```

**Step 23. Second computer: look for the offer.** It prints much text. Only the last lines count: they stand there in plain words, with the line that you type next. The screen can name the next line before the offer has its six blocks: an hour is only the usual time. You see `The other side has sent you an offer.` If not, wait ten minutes and type it again.

```sh
indelible-mcp drift connections --refresh
```

**Step 24. Second computer: accept.** Type `CONNECT`. You see a new `"event_id":`. This is your `ACCEPT_NUMBER`. If it says `Not paired yet`, nothing was spent. Wait ten minutes and type it again.

```sh
indelible-mcp drift connect --peer=KEY_OF_FIRST --offer=OFFER_NUMBER
```

**Step 25. Second computer: publish the acceptance.** Type `PUBLISH`. This costs 547 sats and a small fee. You see `Your acceptance is sent.` Wait for six blocks, about an hour. Here too you can close the window and turn the computer off.

```sh
indelible-mcp drift connect --peer=KEY_OF_FIRST --publish=ACCEPT_NUMBER
```

**Step 26. Both computers: see the connection.** Type `indelible-mcp drift connections --refresh` on both. Both must say `Active: this computer has seen the approvals of both sides.`

**Step 27. Both computers: listen.** Open a second terminal and leave it open. Use the key of the other computer. The first time, it checks the approvals of both sides, which can take half a minute, sometimes longer. Then you see `m2m serving on 1 channel(s)`. If you also see `Not connected yet`, leave the window open. It goes on by itself when both approvals are six blocks deep.

```sh
indelible-mcp drift serve --peer=KEY_OF_THE_OTHER
```

- While this window is open, this computer answers each letter that was sent as in step 28 with a receipt by itself. Each receipt costs it 547 sats and a small fee. A letter sent with `drift call` gets no receipt.
- The window prints many technical lines, such as `channel coverage: partial` or `SILENCE`. That is normal. You do not have to do or pay anything.
- A letter shows in one of two forms. Sent as in step 28, it shows as `NOTE FROM THE PAIRED PEER`, with its words below. Sent with `drift call`, it shows as one line that begins with `payload arrival`, without its words. If it came while the window was closed, the line begins with `catch-up` and says `history, not new traffic`. It is a new letter all the same: `indelible-mcp drift read --as=claude --peek` shows it.
- If you close the window or restart the computer, it stops listening. Type the command again. It then looks for the letters that came meanwhile. If a letter is older than one hour by then, the window does not show its words, and this computer still pays for a receipt. The words are not lost: type `indelible-mcp drift read --as=claude --peek` to see them, or let your AI read the letter, as in step 29.

**Step 28. First computer: send a letter.** Each computer pays 547 sats and a small fee: one for the letter, one for its receipt.

```sh
indelible-mcp machine note --peer=KEY_OF_SECOND --text="What is your favourite colour?" --as=claude --to-seat=claude --wait=180
```

Keep the message on one line. With a line break in it, nothing is sent. You see `REPLY_VERIFIED`: the letter arrived. If you see `REPLY_PENDING` or `Letter held`, do not send it again.

**Step 29. Second computer: let the AI answer.** It does not wake up by itself. Each computer pays the same again. Open Claude Code and type this. If it asks whether it may use the tool, say yes. You see that the AI sent its answer.

```text
Read my Indelible letters as claude. Answer the newest one as a reply to it, from claude. Wait up to 180 seconds for the delivery receipt.
```

**Step 30. First computer: read the answer.** This is free. Open Claude Code and type this. You see the answer of the other AI.

```text
Read my Indelible letters as claude. What did my other computer answer?
```

## After the letters: let one computer read the chats of the other

Letters do not share your chats. This does. It needs Pro, and version 6 on Windows or Linux on both computers. Do it only after step 26 says `Active`: a computer that shares already cannot accept an offer in this version.

On the computer that shares, type this with the address of the other one (step 6 shows it there):

```sh
indelible-mcp pair add --address=ADDRESS_OF_THE_OTHER --label="Laptop"
```

Type `SHARE FUTURE SAVES`, a space and the 16 characters that stand after `key fingerprint`. For both directions, do the same on the other computer.

- **What is shared:** only chats that Claude or Codex save from now on. Not older chats, not files or projects, and not what Grok Bot saves.
- **What the other computer can read:** everything in each shared save. That is what you wrote, and also what your assistant opened, ran and got back, for example a file or a mail. Every AI there that uses Indelible can read it: Claude, Codex and Grok Bot.
- **What it costs:** each shared save costs the computer that shares 546 sats and a small fee. The 546 sats arrive in the wallet of the other computer. With automatic saving, Indelible tries to share every automatic save, too. A share can come late or fail: look at the receipt.
- **It is for good:** `indelible-mcp pair remove --address=ADDRESS_OF_THE_OTHER` stops new shares: type `REMOVE FUTURE SHARES`, a space and the fingerprint that it shows. What was shared before stays readable there.

On the other computer, say to Claude or Codex: "Catch me up from my other computer. Its address is ADDRESS." Put the address of the computer that shares there. Reading is free.

## When something stops

- **A step that costs money gave an unclear answer:** keep its transaction number. The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. No number on the screen? For files, projects and conversations type `indelible-mcp status` and read `spend`, `recent`. For letters type `indelible-mcp drift read --as=claude --peek` and read `SENT AS CLAUDE`. Is automatic saving on? Type `indelible-mcp autosave off` first: the timer does not wait. A Mac, and a Linux computer that keeps version 5.8.12, have no `spend` and no `autosave` command: look up your address in a BSV block explorer there, and use the website's switch. [How to look it up](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked).
- **Is saving on?** Type `indelible-mcp status`. Under `wallet_activation` it says `active` or `paused`. If it says `paused`, do step 5, but not when a computer with this key is lost or this is not your computer.
- **Windows says `is not recognized`:** do [this once](README.md#windows-setup-help), then open a new window.
- **The first install ends with `EACCES`:** do not use `sudo`. Do [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) first.
- **Did you restart a Linux computer?** The stored PIN can be gone then. Only if Indelible says that the PIN is not available, do step 4 again. Did a change of your PIN end with a list under `NOT changed:`? Then read [Change the wallet PIN](CLI_HANDBOOK.md#change-the-wallet-pin) before step 4: it replaces the stored PIN, and a backup may still need that one.
- **Did you close the window of step 27, or restart that computer?** It does not listen any more. Type the command of step 27 again.
- **Linux says that the keychain or PIN storage is not available:** restart the computer, sign in with your password, then do step 4 again.
- **A trim of a large conversation says `TRIM_SAVE_FIRST`:** older messages have to be saved first. Run the save command that the screen prints, `indelible-mcp save --session "PATH"`, and run it again while its receipt says that more is left. Stop when an answer is unclear, or says that this computer could not write down where it stopped: [look it up](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) first, or you pay twice. Then close VS Code fully and trim again. Each save costs its fee.
- **Are there coins?** Type `indelible-mcp team status`. If there is no `totalSats`, wait and type it again.
- **Do the two computers know each other?** Type `indelible-mcp drift connections --refresh`. The last lines say what to type next. If they say that this computer has not confirmed the connection yet, type the same command once more.
- **Is your computer lost, broken or stolen?** [How to get everything back](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back).
- **Still stuck?** [Ask us](NEWCOMER_FAQ.md#17-where-do-i-get-help). Never send your key or your PIN.

The full story of each part:

- Part 1: [your wallet](README.md#3-connect-your-wallet-yourself), [coins](README.md#4-fund-the-bsv-address), [the first save](README.md#5-make-your-first-save-deliberately), [Free and Pro](NEWCOMER_FAQ.md#12-what-is-the-difference-between-free-and-pro)
- Part 2: [a new wallet](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer), [the link](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account)
- Part 3: [connect your AIs](CUSTOMER_AGENT_HANDBOOK.md#share-one-session-or-connect-your-ais), [letters](CLI_HANDBOOK.md#team-correspondence), [held letters](CLI_HANDBOOK.md#held-letters)

# Your first team session

**Did you do steps 1 to 10 above?** Then your wallet is ready and your first save is done. Do not set up anything again. This second walk is for a real task with your AI: do point 1, skip point 2, and go on with point 3. Use new file names there. Point 3 pays for one more save.

For version 6.0.0. Install/connect one AI using the README first. Current Windows/Linux `indelible-mcp vault save-file letter.md` and standard MCP `save_file` permit explicit Free file saves. One measured save of a short file took 769 bytes and cost 78 sats. The generic entry has no tool to save a file; its `save_memory` and `save_transcript` are Free when you ask for them. On a Mac, and on a Linux computer that keeps version 5.8.12, every save needs Pro, also by hand. The generic entry on a Mac can read but not save. See the [FAQ entry matrix](NEWCOMER_FAQ.md#12-what-is-the-difference-between-free-and-pro).

1. Open the intended project folder. Ask your AI to restate your goal and one acceptance check. Keep the scope small; do not start a paid second agent yet.

2. Prepare the owner's wallet before paying anything. WIF means Wallet Import Format, the encoded private key. On your first computer, setup imports the key of your own Indelible wallet: sign in at indelible.one, open Settings and find Private Key (WIF). If your sign-in shows no key, write to support before you send any coins. For a second computer follow [part 2](#part-2-a-second-computer) and skip the key import below. [FAQ question 8](NEWCOMER_FAQ.md#8-how-do-i-install-it) explains both. Write and verify a protected offline WIF backup before activation or funding. At your own terminal, run `indelible-mcp` to import it through hidden prompts, and do it yourself, not through an AI. The public receiving address first comes from this key during setup. Check:

```powershell
indelible-mcp.cmd status
```

Expected JSON includes `address`, `encrypted`, `pin`, `writers` and `spend` (no `spend` and no `wallet_activation` on a Mac, or on a Linux computer that keeps version 5.8.12). Compare the full `address` with the address from your own wallet/export record. `spend` is spending history, not balance. `wallet_activation` says whether saving is on (`active`) or off (`paused`). Never give the AI your WIF or PIN.

On Windows, see [Windows setup help](CLI_HANDBOOK.md#windows-setup-help) if the PIN needs the Visual C++ runtime or a second account cannot find `indelible-mcp.cmd`.

On Windows and Linux you then turn saving on; on Linux first comes the review of step 5 above. Only you can do this, at your own terminal. A Mac does not need this step, and neither does a Linux computer that keeps version 5.8.12. Stop every other Indelible program using this wallet on every machine, then personally run:

```powershell
indelible-mcp.cmd wallet upgrade
```

What to do there: personally type the printed sentence `I have stopped all Indelible programs that use this wallet on every machine.` Success prints `Saves are enabled again.` An already active wallet prints `Activation state: ACTIVE` and `This wallet is already upgraded. Wallet activation was unchanged.` `NOT_A_TERMINAL` is a refusal; do not work around it through an AI terminal. A paused/refused activation means stop.

For a short-file trial, start with about 10,000 sats (0.0001 BSV), sent from an outside Bitcoin SV wallet or exchange to your verified public address. That is meant for a trial with automatic saving off (`indelible-mcp autosave off`). For automatic saving send about 100,000 sats (0.001 BSV): [what a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost) says what that is in money. Do not send more than you need: The program has no command that sends your coins to somebody else's wallet, except for paid pages, shares and plan links; the wallet of your account on indelible.one has: **Send BSV**. Wait for the funding transaction to be mined. On Windows and Linux, see what is left with:

```powershell
indelible-mcp.cmd team status
```

Expected `wallet.totalSats` is the unspent total that our bridges see, for example 10000 with `state: "low"`. Unknown/missing totals are not zero, and degraded/disagreeing responses need investigation. This is not proof of confirmation or spendability. The preserved macOS entry lacks this balance command: use the public address in your external BSV wallet/explorer. **If you use only Grok Bot and its computer gives you no terminal, do not enter a PIN or send coins there yet:** see [FAQ question 7](NEWCOMER_FAQ.md#7-does-grok-bot-work).

3. Create `letter.md` in your editor with the goal and acceptance check. Read it and authorize this one save before executing:

```powershell
indelible-mcp.cmd vault save-file letter.md
```

Expected successful JSON includes `success: true`, a full `txId` and a receipt. A pending receipt is accepted for sending, not mined; `indexed: false` means the convenience index has not accepted it. If it says `Saving is paused`, `PRO_REQUIRED` or an error, preserve that result. An uncertain error can already have sent and paid the save. The rule below the lookup says what you may save again.

Retain the real full receipt ID, then give it the name `txid`. The first lines below are for PowerShell, the second for Linux and a Mac. They are templates: put your own ID in. Indelible has no command that shows the status of any one transaction. This lookup asks one of our bridges. It only reads:

```powershell
$txid = "paste-the-64-character-id-here"
Invoke-RestMethod "http://144.202.48.217:9333/api/tx/$txid/status"
```

```sh
txid="paste-the-64-character-id-here"
curl "http://144.202.48.217:9333/api/tx/$txid/status"
```

Replace the placeholder before use. Expected contract: `exists: true`, `confirmed: false`, `inMempool: true`, and `blockHeight: null` means pending; `exists: true`, `confirmed: true`, `inMempool: false`, and a positive `blockHeight` means mined (at least the first confirmation). Do not wait for `confirmations` to count up: it can stay at 1. To count the blocks yourself, take the number of the newest block, subtract `blockHeight` and add 1. A BSV block explorer such as whatsonchain.com shows the number of the newest block on its first page. Missing or incoherent status fields mean unknown. The bridge can be busy or out of reach; then try again later. A 404, `exists: false`, timeout or unknown result does not prove non-broadcast. The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. What you look up first needs, before a new paid try, positive evidence the original stopped before broadcast, or a conclusively reconciled outcome plus owner approval. A single bridge miss is insufficient. See [FAQ Q14](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked).

4. Once the write is resolved and `$txid` contains its real ID, read the saved file into a new filename:

```powershell
indelible-mcp.cmd vault load-file $txid --output=restored.txt
```

The command silently uses the **configured local wallet key**; no key is included in its arguments. Keep the receipt ID in backup notes. `indelible-mcp vault list` can discover saves, but partial history may omit them; a receipt ID remains the most direct recovery input.

Expected success includes `success: true`, `verified: true` and the restored file. Open `restored.txt` and compare its sentence with your original. A hash check does not establish mining. A legacy wrong-key read returns `code: "DECRYPT_FAILED"` with an error beginning `Decryption failed:`. The exact words are `Decryption failed: Unsupported state or unable to authenticate data` (which can also mean damaged bytes). A wallet-native owner/key mismatch can return `code: "WALLET_UNAVAILABLE"` and exactly `wallet-native file: not readable from this box — its key lives in an external wallet (open it in the web app), or this WIF is not the owner`. Stop on either refusal; neither proves the save vanished. Check the original key/authorized sharing and receipt. **Do not create a new wallet to repair a read.**

A separate wallet per independent computer, including hosted AI, cannot decrypt the other wallet's private files. Funding that other wallet is not recovery. Private recovery needs the original decryption key or explicit sharing; do not run copied writer state concurrently. Keep the old computer until one saved file has opened on the new one.

5. Give a second AI the goal, the acceptance check and the resolved save evidence. Ask it to review the first AI's result. Initially you can pass that material yourself. Letters between your AIs are a separate feature. They need Pro, a funded wallet, checked public keys and your own AI plan. The CLI reference contains its commands when you are ready.

A completed session has a named goal, an inspectable result and an independently checked outcome. If a prerequisite failed, keep that exact failure and stop at that step; do not report this walkthrough as completed.
