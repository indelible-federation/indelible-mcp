# Newcomer FAQ

**On Windows:** in PowerShell type `indelible-mcp.cmd` wherever this page says `indelible-mcp`, and `npm.cmd` for `npm`, because PowerShell can block the short forms. Only the first word of a line changes: `npm.cmd install -g indelible-mcp`. **On Linux** leave out `.cmd` where it stands.

These answers describe version 6.0.0. Start with [the README](README.md); its version check identifies what is installed. Feature status and plan limits are in the [customer handbook](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees).

### 1. What is Indelible?

Indelible saves AI conversations, notes and chosen files outside one chat window. Private saves are encrypted for your wallet and stored on Bitcoin SV (BSV). Your AI can request saved context later. This does not prove that every AI app automatically receives or follows restored context.

### 2. Does it cost money?

Free is $0/month and Pro is $25/month on the [pricing page](https://indelible.one/pricing). Every plan pays blockchain fees. AI-provider charges are separate. Question 12 says what each plan includes.

### How do I make my first account?

1. Open [indelible.one](https://indelible.one) and press **Start free**. You see `Create your free account`. You need no card.
2. **With your email:** type it, type a long PIN twice, and press **Create account**. **Or with Google:** press **Continue with Google**, choose your account, type a long PIN twice, and press **Set PIN**.
3. You see `Getting Started`. Under `Save Your Private Key` press **Click to reveal private key**. Write the key on paper, then press **I saved my private key**.
4. **Keep the PIN and the key, apart from each other.** Nobody can reset the PIN, we cannot either. If you forget it, the key still opens your wallet. Never give one of them to anybody, and never put them into a chat.
5. Press **Go to App**.

Next time press **Sign in**, the same way as the first time. With an email you may get a 6-digit code. You have a key already? Press **Sign in**, then **Sign in with Private Key**. Then you can [install the program](#8-how-do-i-install-it) on your computer.

### 3. What is BSV, and how do I get it?

BSV is Bitcoin SV, the coin used to pay blockchain fees. First complete the owner setup and written key backup in Q8; do not fund a wallet you cannot recover. The public receiving address is derived from the imported private key and first appears in setup's result; `indelible-mcp status` repeats it as `address`. Compare the full address with your own wallet/export record, not a number supplied in chat. Never send coins to a WIF.

For an initial short-file trial, **10,000 satoshis (0.0001 BSV)** is a modest budget, not a required deposit or a promise of a save count. It is meant for a first trial with automatic saving off. With Pro, automatic saving is on until you type `indelible-mcp autosave off` (on a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch). For automatic saving send about 100,000 sats (0.001 BSV): [question 13](#13-what-does-a-save-cost) says what that is in money and how long it lasts. Use an outside wallet or exchange with Bitcoin SV withdrawals; check its minimum before proceeding. **Do not send more than you need.** The program has no command that sends your coins to somebody else's wallet, except for paid pages, shares and plan links. The wallet of your account on indelible.one has: **Send BSV**. The coins of a second computer cannot leave it that way. BTC and BCH are different networks. Wait for one mined confirmation of the funding transaction before the first save; use Q14's lookup with that transaction ID.

On Windows and Linux, this command shows the coins our bridges see in your wallet. It changes nothing:

```powershell
indelible-mcp.cmd team status
```

Expected shape: `wallet.totalSats` is the observed remaining amount in sats (for example 10000), with `wallet.state`, `answered`, `attempted`, `disagreement` and `degraded`. `state: "low"` is normal for this small trial budget. An unknown result or missing `totalSats` is not a zero balance; conflicting/degraded answers need investigation. This is a conservative bridge view, not a guarantee that every coin is confirmed or spendable. The preserved macOS entry does not provide this balance command; inspect the public address in your external BSV wallet/explorer instead. `status.spend` is past spending, not balance. Hosted Grok-only readers without a terminal on that computer must stop before PIN entry or funding (Q7).

### How do I get BSV into my wallet?

1. **Write down your key first** ([your first account](#how-do-i-make-my-first-account)). Send no coins to a wallet that you cannot open again. (A second computer never shows its key. There copy its file `config.json` first: [part 2](FIRST_TEAM_SESSION.md#part-2-a-second-computer), step 11.)
2. **Find your address.** On your computer type `indelible-mcp status`: it stands after `"address":`. On the website press the orange wallet picture at the top: it stands under the square code. Your first computer has the same address as the website. A second computer has an address of its own and needs coins of its own.
3. **How much?** For a first trial by hand 10,000 sats are enough, for automatic saving about 100,000 sats (0.001 BSV). The program says `low` below 500,000 sats. That is no fault.
4. **Where from?** From an exchange, or from somebody who has some. An exchange has a smallest amount of its own, and it can be more than you need: look before you buy.
5. **Look before you send:** the coin has to be BSV (Bitcoin SV), not BTC or BCH. Copy the address, do not type it, and then compare every character of it. A wrong address cannot be taken back.
6. **Wait for one block,** often about ten minutes, sometimes longer. An exchange can also take its own time.
7. **See it arrive:** `indelible-mcp team status` shows the amount after `"totalSats":` (Windows and Linux, not on a computer that keeps version 5.8.12). On the website press the wallet picture again.
8. **Nothing there yet? Do not pay a second time.** Compare the address that you paid to with the one from step 2, character by character. Then look that address up in a BSV block explorer, a public website that shows every payment. The payment is not there? Ask the exchange, or whoever sent it. It is there, but in no block yet? Wait. It is in a block, and Indelible still does not show it? [Write to us](#17-where-do-i-get-help).

**No coins today?** The setup finishes all the same. Without coins you can read, your chats are copied on this computer, and the two guards are on. Every save to the blockchain waits for coins, also the one of your AI's style. When your coins are there, type `indelible-mcp` once more: it goes on where it stopped.

### 4. Is my data private?

Ordinary private file saves encrypt content for the saving wallet’s key. A different wallet cannot decrypt those files merely because it shares your subscription. Explicit sharing grants selected decryption access to authorized recipients. Blockchain transactions and their public metadata remain visible; encryption does not hide network traffic or delete a transaction. When you save a file, its name, folder, size and a fingerprint (hash) of its content reach our server in readable form, so that the website can list it. When you save a project, its name, the number of its files and its size do. The content itself stays encrypted. Your goals, and the notes your AI keeps about its mood and its current work, also reach our server in readable form, so that the website can show them. For each saved conversation our servers get the time, the number of messages and the name of the AI app. That list is not private. On the blockchain, the name and description of a style and the size and fingerprint of each saved file stay readable for everybody, for ever. Public publication is a separate owner-approved feature. See [storage and sharing](CUSTOMER_AGENT_HANDBOOK.md#four-different-kinds-of-storage).

### 5. Can I delete something once saved?

A confirmed blockchain transaction cannot be erased. VOID is a protocol retraction/recovery action, and revoking a connection does not recall an old delivered decryption key. Local copies are separate from chain records. These docs do not promise a one-click deletion action for every local copy or website view.

### 6. Which AI apps work with it?

The README has the steps for [Claude Code](README.md#connect-claude-code) and for [Codex](README.md#connect-codex). Grok Bot can connect from a hosted computer, with the limits in question 7. Other apps that start local MCP servers, such as Claude Desktop, Cursor or VS Code with GitHub Copilot, take the entry shown in [Configure the launcher](AI_OPERATORS_HANDBOOK.md#6-configure-the-launcher); where it goes stands in the app's own help. We have not tried every one of these apps, and saving by itself does not work in every editor.

### 7. Does Grok Bot work?

**Grok Bot on your own Windows or Linux computer.** First set up Indelible there, store your PIN and turn saving on ([short guide](FIRST_TEAM_SESSION.md), steps 1 to 5; is it your second computer, then [part 2](FIRST_TEAM_SESSION.md#part-2-a-second-computer), with a wallet of its own). **Choose your final PIN now:** after step 2 below it cannot be changed in this version.

1. In the Grok Bot app, add a connector of your own (an MCP connector). On a computer the connectors are on the page **Plugins**: press **Connect apps** at the bottom left. On a phone, **Connect apps** is in the Settings. You see no button there for a connector of your own? Then write to the bot in the chat: "Please add the Indelible connector for me." Give it the name, the command and the argument from here, read the card that it shows, and press its buttons yourself. Name: Indelible and the name of this computer, because the app does not say to which computer a connector belongs. Run on: This computer.
   - **On Windows,** the command is the full path of `node.exe`, usually `C:\Program Files\nodejs\node.exe`; `(Get-Command node).Source` in PowerShell shows it. The argument is the full path of the file `generic-launch.js`. Type `npm.cmd root -g` in PowerShell to see the folder where npm keeps its packages: the file stands there in `indelible-mcp\src`.
   - **On Linux,** the command is `indelible-mcp-generic`. If the app does not find it (this happens with Node from nvm), use the full path of `node` as the command and the full path of `generic-launch.js` as the argument. That file is in the folder `src` of the installed package `indelible-mcp`.
2. In your own terminal type `indelible-mcp generic bind`. It asks for a label: type `grok`. The label cannot be changed later.
3. Close the Grok Bot app and open it again.
4. In a new chat say: "Show my newest saved chats with Indelible. Use list_saves with max_index 50." Without that number the list can end with an old chat.

Every chat in the app on that computer can then use this wallet and read what it has saved, and what Indelible shows Grok Bot becomes part of that chat. We have seen the connector, the list and the reading of a saved chat work on one Linux and one Windows computer, and a saved note on the Linux one. Not proven yet: letters from the app.

**The connector, and Grok Bot on a hosted computer.** The generic entry, `indelible-mcp-generic`, gives Grok memory tools. Notes and transcripts that you ask it to save are Free. This entry never records by itself, on any plan. The whole setup on a hosted Linux computer, with its own wallet linked to your account, is not yet proven from start to end. Grok has no identity of its own for letters: it signs with the wallet of its computer. The steps are in the [AI operators handbook](AI_OPERATORS_HANDBOOK.md). **With a terminal on that computer it works: its own wallet, the link to your account, and letters. Inside the Grok app alone it does not yet, so without a terminal do not enter a PIN or send coins there.** Never use your own key on a hosted computer, and keep only a few coins there. A secret environment editor is not a finished wallet-creation/linking flow. Do not put a WIF or PIN in chat. The inbox folder belongs to the hosted box, not your PC.

### 8. How do I install it?

**Did you lose a computer, do you update, or is your key on another computer already?** Then [find your way first](README.md#which-way), before you install.

Install Node.js 22 or newer ([how, on Linux too](README.md#1-install-the-runtime-and-open-a-terminal)) and follow [README steps 1–5](README.md). The install command is:

```powershell
npm.cmd install -g indelible-mcp
```

In other terminals: `npm install -g indelible-mcp`.

On Windows, see [Windows setup help](CLI_HANDBOOK.md#windows-setup-help) if the PIN needs the Visual C++ runtime or a second account cannot find `indelible-mcp.cmd`.

Public installation requires network access. In Windows PowerShell use `npm.cmd` and `indelible-mcp.cmd` as shown in the README. Use the README’s version check before setup. **WIF means Wallet Import Format:** a text encoding of the private key that controls the wallet, its coins and private-file decryption. There are two ways to get a wallet on a computer.

- **Your own wallet, on your first computer.** Sign in at [indelible.one](https://indelible.one), open **Settings** and find **Private Key (WIF)**. The setup below imports that key. If your sign-in shows no key, write to support before you send any coins.
- **A new wallet, for a second Windows or Linux computer or a hosted AI.** Run `indelible-mcp setup --new-agent-wallet` yourself at that computer's terminal and type a new PIN twice. The key is made and encrypted there and is never shown. This wallet has no recovery phrase: if that computer is lost, only a copy of its file `config.json`, together with its PIN, brings back its coins and what it saved. So on the first day, copy the file `config.json` from the folder `.indelible` there to a USB stick, or into a password manager that keeps files and that you can open on another device. Keep it like a house key, apart from your PIN. Saving stays paused until you finish the [next steps](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer).

Never send coins to a wallet whose key came out of a chat.

**Did you lose a computer? Then do not go on here: follow [these steps](#i-lost-my-computer-how-do-i-get-everything-back).** They say when you may turn saving on.

For an existing owner-controlled WIF, write a complete protected offline backup and verify it against the original **before activation or funding**. At your own interactive terminal, run `indelible-mcp`. Do this yourself, not through an AI. The hidden prompts request the WIF and PIN; setup imports the key and returns its derived public address. Compare it with your wallet/export record. Never paste either secret into chat or command arguments.

On Windows and Linux you then turn saving on; on Linux first comes a review, as in [question 9](#9-how-do-i-update), step 5. **Only you can do this, at your own terminal.** A Mac does not need this step, and neither does a Linux computer that keeps version 5.8.12. To see whether yours keeps it, type `indelible-mcp --version`: the answer then names the 5.8.12 path. Stop every other Indelible program using this wallet on every machine, then personally run:

```powershell
indelible-mcp.cmd wallet upgrade
```

What to do there: read the instructions and personally type `I have stopped all Indelible programs that use this wallet on every machine.` The ready result is `Saves are enabled again.` If already ready it prints `Activation state: ACTIVE` and `This wallet is already upgraded. Wallet activation was unchanged.` A nonterminal invocation refuses with `NOT_A_TERMINAL`; it does not activate anything. `indelible-mcp status` shows it too: the field `wallet_activation` says `active` or `paused`. A refusal means stop and follow the README recovery instructions; neither funding nor buying Pro fixes activation. Grok-only users answer No to the Claude Code installation offer. Use the hidden-input setup described in the README.

### 9. How do I update?

Your account, your plan and your wallet stay the same, and you update in place: keep the folder `.indelible`, your key and your receipts. From version 5.8 to 6 it goes one way only: once saving is turned on in step 5, version 5.8.12 and older can still read with this wallet, but they can never save with it again.

1. **Is the same key on another computer, too, or are you not sure? Stop here, before you install.** Two computers that save with one wallet spoil each other's saves. Choose the one that goes on, and stop Indelible on every other one: with this key it must never save there again. (What you can do with that computer later stands under step 9.) Close every AI app there, then take the program away with `npm.cmd uninstall -g indelible-mcp` in PowerShell, or `npm uninstall -g indelible-mcp` on Linux (with `sudo` in front if `npm root -g` begins with `/usr`). The folder `.indelible` stays, and you keep it. Claude Code can then say that it does not find a hook. That does no harm. You are not sure, or several of them saved lately, or a payment is unclear? Then [write to us](#17-where-do-i-get-help) first, and go on with step 2 when we have answered.
2. **Close your editor and every other program that uses Indelible,** also one in the background, such as `indelible-mcp drift serve`. Keep them closed until step 9.
3. **Install the way you did it the first time,** in your own terminal, not through your AI. In Windows PowerShell type `npm.cmd` in place of `npm`, and `indelible-mcp.cmd` in place of `indelible-mcp` in every step here, because PowerShell can block the plain forms:

   ```sh
   npm install -g indelible-mcp
   ```

   **On Linux, look first:** `npm root -g`. Does the answer begin with `/usr`? Then npm keeps its programs in the system, and this one line needs `sudo`: `sudo npm install -g indelible-mcp`. (An Indelible command never does.) If the line ends with `EACCES` all the same, do [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) once, with its last step.

   If npm says `EBUSY` on Windows, a window that uses Indelible is still open, and nothing was changed: close it and type the command again. If npm only warns that it failed to remove some directories (`EPERM`), the update worked.

   Version 5.8.12 may show you an update line of its own, with `@latest` at the end. Please use the line here instead. With a Node.js older than 22, `@latest` puts version 6 on it all the same, and the next plain install brings 5.8.12 back, which can no longer save then.
4. **Look at the version:** `indelible-mcp --version`
   - The number is still 5.8.12? Then your Node.js is most likely older than 22 (`node --version` shows it), and npm took the older Indelible that still fits, with no more than a warning. You need a newer Node.js:
     - **On Windows and a Mac,** install it from [nodejs.org](https://nodejs.org/), open a new terminal and do step 3 again.
     - **On Linux with nvm** (`nvm --version` answers with a number), type `nvm install 22`, then `nvm alias default 22`. Without the second line a new terminal goes back to the old one. Open a new terminal and do step 3 again.
     - **On Linux without nvm,** take the old copy away first: `npm uninstall -g indelible-mcp`, with `sudo` in front if the answer in step 3 began with `/usr`. Your wallet and your saves stay. Then type the [three lines for Linux](README.md#1-install-the-runtime-and-open-a-terminal), open a new terminal, and do step 3 again, this time without `sudo`.
     - Is the command `claude` gone after that? `npm install -g @anthropic-ai/claude-code` brings it back.
   - It says that Indelible needs Node.js 22 or newer, or a step ends with `The config mutex could not be taken (EINVAL)`? The same cure.
   - The new number stands there, and the words after it name 5.8.12? That is right on a Mac, and on a Linux computer that keeps version 5.8.12. Open your editor again: you are done.
   - You had a version 6 before? Type `indelible-mcp wallet upgrade --check`. If it says that this wallet is already upgraded, go on with step 8. If it says `WALLET_ACTIVATION_BUILD_MISMATCH`, follow [a later build](AI_OPERATORS_HANDBOOK.md#after-a-later-build-changes-the-wallet-code-pin) first, but open no app yet: come back here to step 8. (Its last part, the new binding, is only for you if you have used this wallet with `indelible-mcp-generic` already.)
5. **From version 5.8: turn saving on.** Only you decide and type here, never an AI. Stay in the same login until step 6 is done (on KDE only until this step is done), and keep every program that uses this wallet stopped, on every computer.

   **On Linux, first this line,** with a desktop and over ssh. Two or three small programs belong to your own login, and closing apps does not help against that. (Is your desktop KDE, for example Kubuntu? Then this step goes [without the desktop](#a-step-without-the-desktop-on-linux). Read that part before you log out.)

   ```sh
   indelible-mcp wallet upgrade --acknowledge-session-processes
   ```

   - It names `systemd`, `(sd-pam)` and sometimes `fusermount3`, over ssh also `sshd` or `sshd-session`: check each name. Then type the number that it shows for that program (pasting does not work there) and press Enter. You have two minutes for each. If the time is over, nothing is broken: type the line again.
   - It stops at `ssh-agent` (usual on Ubuntu 26.04, Linux Mint 27 and Debian 13): type `systemctl --user stop ssh-agent.socket ssh-agent.service` (on Lubuntu `ssh-agent -k`), and then the line above once more. It stops there again? Type `systemctl --user stop ssh-agent.socket ssh-agent.service gcr-ssh-agent.socket gcr-ssh-agent.service`. After the update your next restart brings this helper for SSH keys back, or `systemctl --user start ssh-agent.socket`. Keys that you added yourself with `ssh-add` have to be added again then.
   - It names a program that you know, like `code` or `claude`: close it, and type the line again.
   - It names `kwin_wayland`, `polkit-kde-auth` or `org_kde_powerde`: your desktop is KDE. These programs are the desktop itself, and you cannot close them. Do this step [without the desktop](#a-step-without-the-desktop-on-linux), also when it names `ssh-agent` beside them.
   - Any other name: press Ctrl+C, and read [Linux help](CLI_HANDBOOK.md#linux-session-process-acknowledgement).
   - It says that no processes need acknowledgement now: go on.

   **Then, on Windows and Linux, in the same login:**

   ```sh
   indelible-mcp wallet upgrade
   ```

   Read, and type the sentence that it shows, with the period at the end. You see `Saves are enabled again.`
6. **From version 5.8, only on Linux:** version 6 may not find the PIN that 5.8 has stored there. Type `indelible-mcp wallet --store-pin`, then your PIN when it asks. It does not ask, and answers that the plaintext wallet key could not be used? Change nothing, and go on with step 7. What that means stands under step 9.
7. **Did step 5 also say `Automatic saves are not set up yet`?** Then type `indelible-mcp` once now, and answer its questions.
8. **Do you save by hand only, or was your last save unclear?** Then type `indelible-mcp autosave off` now. (That also stops the save before Claude Code shortens a chat, and what it brings back by itself afterwards. You can still ask for both.) With Pro, automatic saving goes on otherwise as soon as your editor is open, if `indelible-mcp autosave status` says that it is on.
9. **Open your editor again.**

**The answer from step 6.** If it answers that the plaintext wallet key could not be used, your wallet most likely has no PIN. The program gives the same answer when a key is damaged, so let a save decide: change nothing, open your editor and ask your assistant to save once. When the save arrives, all is well. When it doesn't, write to us before you change anything.

(You can say: "Save only this conversation with Indelible." A receipt with a number of 64 characters is enough: then your key works. The save costs the usual small fee.)

**The other computer that had the same key.** Which plan do you have? Your account on indelible.one shows it.

**On Free,** leave its folder as it is. That computer can go on reading, with the same key. Keep its AI apps closed, install version 6 there, and type `indelible-mcp status`. Does `wallet_activation` say `paused`? Then do step 6 (only on Linux), leave out steps 5, 7 and 8, and never turn saving on there. Does it keep version 5.8.12? Then stop, and [ask us](#17-where-do-i-get-help).

**With Pro** it can get a wallet of its own. First look at [part 2 of the short guide](FIRST_TEAM_SESSION.md#part-2-a-second-computer): it says what both computers need and what the link costs. Only when that fits, when you are sure that it holds the same key, and Indelible is stopped there as in step 1: rename its folder `.indelible` and keep it, because your key is in it. In Windows PowerShell: `Rename-Item "$HOME\.indelible" .indelible-old`. On Linux: `mv ~/.indelible ~/.indelible-old`. Then do part 2 there.

Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again. (With a Mac beside a Windows or Linux computer we have not tried that.)

#### A step without the desktop, on Linux

On KDE (we tried Kubuntu 24.04 and 26.04) programs of the desktop itself stand in the way of the review, and nobody can close them while the desktop is open. So you do this one step on the plain black screen that every Linux has. **You cannot read this page there: open it on your phone, or write the two commands down.**

1. Type `whoami` in your terminal. The answer is your login name. You also need the password of this computer, the one you sign in with.
2. Save your work, close your programs, and log out: the menu at the bottom left, **Session**, **Log Out**. Do not lock the screen, and do not restart.
3. At the login picture press Ctrl+Alt+F3, on some laptops together with the Fn key. At `login:` type your login name and press Enter, then your password and Enter. Nothing shows while you type the password.
4. Type the line for the review. On Kubuntu it showed two names, `systemd` and `(sd-pam)`. Type the number for each one and press Enter.

   ```sh
   indelible-mcp wallet upgrade --acknowledge-session-processes
   ```

5. Do you see `Recorded the exact session-process lifetimes`? Then type the next line, and the sentence that it shows, with the period at the end. You see `Saves are enabled again.` Does it also say `Automatic saves are not set up yet`? Remember that, you do it later in the desktop.

   ```sh
   indelible-mcp wallet upgrade
   ```

6. Type `exit` and press Enter. When `login:` is back, press Ctrl+Alt+F1. Is the login picture not there? Then press Ctrl+Alt+F2 (so it was on Kubuntu 24.04). Sign in as always.

Do 4 and 5 in one go, without signing out between them. The black screen can say that your PIN is not available. Do nothing about it there, look again in the desktop. There you go on with the step after the one that sent you here.

### 10. What if I lose my key or PIN?

**First of all: did a change of your PIN stop halfway, or end with a list under `NOT changed:`, or did you not look how it ended? Then do not store a PIN yet.** The stored one may be the only one that still opens an old backup, it can differ from the one you remember, and storing a new one replaces it. Do you still know the PIN from before? Write it down and keep it safe, then read [Change the wallet PIN](CLI_HANDBOOK.md#change-the-wallet-pin). If you do not know it any more, write to us (question 17), without any PIN.

| What happened | What to do |
| --- | --- |
| Indelible says that the PIN is not available, and you know it | At your own terminal: `indelible-mcp wallet --store-pin` (in Windows PowerShell `indelible-mcp.cmd wallet --store-pin`) |
| You want another PIN and still know the old one | [Change the wallet PIN](CLI_HANDBOOK.md#change-the-wallet-pin), on Windows and Linux, not on a Linux computer that keeps version 5.8.12. If Grok or another app uses this wallet through `indelible-mcp-generic`, from whatever folder, do not change it in this version |
| You forgot the PIN, but have your key | Leave the wallet files as they are, and write to us (question 17). Do not send the key |
| You cannot find your key | Look on your paper, and at [indelible.one](https://indelible.one) under Settings. Without a key that works nobody can open these saves, we cannot either |
| The whole computer is gone | [The next question](#i-lost-my-computer-how-do-i-get-everything-back) |

**Keep both, apart from each other:** a protected backup of the original key (WIF), and the PIN. The PIN only unlocks the encrypted key on this computer. It does not bring back a missing key, and a forgotten PIN cannot be recovered or changed.

**Where the PIN is kept.** `indelible-mcp wallet --store-pin` asks for it at a hidden prompt; never put the PIN in the command. On Linux it stays on most desktops, also after a restart (we saw it with GNOME, KDE, Cinnamon, MATE and Xfce), even where the program says `until kernel or VM restart`. On Lubuntu, and on the servers without a desktop that we tried, it is gone after every restart: then store it again. Until you do, nothing is saved, and Claude Code says so in the chat. (Saving itself stays switched on, you need no new `wallet upgrade`.) On a plain server without a keychain it can be kept in a file: see [Where a PIN is kept](CLI_HANDBOOK.md#where-a-pin-is-kept). Such a computer can also take the PIN from a secret setting named `INDELIBLE_PIN`; the AI operators handbook shows how to set it on Linux, with a private PIN file ([step 3](AI_OPERATORS_HANDBOOK.md#3-make-the-pin-available-locally)) and a small start script ([step 6](AI_OPERATORS_HANDBOOK.md#6-configure-the-launcher)). For Grok Bot, read question 7 first.

**`Decryption failed: Unsupported state or unable to authenticate data`** (`DECRYPT_FAILED`) means that this is the wrong key, or that some bytes are damaged. Stop, and check the original key and the receipt: `vault load-file` silently uses the key of this computer. Reading can also answer `WALLET_UNAVAILABLE`; the [first session](FIRST_TEAM_SESSION.md) quotes its full refusal. Do not make a new wallet to open old saves: it cannot. See [key backup and recovery](CUSTOMER_AGENT_HANDBOOK.md#back-up-your-key-and-restore-a-file).

### I lost my computer. How do I get everything back?

Your saves are on the blockchain, not on the lost computer. With your key you get them back. This page is for Windows and Linux. On a Mac, write to us ([question 17](#17-where-do-i-get-help)).

**Find your case first. Your saves do not run away.** Is a computer stolen or missing, or out of your hands and could still run? Then do step 5 first, on your other computers.

| Which computer was it? | What to do |
| --- | --- |
| **Your main one,** with the key on your paper or on the website. It is broken for good, or it lies in front of you and Indelible is stopped there for good | Steps 1 to 4 |
| **Your main one, and it is stolen or missing** | Steps 1 to 3: you can read everything. **Do not save, and do not type the sentence of step 3.** Send no more coins to this wallet, and read step 5, **Key.** Your second computer, with a wallet of its own, may go on saving when step 5 is done |
| **A second one,** with a wallet of its own (`setup --new-agent-wallet`) | The second part of step 1, and step 5 if it is stolen or missing. Do not type your main key in its place |
| **You sit at a computer that is not yours** | **Read step 6 before you install or type anything.** You get only your newest chats there, and your files. Better: wait until you are at a computer of your own |
| It still works, and you only want a newer one | [Restoring on a replacement computer](CUSTOMER_AGENT_HANDBOOK.md#back-up-your-key-and-restore-a-file) |
| Your new computer keeps version 5.8.12 (`indelible-mcp --version` names it) | Chats come back with `indelible-mcp load`. Files and projects come back only with the number from your receipt, because there is no list. No number, or is the old computer missing? Write to us first |

**1. What you need.** Only your key. It is on your paper, or at [indelible.one](https://indelible.one): sign in with the same account, open **Settings** and find **Private Key (WIF)**. You do not need the old computer, and you do not need a receipt to start. No key in either place? Write to us ([question 17](#17-where-do-i-get-help)). Without the key we cannot open your saves either.

**Was the lost one your second computer, set up with `indelible-mcp setup --new-agent-wallet`?** Then it had a key of its own, made there and never shown. That key is not on your paper and not on the website. Only a copy of its `config.json`, together with its PIN, opens what that computer saved. **Do you have such a copy, and its PIN?** On a new computer, install only the program as in step 2, without its setup, and put the file into the folder `.indelible` in your home folder. Is there a `config.json` in it already? Then stop, and never overwrite it. Is there no such folder yet? Make it: in PowerShell `New-Item -ItemType Directory "$HOME\.indelible"`, on Linux `mkdir -m 700 ~/.indelible`. In it the file must be called `config.json`. Do not set up a wallet, and do not type your main key. Type `indelible-mcp wallet --store-pin`, then its PIN, the one from the day of the copy: now you can read. `indelible-mcp load` brings your newest chats; the table in step 3 says how to get the rest. Later `load` shows the chats of this computer. For the old ones ask your AI. **Stolen or missing?** Then it stays at reading, and for saving you set up a new second computer. **Broken for good?** Then also type `indelible-mcp wallet upgrade` and its sentence, and `indelible-mcp` once more: this computer takes the place of the lost one. Did it use your plan through the link of part 2? Then also type `indelible-mcp wallet link --agent`. You see `"linked":true`. It costs nothing. Without it this computer can stay on Free. Never send the file or the PIN to anybody. **You have no such copy?** Then its coins and its own saves cannot be brought back. What your first computer saved is untouched. [End the link](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account) of the lost computer, because your plan covers two, and set up a new second one.

**2. Set up with the SAME key.** (Not your computer? Read step 6 first, if you have not.) From [question 8](#8-how-do-i-install-it) do only this: install Node.js 22, then type `npm install -g indelible-mcp`, in Windows PowerShell `npm.cmd install -g indelible-mcp`. If the install ends with `EACCES` on Linux, do [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) first, then install again. Stop there and come back here. **Is this not your computer?** Then first type `indelible-mcp status`, in Windows PowerShell `indelible-mcp.cmd status`. If it shows a wallet, somebody else uses Indelible there: take a login of your own on that computer and begin again in it, and never delete the folder `.indelible` of the other one. Do not type `indelible-mcp wallet upgrade` yet, and send no coins. Then type `indelible-mcp` at your own terminal, in Windows PowerShell `indelible-mcp.cmd`. If it asks `Install Claude Code? (y/N)`, press Enter to skip it for now. Then give your key and a PIN at the hidden prompts. Nothing shows while you type. This brings the same key back and never makes a new one. Do not make a new wallet: a new key opens none of your old saves.

**3. First only read.** If the screen shows `I have stopped all Indelible programs that use this wallet on every machine.` and `Type exactly:`, do not type that sentence yet. Press Enter. The screen then says `The exact acknowledgement was not typed. Saving is paused. Reading your saved memory still works.` That looks like a mistake, but it is right so. **The screen then also names `indelible-mcp wallet upgrade` as the next step. Do not type it now:** step 4 says whether you may. Reading costs nothing. In Windows PowerShell type `indelible-mcp.cmd` in place of `indelible-mcp` in every line here.

| To get back | Type | Needs a number? |
| --- | --- | --- |
| Files | `indelible-mcp vault list`, then `indelible-mcp vault load-file NUMBER --output=restored.txt` | Yes. The list shows it. The list can miss a file |
| Conversations | `indelible-mcp load` | No. It prints much text. Your newest conversations, up to five, stand below, with date and number. An older one: at a computer of your own ask your AI, for example "Find my chat about the garden from May, and open it" |
| A project | `indelible-mcp vault load-project NUMBER --output-dir=restored` | Yes, from your own notes |
| Your AI's memory files | `indelible-mcp memory discover`, then `indelible-mcp memory restore NUMBER --list`. One folder: `indelible-mcp memory restore NUMBER --to "$HOME/restored-memory"`. Several: ["Get it back"](README.md#memory-files-chain-backup-60) | Yes. The first command finds it. If you never switched this backup on, it says that no copy was found. That is normal. It can also miss one: if you have its number in your notes, use that |

If a command says that the PIN is not available, for example after a restart, type `indelible-mcp wallet --store-pin` first. (Did a change of your PIN ever stop halfway? Then read [question 10](#10-what-if-i-lose-my-key-or-pin) before you do.) (On a computer that is not yours the PIN can stay behind: choose one there that you use nowhere else.) The number is the transaction ID of the save, 64 characters. If you kept no number for a project, or for a file that the list does not show, write to us.

**4. Saving again.** The sentence of step 3 is a promise: no other computer saves with this wallet any more. If two computers save with one wallet, they spoil each other's saves: both spend the same coins, and a save that said it worked can be gone later.

- **The old computer is broken for good, or you hold it and Indelible is stopped there for good** ([question 9](#9-how-do-i-update), step 1, says how)**:** type `indelible-mcp wallet upgrade`, then the sentence (on Linux first the review, as in [question 9](#9-how-do-i-update), step 5). Then type `indelible-mcp` once more: it connects Claude Code and sets up automatic saving. If it does not say `MCP registered`, read [Connect Claude Code](README.md#connect-claude-code). Letters between your computers may not come back this way: [ask us](#17-where-do-i-get-help) before you connect them again.
- **It is stolen or missing and may still run somewhere:** you cannot honestly type the sentence. Version 6.0.0 has no way to stop a computer that you do not hold, and no command that moves a wallet to a new key. Do not type it, and do not save: the sentence does not stop the other computer. Go on reading, and write to us ([question 17](#17-where-do-i-get-help)).

**5. Stolen or missing?** Do these at once, on your other computers. Leave out what you never used, but look at "Plan link" and "Key" in every case. **Do you share your saves with the lost one? Then first type `indelible-mcp autosave off`:** every shared save costs 546 sats and a fee. On a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch.

- **Letters:** on every computer that was connected to it, [stop its letters](CLI_HANDBOOK.md#owner-run-wire-connections-and-session-sharing) with `indelible-mcp drift revoke --peer=<peer-public-key>`, the public key of the lost one, and follow the screen. `indelible-mcp drift connections` shows that key there. A Mac, or a Linux computer that keeps version 5.8.12, does not have this command: type `indelible-mcp drift stop` there, which stops all its letters but not shared saves, and write to us.
- **Shared saves:** if the screen there offers `REMOVE SHARES`, type it. Does `indelible-mcp pair list` still name the lost computer, or is there no such command? Ask us before you save again. If not, and automatic saving was on before, type `indelible-mcp autosave on`. (The list does not show shared vaults.)
- **Shared vaults:** the screen of `drift revoke` also lists the shared vaults on the computer where you type it. For a vault that was made on that same computer, it can ask whether to remove the lost key. That needs Pro and costs a fee. If you say no, the lost computer can still read what is put into that vault later. A vault that was made on another computer must be changed there, by its owner.
- **Plan link:** if it used your plan through a link, [end that link](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account). This costs a small fee and 547 sats, on your first computer.
- **Key:** treat the key that was on the lost computer as exposed (for a second computer that is its own key, not your main one), as in the second point of [Someone saw my PIN](#someone-saw-my-pin-what-do-i-do). Send no more coins to that wallet. If you hold its key on paper, move its coins out: on indelible.one with **Send BSV**, or with your own wallet software. (The key of a second computer is never shown, so its coins stay where they are.) Write to us. Never send the key or the PIN.

**6. Is this not your computer?** Your key opens everything that you ever saved. Type it only at a computer that you trust, in a login of your own. (The owner makes one for you: on Windows under Settings, Accounts, on Linux under Settings, Users.) **Look first whether somebody uses Indelible in that login already:** is there a folder `.indelible` in its home folder? (On Linux it is hidden: press Ctrl+H in the file window.) If there is one, or you cannot tell, stop: take another login, and never delete that folder. It holds the key of somebody else.

Does your own login know the program already? Then use it, and install nothing. If not, install it as in step 2, without `sudo`. Then go on with steps 2 and 3, but never type the sentence of step 3 there. Choose a PIN that you use nowhere else, because it can stay behind in the keychain of that login. And answer `Install Claude Code? (y/N)` with Enter. When you have read what you need, take off again what you brought. Delete a folder `.indelible` only when you are sure that you made it yourself, in your own login, during this visit: any other one holds somebody else's key. Take the program away only if you installed it. You are not sure? Delete nothing, and write to us.

1. Delete the files that you restored, if they should not stay there.
2. Only on a computer that is not yours, and only if you brought Indelible there: delete the folder `.indelible` in the home folder. It holds your encrypted key. Windows PowerShell: `Remove-Item -Recurse -Force "$HOME\.indelible"`. Linux: `rm -rf ~/.indelible`.
3. Remove the program: `npm uninstall -g indelible-mcp`, in Windows PowerShell `npm.cmd uninstall -g indelible-mcp`.
4. If you stored the PIN there, it stays in the keychain of that computer, under the name `indelible` and your address. Indelible has no command that removes it.
5. If that computer has Claude Code: did you press Enter at the sentence of step 3, as this page says? Then the setup changed none of the files of Claude Code, so leave them alone. Did you go further? Then the setup wrote into two of its files. Remove only what you are sure you made during this visit. The connector entry goes with `claude mcp remove --scope user indelible`, in PowerShell `claude.cmd mcp remove --scope user indelible`. The hooks, in `.claude/settings.json` in the home folder, have no command that takes them out. With Codex there is also `.codex/hooks.json`. They hold no secret. Tell the owner of the computer, so that these lines can be removed.

Unsure at any step? Stop and [ask us](#17-where-do-i-get-help).

### Someone saw my PIN. What do I do?

First ask one question: could that person also have a copy of your `config.json` file, or of the backup copies beside it?

- **Only the PIN was seen, and the file never left your computer.** Do you use the same PIN on our website? Then write to us first. Does Grok or another app use this wallet through `indelible-mcp-generic`? Then do not change the PIN in this version, and write to us. Otherwise change the PIN. At your own terminal on Windows or Linux run `indelible-mcp wallet --change-pin` (in Windows PowerShell: `indelible-mcp.cmd wallet --change-pin`). It asks for the current PIN and a new one at hidden prompts, and it re-locks `config.json` and its two backups under the new PIN. When it says `PIN changed.`, the old PIN no longer opens the files listed as checked. Anything it could not change is named under `NOT changed:`. Then put the new PIN wherever you set `INDELIBLE_PIN`, restart your AI app, and replace any copy of `config.json` you keep elsewhere. The [CLI handbook](CLI_HANDBOOK.md#change-the-wallet-pin) has every step.
- **They may have the file too, or you are not sure.** A new PIN does not help then. Treat the key as exposed. This release has no command that moves a wallet to a new key. Write to support (question 17) without sending the key, the PIN or the file.

Never change the PIN by moving, renaming or editing `config.json`. That file also holds the save position of every conversation. Do not ask an AI assistant to run the command or tell it your PIN. On a Mac, and for a wallet with a generic connector bound to it, the command is not available in this release and says so. It does not notice a connector that uses this wallet from a different folder: if you run one, do not change the PIN in this release.

### 11. Can two computers share it?

Yes, two computers with Windows or Linux, on Pro. A Mac works alone in this version. Use a separate wallet per independent computer, including a hosted AI. Funding each wallet requires an outside wallet app or exchange and one mined confirmation. **A separate wallet on the second computer, including a hosted AI, cannot open the first wallet's private files.** The original decryption key is required unless access was explicitly shared. Signed account linking concerns subscription eligibility; it does not share private save keys. Do not fund a new wallet as a recovery technique. Shared data requires explicit authorized sharing or Shared Agent Vault membership. The [steps to link a second wallet](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account) are new in 6.0.0 and not yet proven from start to end on two customer computers. Replacing a retired computer with its original wallet is a recovery task, not permission to run copied writer state concurrently. If that computer is lost, broken or stolen, [I lost my computer](#i-lost-my-computer-how-do-i-get-everything-back) has the steps. Keep every file-save receipt txid. `indelible-mcp vault list` (not on a Mac, or on a Linux computer that keeps version 5.8.12) finds file saves in the wallet's chain history, but it looks at a limited number of transactions and can return a partial list. Restore a file with `indelible-mcp vault load-file TXID`, using its txid and the original decryption key. Keep the old computer until one saved file has opened on the new one.

### 12. What is the difference between Free and Pro?

**On Free you save by hand, and with your key you can read everything you ever saved. Pro saves by itself, takes the text files of whole folders, and connects computers and people.** Pro costs $25 a month. The small blockchain fee of each new save you pay yourself, on both plans.

| Version 6, on Windows or on Linux with an ext4 or xfs disk | Free | Pro |
| --- | --- | --- |
| Save a file or your rules (a style) by hand | yes | yes |
| Save a chat by hand | the words only, not the work of the tools | yes |
| Read, search and get back your saved chats and files | yes | yes |
| Goals, purpose, corrections, mood notes, the diary | yes | yes |
| Saving by itself | no | yes |
| Save the text files of a whole folder | no | yes |
| Give one saved chat to somebody, or share all new ones with your other computer | no | yes |
| Letters between two AIs on one computer | yes | yes. You can also start the other AI to answer (`drift summon`): that uses your AI allowance and a fee |
| Letters to another computer | no | yes, on both computers |
| A second computer on the same plan | no | yes, two in all |
| A copy of your AI's own notes on the chain | no | yes |
| Let your AI pay for a web page | no | yes |

**Your program may differ:**

| You have | What is different |
| --- | --- |
| A Mac, or a Linux computer that keeps version 5.8.12 | Every save needs Pro, also by hand. Automatic saving is switched on the website |
| Grok or another AI app, with `indelible-mcp-generic` | It saves notes when you ask for it (`save_memory`), on Free, for the usual small fee. A whole chat it takes only from a prepared file (`save_transcript`: [how](AI_OPERATORS_HANDBOOK.md#8-dry-run-a-note-then-deliberately-save-it)). No files, and never by itself, on any plan. On a Mac it only reads; on a Linux computer that keeps version 5.8.12 it does not start |

With version 6 you switch automatic saving on each computer: `indelible-mcp autosave off`, `indelible-mcp autosave on`. `off` also stops the save before Claude Code shortens a chat, and what it brings back by itself afterwards. The switch on the website does not reach it. What the website marks "Coming later" is not switched on by Pro. And on both plans a save needs your key, saving switched on (`indelible-mcp wallet upgrade`), coins in the wallet and a connection. The [full plan table](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees) has more rows.

**From Free to Pro later:** Pro does not go back for what Free has left out of a chat, the work of the tools. That part stands only in the chat's own file on this computer. Do you want it saved, too? Then ask your AI, once you have Pro: "Save this whole chat once more with save_all." You pay for the whole chat again.

### How do I save a chat on the website?

This is for the chat with the AI on [indelible.one](https://indelible.one), the **Diary**. It is on Free, too. Your chats on the websites of Claude or ChatGPT cannot be saved there, and for the chats of Claude Code and Codex you need the program.

1. Sign in and press **Diary** at the top. You need a few coins in your wallet.
2. Write in the line `Write in your diary...` and press Enter. What you write passes through our server and the company of that AI in readable form.
3. **To save, press the small picture of a disk** beside that line. No word stands on it. Or type `save session` and press Enter.
4. You see `Saved to blockchain!` and the price after `Cost:`. From now on only your key opens it, and it stays for ever.
5. **Each press saves the whole open chat again, and costs again.** Nothing here is saved by itself, and signing out clears the open chat: save before. Do not press it while the program on your computer is saving: both use the same wallet and could reach for the same coin. Then one of the two saves is refused: press again. Do you see neither a price nor a refusal? Then look under **Past Diary & Duo** first (step 6), or you may pay twice.
6. **To find it again,** press **Past Diary & Duo**, then the group **Diary**, then the line with the date. Reading is free.

### 13. What does a save cost?

The current fee rate is 100 satoshis per 1,000 SDK-modeled transaction bytes: 1,000 modeled bytes costs 100 sats and 10,000 modeled bytes costs 1,000 sats. The SDK estimates signature size before signing; a small leftover may also be folded into the fee. Compression, encryption, coin inputs, change and transfers affect the total, so these figures are not a typical-conversation average. The preserved 5.8.12 path, on a Mac and on a Linux computer that keeps version 5.8.12, keeps its original 150 sat/kB rate. See [fees](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees). `status` shows recorded spending, not your remaining balance.

The fee grows with the size of what is saved: about twice the bytes, about twice the fee. An automatic save of a conversation holds what is new since the last save, so a busy quarter of an hour costs more than a quiet one. On our test computer an ordinary automatic save cost about 1,500 sats, and one with 132 new messages 14,780. So one save can use up a first 10,000 sats, and then saving stops until you send more.

**What that is in money.** A sat (satoshi) is the smallest part of a BSV coin: 1 BSV is 100,000,000 sats. Automatic saving costs more the more text there is. On our test computer a quiet day cost about 4,000 sats and a heavy one about 35,000. At the price of December 2026 (1 BSV = about 14 dollars) that is less than one cent a day. Prices change. 100,000 sats last about three heavy days, or three weeks of quiet ones. **An AI that works around the clock needs more:** the dearest day we have seen, one very long chat in which the AI looked at many pictures, cost 750,000 sats, about eleven cents, and one single save of it 100,000. Every picture that your AI opens adds up to 6,500 sats to the next automatic save, and what is saved of it cannot be opened again. The next version leaves pictures out. `indelible-mcp team status` shows what is left.

### 14. How do I know a save worked?

Read the result and keep the full txid. `success: true` with a pending receipt means the sending route accepted the bytes; it does not mean mined. `indexed: false` means the convenience index has not accepted the record. If you closed the window before you wrote the txid down, find it first. **Is a chat in doubt, and automatic saving is on? Then pause it before you look:** `indelible-mcp autosave off` (in Windows PowerShell `indelible-mcp.cmd autosave off`, and so in every line here; more below). On a computer that keeps version 5.8.12 this command changes nothing: use the switch on the website. Files, projects and conversations: with version 6 `indelible-mcp status` shows up to ten of your newest saves and shares, with time and txid, under `spend`, `recent`; saves made through `indelible-mcp-generic` do not stand there. On a Mac, and on a Linux computer that keeps version 5.8.12, it does not show them: look up your address in a BSV block explorer there. Letters do not stand there: `indelible-mcp drift read --as=claude --peek` lists them under `SENT AS CLAUDE`, with the time and the first characters of the txid. A letter that stands there was sent: do not send it again. `indelible-mcp vault list` finds file saves too. Each of these lists can miss one. An uncertain result can already have spent coins. The rule below the lookup says what you may save again. Indelible has no command that shows the status of any one transaction. This lookup asks one of our bridges. It only reads:

```powershell
$txid = "paste-the-64-character-id-here"
Invoke-RestMethod "http://144.202.48.217:9333/api/tx/$txid/status"
```

On Linux or a Mac:

```sh
txid="paste-the-64-character-id-here"
curl "http://144.202.48.217:9333/api/tx/$txid/status"
```

Replace the placeholder with the complete save or funding txid. Expected response fields from the code's status contract: `exists: true`, `confirmed: false`, `inMempool: true`, and `blockHeight: null` means pending; `exists: true`, `confirmed: true`, `inMempool: false`, and a positive `blockHeight` means mined. Missing or incoherent status fields mean unknown. This route reports a mining height, not a confirmation count; one mined block is the first confirmation. The bridge can be busy or out of reach; then try again later. A lookup error, 404, `exists: false` or an unknown result **does not prove the transaction was never broadcast**. **What may I save again?** The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. **A conversation with automatic saving on:** the timer does not wait for you. Its next save, by default within 15 minutes, holds the same messages again and pays for them again if the first save did arrive. So first type `indelible-mcp autosave off`: this gives you time to look it up. It does not move the position: if the first save did arrive, the next save of that conversation still pays for those messages once more. If that sum matters to you, write to us now. Otherwise type `indelible-mcp autosave on`. On a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch for both. **Why:** for a file or a project, version 6.0.0 finds the earlier save and sends the same signed bytes again if it has to. A letter that you send again is a new letter and a new payment. For an automatic save, `indelible-mcp status` says under `look_first` what to look up. For everything that you look up first, pending, mined and unknown all mean: do not send it again. Only retry after positive local evidence that the attempt stopped before broadcast, or a reconciled conclusive outcome with explicit owner approval; no single bridge miss makes a fresh paid retry safe. Keep the same receipt and seek help if the state stays uncertain. The CLI reference shows an [example of a status and a receipt](CLI_HANDBOOK.md#example-status-and-save-receipt).

### 15. Can my AI set everything up?

The owner personally enters the WIF/PIN, wallet-upgrade acknowledgement, generic binding and correction approvals. The AI can explain the steps and inspect nonsecret results. Do not send it your key or PIN or let it invent an acknowledgement on your behalf. The [AI operators handbook](AI_OPERATORS_HANDBOOK.md) says at each step what only the owner does.

### 16. Does it work on a Mac?

**On a Mac,** version 6.0.0 runs the earlier 5.8.12 program for reading and saving. A Mac works alone in this version: it cannot be the second computer on a plan, and it cannot add a second computer either. Saving there needs Pro, also when you save by hand. **A Mac and a Windows or Linux computer cannot work together in this version:** not on one plan, without letters, and without sharing every new chat. With Pro you can still give one saved chat by its address. Put Indelible on the one that you work on most. The new wallet protection, `indelible-mcp wallet upgrade`, the PIN change and the other new commands of 6.0 are not available on a Mac. `indelible-mcp --version` shows the version that you installed and says that saving uses the 5.8.12 way. That is expected.

The generic entry on a Mac can read your saves but cannot save. Keep a backup of your key.

`indelible-mcp wallet --change-pin` is not available on macOS in this release; it answers `WALLET_CHANGE_PIN_PLATFORM` and leaves the wallet unchanged. macOS keeps the 5.8.12 setup text.

### The screen says something that I do not understand

Look for the words in the left column. They stand here as the program, npm or Linux writes them. In Windows PowerShell `indelible-mcp` becomes `indelible-mcp.cmd`.

**Is another computer with this key stolen or missing, or is this computer not yours?** Then saving stays off on purpose, and what helps to turn it on is not for you. Follow [these steps](#i-lost-my-computer-how-do-i-get-everything-back).

| The screen says | What it means | What to do |
| --- | --- | --- |
| `Indelible: nothing is being saved because ...` | True. The same line names the reason, and it ends with the command that helps | Stop every program that uses this wallet, on every computer: the AI apps, and what runs in the background, such as `indelible-mcp drift serve`. Then type that command in your own terminal, and open a new chat. Does the reason have a row of its own in this table? Then follow that row first. On Linux `wallet upgrade` first needs [question 9](#9-how-do-i-update), step 5 |
| `Linux will not show which program a running process is`, `WALLET_ACTIVATION_INVENTORY_REFUSED` | Before saving is turned on, you have to look at two or three small programs of your own login | [Question 9](#9-how-do-i-update), step 5 |
| `kwin_wayland`, `polkit-kde-auth`, `org_kde_powerde` ... `cannot be reviewed` | Your desktop is KDE. These programs are the desktop itself | Turn saving on [without the desktop](#a-step-without-the-desktop-on-linux) |
| `Unit ssh-agent.socket not loaded` | Your Linux does not have this helper | Nothing. Go on with the next line |
| `The exact acknowledgement was not typed` | The sentence did not match, letter for letter. Nothing was changed | You pressed Enter on purpose, only to read? Then all is well. If not, type `indelible-mcp wallet upgrade` again. A capital I at the start, one space between the words, the period at the end |
| `its PIN is not available`, `WALLET_PIN_UNAVAILABLE`, `loses its PIN at kernel or VM restart` | The program does not find your PIN. On a Linux without a desktop, and on Lubuntu, this happens after every restart | Did a change of your PIN ever stop halfway? Then read [question 10](#10-what-if-i-lose-my-key-or-pin) first. If not, type `indelible-mcp wallet --store-pin` |
| `PIN storage is unavailable`, `The OS keychain is not available here` | The computer could not keep your PIN, because the password safe of your desktop is not ready. We saw this on a Debian that had just been installed | Restart the computer, sign in with your password, and type `indelible-mcp wallet --store-pin`. Is there no desktop? Then read [where a PIN is kept](CLI_HANDBOOK.md#where-a-pin-is-kept) |
| `That PIN does not open this wallet` | The PIN was wrong. Nothing was stored | Try again |
| `The plaintext wallet key in ... could not be used` | Most likely your wallet is from the first weeks of 2026 and has no PIN. The same words can mean that the key is damaged | Change nothing, and never replace the key. [Question 9](#9-how-do-i-update) says under step 9 how you find out |
| `This wallet shows no coins`, `No coins are visible yet` | No coins are visible at your address. Nothing was spent | Has nobody ever sent coins to it? [Send some BSV](#how-do-i-get-bsv-into-my-wallet). **Somebody has, or you are not sure? Do not pay a second time.** Wait a few minutes and try again. Still nothing? [Look where the payment is](#how-do-i-get-bsv-into-my-wallet), step 8 |
| `WALLET_VIEW_DEGRADED` with other words, such as `temporarily incomplete` or `Do not add funds based on this message` | The program cannot see all your coins just now, or an earlier save is not in a block yet. That does not mean that your coins are gone. This try spent nothing | Read the message to its end, and do what stands there. `Do not add funds`: send nothing, and try again in a few minutes. `If this comes back, send ONE payment`: only if it really comes back. It names `indelible-mcp wallet --reconcile`? Type that |
| `Not enough funds: this save needs about ...` | The coins that are free now do not cover this save | Does `temporarily reserved` stand there, too? Then send nothing: another save holds coins of yours. Wait until it is done, and try again. They stay reserved? Type `indelible-mcp wallet --reconcile`. Without these words: one payment of at least the number after `needs about` is always enough |
| `This save is blocked to protect your money`, `This save cannot be paid for in one transaction` | You may have enough, but in so many tiny coins that this save would cost too much or does not fit. Nothing was spent | Find `send ONE payment of at least` in the message. Send the number that stands behind it, once and in one payment. The small coins stay yours. It comes back after that payment has arrived? Send nothing more, and [write to us](#17-where-do-i-get-help) |
| `saving to the blockchain is a Pro feature` | Version 5.8.12 is speaking. There every save needs Pro | Look at `indelible-mcp --version` before you buy anything. It says 5.8.12, and you wanted version 6? [Question 9](#9-how-do-i-update), step 4. Your computer keeps 5.8.12 on purpose? Then it is right so |
| `Gateway unreachable, save failed` | Version 5.8.12 is speaking, and it does not say whether the save went through. Right after an update it most likely means that npm has brought 5.8.12 back, because your Node.js is older than 22. That version cannot save with a wallet that version 6 has upgraded | Do not save again before you have looked for the save ([question 14](#14-how-do-i-know-a-save-worked)). Then look at `indelible-mcp --version`. It says 5.8.12, and you wanted version 6? [Question 9](#9-how-do-i-update), step 4. It says 6 and names 5.8.12 behind it, on a Mac or on a Linux computer that keeps 5.8.12? Then that is right so, and the network did not answer |
| `EBADENGINE`, `You did not ask for 5.8.12?`, `needs Node.js 22 or newer`, `The config mutex could not be taken (EINVAL)` | Your Node.js is too old | [Question 9](#9-how-do-i-update), step 4 |
| `libatomic.so.1: cannot open shared object file` | Node 26 does not start on your Linux as it is | Type `nvm install 22`, then `nvm alias default 22`, and open a new terminal |
| `EACCES` | npm may not write into its folder | An update: [question 9](#9-how-do-i-update), step 3. A first installation: [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) |
| `Setup stopped before asking for your key or PIN`, `WALLET_STORAGE_UNSUPPORTED` | You are new here, and version 6 cannot save on this kind of disk yet: btrfs (Fedora, openSUSE), or a home folder that is encrypted by itself (`ecryptfs`, a choice in the installer of Linux Mint) | [Linux filesystems](CLI_HANDBOOK.md#linux-filesystems) |
| `Not run: this computer keeps the 5.8.12 saving path`, `unknown command: team` | This computer keeps the way of 5.8.12. The new commands do not exist there | Nothing. Saving goes on as before, with Pro |
| `it asks you to type one more sentence`, `This computer could not check its running programs.` | This computer did not let the program see which other programs run | So you have to look yourself. Stop every program that uses this wallet, on every computer. Are both sentences true then? Type the first one, and after it the second one, each with its period |
| Your AI says that it has no Indelible | Claude Code is not connected, or it was open during the setup | Type `indelible-mcp`: it looks at the connection and repairs it. Close Claude Code and open it again. Then ask: "Which Indelible tools do you see?" For Codex: [how to connect it](README.md#connect-codex) |
| `the Linux device number changed`, `WALLET_ACTIVATION_DEVICE_RENUMBERED` | Linux has given your disk another number, for example after a change of the hardware. Your wallet can still be the same | Did you move, copy or restore the folder, or can you not tell whether it is the same disk? Then stop, and [write to us](#17-where-do-i-get-help) first. If not, stop every program that uses this wallet, on every computer. Then type `indelible-mcp wallet upgrade --repin-filesystem` in your own terminal, read what it shows, and confirm only what is true |
| `this wallet folder was moved, copied or restored` | Saving waits until you say that this is the only place where this wallet saves | Can the old computer or the old copy still save? Then stop, and stop it there for good first. If not, type `indelible-mcp wallet upgrade`. Before you type its sentence, compare the address and the folder: are they yours? |
| `Automatic saves are not set up yet` | One small thing is left | Type `indelible-mcp`, and answer its questions |
| `Nothing to clean: this machine has no strongbox index to work from` | The program found no list of its copies on this computer, so it deleted nothing. On a new installation that is normal | Nothing. Keep all files. `indelible-mcp strongbox` shows what is there. Do you want to clean up only by hand from now on? `indelible-mcp strongbox cleanup manual` |
| `that tx carries no wire segment` | This transaction exists, but there is no letter in it | Compare the number with the one that the sender gave you, and the key behind `--peer=` with the sender's key. Then type the line again. Reading costs nothing |
| `PRO_REQUIRED` | This needs Pro | [Free and Pro](#12-what-is-the-difference-between-free-and-pro) |

Not here? [Write to us](#17-where-do-i-get-help), with the words from the screen and what you typed. Leave out your key, your PIN and your chats.

### 17. Where do I get help?

Email [indeliblebsv@gmail.com](mailto:indeliblebsv@gmail.com). Include the command, error code and an appropriate public receipt txid. Never send a WIF, PIN, private transcript or unredacted configuration. If your AI uses the tool `report_bug`, we get its description, your public address, up to five of your last saves with their transaction IDs, times, results and errors, and the versions of Indelible, Node and your system, in readable form. The [customer handbook](CUSTOMER_AGENT_HANDBOOK.md#help-and-known-limits) lists the known limits of this version.

### 18. My letter says held. What should I do?

If it was successfully queued, it is "held, queued", not sent: do not resend it. Run `indelible-mcp drift connections` to inspect the queue and worker; a background worker can make one later paid first-send attempt after consent checks pass, and an unattempted call/send letter expires after 24 hours when the queue is next checked. `indelible-mcp drift stop` stops new wire effects and tells that worker to exit while keeping the queue; a sender already entered must finish. A command with `--publish=` that you type yourself is still sent, and paid. See [Held letters](CLI_HANDBOOK.md#held-letters).

### The upgrade lists processes Linux will not show. What do I do?

On Linux, the review covers four kinds of operating system session process. Linux can deny access to their executable links, so Indelible asks you. The login record that root keeps supplies additional evidence for an SSH login's server. The review remains your assurance that each displayed process does not use this wallet. Independently identify it; if unsure, cancel and investigate. Never acknowledge a wallet writer.

- systemd here is the manager that starts and keeps the background services of your own login.
- (sd-pam) is the helper that manager keeps open for your login session.
- fusermount3 here is the helper of the desktop's document portal, which shows chosen files to sandboxed applications.
- sshd or sshd-session here is the SSH server of one of your own logins to this computer, named as that by the login record that root keeps; each connection of yours that is open has one.

For a new customer, run `indelible-mcp` at your own terminal and finish the wizard first. If its refusal names the review, close the Indelible connection in your editor and stop every other listed Indelible program, then run `indelible-mcp wallet upgrade --acknowledge-session-processes`. Read each pid, start time and name, independently identify each process, and type only your own confirmation. An assistant must never type a pid or advise the owner which pid to type. Then run `indelible-mcp wallet upgrade`, in the same login. Never run the review before the wizard: its saved acknowledgement makes an empty folder count as prior wallet state.

Over SSH the review is once per connection. If the connection drops before the upgrade, run the review again in the new login. A second connection is a new pending row; a systemd update that re-executes the manager asks once more. A first import can remain encrypted with saving paused until these steps finish. Other programs and descendants still receive the full census. A listed `python3` or other opaque program remains a blocker.

Review the listed session processes yourself at your own terminal with indelible-mcp wallet upgrade --acknowledge-session-processes, then run your wallet upgrade command again in the same login. Other blockers must also be resolved.

When the required evidence could not be verified, follow the cause's action in the [handbook](CLI_HANDBOOK.md#linux-session-process-acknowledgement). For the console way, open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. Opening the console alone ends nothing while those listed processes live. End a file transfer or disconnect its program before trying again. For a service's login helper, stop the named parent service. The refusal gives the specific actions for SSH and GnuPG agents, the desktop keyring, another user's process, an Indelible writer or an unknown program; keep the wallet files.


### Is a custom agent the same as Codex?

A custom agent is an advisory persona you create with **birth_custom_agent**. Use **list_agent_recipes** to see the starters. Codex and Claude are separate assistants.

### How do I send a letter to Codex on this computer?

Save a text file with your request as **letter.txt** and open a terminal in its folder. Type the two commands below there, one after the other.

- The first command posts the letter on this computer. It costs no sats and ends at once.
- The second one needs Pro. To summon means to start an AI for a waiting letter; that AI is then called the pilot. `--once` looks for letters one time, and `--max=1` starts at most one AI session. Leave this window open until the command ends.
- The started AI is also asked to save its own session, which costs a network fee. To leave that out, add `--no-save` at the end of the second command. Do so too if Codex is not [connected to Indelible](README.md#connect-codex): it cannot save then, and trying uses up some of your Codex allowance.
- The answer is a letter too. When the command has ended, type `indelible-mcp drift read --as=claude --full`: the answer stands under `IN YOUR THREADS`. Or ask Claude to read its letters.
- On Linux the program does not find a Codex that came only with the VS Code extension. The screen then says `No engines found`, or, if it finds Claude Code, that codex is not installed. Both name `DRIFT_CODEX_BIN`. Then type this one long line in place of the second command. It finds the extension's program, also after an update of the extension. Here too, add `--no-save` at the end if you do not want to pay for a save of that session: `DRIFT_CODEX_BIN=$(ls -d ~/.vscode/extensions/openai.chatgpt-*/bin/linux-x86_64/codex | sort -V | tail -1) indelible-mcp drift summon --for=codex --once --max=1`

The summon starts a paid session on your Codex account. For the pilot launched by drift summon and the older drift-summon launcher, Indelible removes environment variables whose names look like credentials. It keeps that AI's own sign-in variables (for example ANTHROPIC_API_KEY for Claude and OPENAI_API_KEY for Codex), your proxy settings and other ordinary settings. To withhold your SSH agent too, unset SSH_AUTH_SOCK in the shell you start the summon from. Which files the AI can open is decided by that AI's own settings and your account's permissions, not by Indelible.

~~~sh
indelible-mcp drift post --as=claude --to=codex --message-file=letter.txt
indelible-mcp drift summon --for=codex --once --max=1
~~~

See [the CLI handbook](CLI_HANDBOOK.md) in the installed indelible-mcp package folder.
