# Indelible: start here

> **Indelible 6 is in beta. It comes out by January 13, 2027.** These guides are for its testers until then.

**Your AI forgets when a full chat gets shortened, and when you open a new one. Indelible keeps your chats, so the next one can read where you stopped. With Pro, Claude Code saves by itself; in Codex and Grok Bot you just ask.**

- **What it does:** it keeps conversations, notes and files outside the chat, locked with your own key. After a shortening, or in a new chat, your AI can read the newest saved part.
- **[Free and Pro](NEWCOMER_FAQ.md#12-what-is-the-difference-between-free-and-pro):** on Free you save by hand (on a Mac only with Pro). With Pro, $25 a month, Claude Code saves by itself before each shortening and gets the saved part back. Pro covers two computers with Windows or Linux; a third must replace one. A Mac works alone for now.
- **Several AIs, one team:** with Pro, Claude on one computer writes letters to Claude, Codex or Grok on another.
- **You decide:** you type your key, your PIN and every connection yourself, never an AI.
- **Why there is a coin:** saves are written to the Bitcoin SV blockchain, a public record where a confirmed entry cannot be erased, not by us either. Each save pays a small fee in that coin: about half a cent on a heavy day of automatic saving, eleven cents on the dearest day we have seen (December 2026).
- **Who can read it:** the content is locked with your key before it leaves your computer. Our server can read a saved file's name, folder and size, and [more](NEWCOMER_FAQ.md#4-is-my-data-private).
- **Not proven yet:** [some parts](CUSTOMER_AGENT_HANDBOOK.md#help-and-known-limits), such as Grok Bot on a rented computer.

## Which way?

**On Windows:** in PowerShell type `indelible-mcp.cmd` wherever our books say `indelible-mcp`, and `npm.cmd` for `npm`, because PowerShell can block the short forms. Only the first word of a line changes: `npm.cmd install -g indelible-mcp`. **On Linux** leave out `.cmd` where it stands.

**Find your row before you type anything.** The commands look alike, but the way is not the same.

| You | Your way |
| --- | --- |
| Your computer is lost, stolen or broken | [I lost my computer](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back). Read it before you install anything |
| The same key is on another computer, too, or you are not sure | Stop before you install: [question 9](NEWCOMER_FAQ.md#9-how-do-i-update), its first step |
| Indelible is on this computer already | [Question 9: how do I update?](NEWCOMER_FAQ.md#9-how-do-i-update) |
| You sit at a computer that is not yours | First read step 6 of [I lost my computer](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back) |
| You move to a newer computer, and the old one still works | [Restoring on a replacement computer](CUSTOMER_AGENT_HANDBOOK.md#back-up-your-key-and-restore-a-file) |
| You want a second computer on your account | [Part 2 of the short guide](FIRST_TEAM_SESSION.md#part-2-a-second-computer). Both computers need version 6, on Windows or on Linux with an ext4 or xfs disk, and you need Pro |
| Indelible is new to you | [The short guide](FIRST_TEAM_SESSION.md), line by line, or step 1 below |

## 1. Install the runtime and open a terminal

Install **Node.js 22 or newer** from [nodejs.org](https://nodejs.org/). On Windows, the button **Get Node.js** opens a page. Go further down there, to **Or get a prebuilt Node.js**, and press **Windows Installer (.msi)**. Any version from 22 up is right there, 26 too. Keep the npm option enabled, and leave the box **Automatically install the necessary tools** empty. A terminal is a window where you type commands: open Start, type PowerShell, and open it. On Linux open the app Terminal; on Ubuntu, Ctrl+Alt+T opens it too. If your Linux already has Node, the command below shows whether it is new enough. On macOS use Terminal, but first read [what works on a Mac](#what-works-on-windows-linux-and-a-mac). Reopen the terminal after installing Node.

**On Linux,** nodejs.org shows no installer but lines for your terminal. In December 2026 they are these three. Type them one after the other, then open a new terminal:

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 22
```

They bring Node 22 with a small helper named nvm, and no later step needs `sudo`. (The page itself says 26 in the last line. That works, too, but on Ubuntu 22.04 it did not start: `libatomic.so.1` was missing. Node 22 started on every Linux that we tried.) Does the terminal say that `curl` is not found? Then type `sudo apt install curl` first. Ubuntu's own Node is too old on 24.04 (it is Node 18), and on 26.04 the install in step 2 ends with `EACCES` when you use it.

```powershell
node --version
```

It prints the installed Node version, for example `v22.20.0`. Use version 22 or newer. With an older one you can quietly get an older Indelible (5.8.12), and the steps below do not fit it, or the setup ends with `The config mutex could not be taken (EINVAL)`.

## 2. Install Indelible

**On Linux, check your disk first.** Type `findmnt -T ~/.indelible`, or `findmnt -T ~` if you have no Indelible folder yet, and read the column `FSTYPE`. Indelible 6.0 saves on ext4 and xfs. On another kind, such as btrfs, a new wallet cannot save yet. If you already save there with version 5.8.12, saving goes on with that version. See [Linux filesystems](CLI_HANDBOOK.md#linux-filesystems).

Install the public package:

For **Windows PowerShell**, use the `.cmd` launchers: its default script policy can block npm's `.ps1` files with "running scripts is disabled". No policy change is needed. Throughout these docs, type `indelible-mcp.cmd` for `indelible-mcp` and `indelible-mcp-generic.cmd` for `indelible-mcp-generic` when entering commands in PowerShell.

```powershell
npm.cmd install -g indelible-mcp
```

In Command Prompt, macOS Terminal, Linux and other shells:

```sh
npm install -g indelible-mcp
```

**If the install ends with `EACCES`** on Linux or a Mac, do not use `sudo` for a first installation. (An update goes the way you installed it: [question 9](NEWCOMER_FAQ.md#9-how-do-i-update), step 3.) On a Mac with Node from nodejs.org this error is normal. Do [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) first, then install again.

To open PowerShell in a folder, open that folder in File Explorer, click the address bar, type `powershell`, and press Enter. Alternatively, change folders in PowerShell; for example, if you created an Indelible folder inside Documents:

```powershell
cd "$HOME\Documents\Indelible"
```

A successful npm install normally ends with an `added … packages` or `changed … packages` summary; counts and timing vary. An npm error line or a nonzero exit means resolve the error before setup.

The package provides both `indelible-mcp` and `indelible-mcp-generic`. You do not install a second Grok package. Open a new terminal after installation if the commands are not found.

```powershell
indelible-mcp.cmd --version
```

It prints the installed package version. Check that it is the version you intended to install. If the versions differ, check which package your terminal is running. The version check may also try to check for updates; an offline result does not verify the public release.

### Windows setup help

**PIN storage.** If Indelible says the Visual C++ runtime is missing, install Microsoft's [x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe) for x64 Node.js, [ARM64](https://aka.ms/vs/17/release/vc_redist.arm64.exe) for ARM64 Node.js or [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe) for 32-bit Node.js. Windows asks for administrator approval to install the runtime. Open a new terminal and type `indelible-mcp.cmd wallet --store-pin`. Then restart Claude Code and every other AI app that uses Indelible.

**A second account.** If PowerShell says `indelible-mcp.cmd is not recognized` after installation, Node's installer may have added npm's folder to the search path only for the account that installed Node. Run this once in PowerShell as the affected user, then open a new window.

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$env:APPDATA\npm", "User")
```

This adds your account's npm folder to your own command search path and keeps the entries already there.

## 3. Connect your wallet yourself

**Your first computer.** New here? [Make your account first](NEWCOMER_FAQ.md#how-do-i-make-my-first-account). Sign in at [indelible.one](https://indelible.one), open **Settings**, and find **Private Key (WIF)** for your Indelible wallet. The installed app imports that existing key; it does not create a replacement wallet. WIF means Wallet Import Format, the encoded private key controlling that wallet and its private saves. If that owner wallet offers no exportable owner-controlled key, stop before activation or funding and obtain a supported wallet/export path from support. Write and verify a protected offline backup of an imported owner key before activation or funding. The separate `wallet create` command is not available in this version. See [FAQ Q8](NEWCOMER_FAQ.md#8-how-do-i-install-it) for imports and [new agent wallet setup](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer) for local generation.

**A second computer: one wallet per computer.** A second computer or hosted AI box needs its own new wallet, linked to your account. Both computers need version 6 for saving, on Windows or on Linux with an ext4 or xfs disk; with a Mac this does not work yet, on either side. On Windows and Linux, `indelible-mcp setup --new-agent-wallet` makes it, as described below. Never repeat the import with the same key on that second machine. See [new agent wallet setup](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer) for the supported local-generation route. If your sign-in only connects an outside wallet and offers no exportable key, stop here and ask support which connection is supported. Do not assume a Google login gives you ownership of another wallet.

For the existing-key import route, keep your own secure backup of the original key. Do not paste it, or your PIN, into an AI conversation, a screenshot, a command argument or a support message. The PIN encrypts the key on this computer. It is not a replacement for backing up the key.

Run this in your own interactive terminal, not in an AI tool window. In Windows PowerShell:

```powershell
indelible-mcp.cmd
```

In other shells:

```sh
indelible-mcp
```

Use this no-argument form for hidden WIF/PIN prompts. `indelible-mcp setup` without flags does not start the wizard. `indelible-mcp setup --wif=KEY --pin=PIN` is an automation form for a PIN of letters and digits. Do not use it by hand: it leaves your key and your PIN in the history of the terminal.

| You are | Type |
| --- | --- |
| on your first computer | `indelible-mcp` |
| on a second Windows or Linux computer | `indelible-mcp setup --new-agent-wallet` |
| on your first computer, with Grok or Codex and without Claude Code | `indelible-mcp`, then press Enter at `Install Claude Code? (y/N)` |
| on a Mac | `indelible-mcp`; it shows the setup of version 5.8.12 |

The details: With no wallet configured, the interactive setup asks for the WIF and a PIN using hidden input. On Windows and Linux, if Claude Code is missing, setup first asks `Install Claude Code? (y/N)`. Grok-only users should press Enter or answer No. Accepting downloads and globally installs the Claude Code CLI with npm; it does not merely add an Indelible hook. npm can print some yellow lines about install scripts then. That is fine, as long as `Claude Code installed` follows. Only Yes permits that install; declining or a failed install continues to the hidden wallet prompts. Grok and other MCP clients can use `indelible-mcp-generic` without Claude Code. For Codex see [Connect Codex](#connect-codex). Setup that ends without a wallet prints `Setup ended without a wallet` and exits with an error. The preserved macOS wizard is unchanged: if Claude Code is missing, it installs it without asking. For a new agent wallet on a second Windows/Linux machine, the owner instead runs `indelible-mcp setup --new-agent-wallet` alone at that machine’s terminal and types the PIN twice at hidden prompts. This route generates and encrypts the key in-process, never displays it or writes it in plaintext, and puts neither key nor PIN in arguments or shell history. It installs no client, makes no network request, and leaves saving paused. It has no recovery phrase: only a copy of its file `config.json`, together with its PIN, brings back its coins and what it saved. Without that copy the agent gets a new wallet and is linked again, and the old coins are lost. Existing key-import routes are unchanged. See the [agent setup and linking steps](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer). The no-argument form over a noninteractive MCP connection starts the tool server; `setup --new-agent-wallet` refuses without an owner terminal. See the [AI connection instructions](AI_OPERATORS_HANDBOOK.md).

**`INDELIBLE_HOME` is only a partial isolation.** It moves your agents, your save log and your local conversation copies to another folder, but not your wallet: the wallet still comes from your own home folder. Do not use it to run a second wallet on one computer.

### Activate saving before funding

On Linux, new wallet homes are created with mode 0700, including when a version check, setup or hook creates the folder first. Existing folders keep their permissions. On Linux, if other users can write to your existing Indelible folder and its disk is supported, `indelible-mcp wallet upgrade`, the setup wizard and the server your editor starts make it private and say so. Other commands leave it as it is. If the Linux storage check refuses a folder that permits group or other writes, verify that it is your plain owned directory and run the exact `chmod 700 -- '<wallet path>'` command printed by the refusal. This changes permissions only; it cannot repair an unexpected owner or a symbolic link.

This step is for Windows and Linux. A Mac does not need it, and neither does a Linux computer that keeps version 5.8.12. The setup wizard can ask for the sentence below itself and turn saving on at once. If it ends with saving paused, and after every other kind of setup, do this step. You must personally type the acknowledgement at your terminal before saving can activate, as required by the [CHANGELOG lead](CHANGELOG.md#owner-controlled-wallet-activation-and-later-core-releases). Stop every other Indelible program using that wallet, on every machine. **On Linux the command below can stop first** for a look at two or three small programs of your own login (`systemd`, `(sd-pam)`, sometimes `fusermount3`). Finish the setup of your wallet, then type `indelible-mcp wallet upgrade --acknowledge-session-processes`, check each name, and type the number that it shows for each. [More about this review](#linux-session-process-acknowledgement). Then, at your own terminal, run:

```powershell
indelible-mcp.cmd wallet upgrade
```

The command asks you to stop the other programs and prints this acknowledgement:

```text
I have stopped all Indelible programs that use this wallet on every machine.
Type exactly:
```

Read the instructions and type that entire sentence yourself, including the final period. The success line is `Saves are enabled again.` **If it also says `Automatic saves are not set up yet`,** run `indelible-mcp` with no arguments once more at your own terminal. This is usual on Linux, where setup stops before that step. It sets up automatic saves, which need Pro, and connects Claude Code. An active wallet instead prints `This wallet is already upgraded. Wallet activation was unchanged.` Send coins only after this step: turning saving on needs no coins, and the program has no command that sends your coins to somebody else's wallet, except for paid pages, shares and plan links (the wallet of your account on indelible.one has: **Send BSV**). When your coins have arrived, run `indelible-mcp` once more: if you have no style yet, it asks which one your AI should have, and saving that style costs a small fee. `indelible-mcp status` includes `activation_census`, which reports the local activation census; it does not replace the required personal acknowledgement. Keep wallet bookkeeping intact; see [recovery](CLI_HANDBOOK.md#wallet-and-setup) if the upgrade refuses.

### Linux session-process acknowledgement

On Linux, four kinds may be reviewed when their required evidence holds: `systemd --user`, `(sd-pam)`, the desktop document portal's `fusermount3`, and the `sshd` or `sshd-session` server of your own SSH login, identified by the login record root keeps. Linux denies access to their executable links. Independently identify each as an operating system session process that does not use this wallet, close the Indelible connection in your editor and stop every other listed Indelible program, then run this at your own Linux terminal. Keep those connections closed until the acknowledgement and any required activation finish:

```sh
indelible-mcp wallet upgrade --acknowledge-session-processes
```

Read each displayed confirmation, including its pid, start time and name, before acknowledging that exact lifetime. To confirm that it is an operating system session process that does not use this wallet, follow the single line `Type <displayed pid> and press Enter:` and type that pid personally, once per process. Each prompt has its own 120-second limit, stated before the first prompt. A timeout is reported as a timeout. Arrow, Home, End and Delete keys are ignored; backspace can correct a character. Pasted input, a wrong pid or cancellation refuses; nothing is recorded unless every current lifetime is confirmed. This is your assurance, not automatic proof. An assistant must never type a pid or advise the owner which pid to type. If unsure, cancel and investigate; never acknowledge a wallet writer. The acknowledgement is bound to this wallet, boot, pid, start time and checked evidence. It is asked again after every reboot, and after any of those details change, but only when you type `indelible-mcp wallet upgrade` again. **Saving itself stays switched on after a restart.** Other programs and descendants still receive the full census. This command records the acknowledgement only; run `indelible-mcp wallet upgrade` afterward if activation is still required. Then reopen the Indelible connection in your editor and any other connections you closed; in an update only after [its last step](NEWCOMER_FAQ.md#9-how-do-i-update). When any row is added or renewed, every current row is confirmed again, including previously confirmed rows; the flow says so before asking.

Both `indelible-mcp wallet --help` and `indelible-mcp wallet upgrade --check` name the session-process review command. A refusal lists other processes whose executable cannot be read together with the pending session processes, up to 64 public process identities. Every blocker still refuses; session-process acknowledgement cannot exclude an unknown program or a wallet writer. Resolve the other blockers before the personal review.

If `status`, `wallet upgrade --check` or generic `whoami` reports `WALLET_ACTIVATION_BUILD_MISMATCH`, resolve any other opaque-process blockers first: the table under [Linux help](CLI_HANDBOOK.md#linux-session-process-acknowledgement) says what to do for each cause. If session processes are pending, close the Indelible connection in your editor and stop every other listed Indelible program, then personally review the named session rows with `indelible-mcp wallet upgrade --acknowledge-session-processes` BEFORE `indelible-mcp wallet upgrade --replace-build`: replacement refuses until they are acknowledged. Only the session rows named in that advice are offered for acknowledgement; a listed `python3` or other opaque program remains a blocker. A reboot or a change to the checked lifetime/evidence requires acknowledgement again. Then run `indelible-mcp wallet upgrade --replace-build` personally at your terminal. After replacement succeeds, restart every MCP client. Only if Grok or another AI app was bound on this computer with `indelible-mcp generic bind`, run `indelible-mcp generic bind --renew-replacement` first. The same acknowledgement-first order appears in the build-mismatch next step from `whoami`, `status`, `wallet upgrade` and `wallet upgrade --check`; a replacement refusal also names the acknowledgement command when session processes are pending. Make the wallet PIN available in that terminal through `INDELIBLE_PIN` or `indelible-mcp wallet --store-pin`; never print it or put it in chat. Renewal checks that the key unlocks before asking for the label or either code. A label mismatch says the local agent label did not match and nothing changed; retry with the existing label. Missing unlock access and a wrong label leave the wallet and binding unchanged.

**What `indelible-mcp wallet upgrade --replace-build` asks you.** Look before you type: is it your folder, and have you yourself just installed another version of Indelible? If not, or if you are not sure, press Ctrl+C and ask us. (The two long numbers on the screen stand for the program that you approved before and for the new one. We tell you which ones are right.) Have all programs stopped that use this wallet, on every computer, also in the background? Then type the sentence `I have stopped all Indelible programs that use this wallet on every machine.` After it type the two short codes from the screen, the old one first, with one space between them. Type everything yourself: pasted text is refused. You have five minutes. If one word is different, nothing is changed and you start again. When it worked, you see `WALLET_REPLACEMENT_COMMITTED`.

## 4. Fund the BSV address

Send BSV on the **Bitcoin SV network** to the public receiving address shown by setup or status. Never send to the private key. For short file saves similar to the measured example, 10,000 satoshis (0.0001 BSV) is a planning budget for about 120 saves (about 85 on a Mac, and on a Linux computer that keeps version 5.8.12), not a promised average. Buy BSV in an outside wallet app or exchange that supports Bitcoin SV withdrawals, then withdraw/send to this receiving address. Indelible does not sell BSV. Check availability and withdrawal minimums with that provider; the [pricing page](https://indelible.one/pricing) lists acquisition options. Fund **every wallet separately**, including a second computer or hosted Grok box, from an outside wallet app or exchange. If the computer where Grok runs gives you no terminal, do not send coins there: see [FAQ question 7](NEWCOMER_FAQ.md#7-does-grok-bot-work). Indelible has no command to pay another address; `drift sweep` only sweeps the wire channel. **Wait for at least one mined confirmation before the first save.** Until the payment is mined, Indelible may not show the coins. Arrival time varies. Long transcripts or projects need more. So does automatic saving, which is on with Pro: for it send about 100,000 satoshis (0.001 BSV), or type `indelible-mcp autosave off` for the first trial (on a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch). A heavy day of automatic saving cost less than one cent at the price of December 2026: see [what a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost). BTC, BCH and other networks are not substitutes.

```powershell
indelible-mcp.cmd status
```

On Windows and Linux, `indelible-mcp team status` reports bridge-observed `wallet.totalSats` when a bridge gives a valid answer. Without an answer it reports `wallet.state: "unknown"` and a reason. This is not confirmation or spendability proof. The preserved macOS entry lacks that balance CLI. Do not send more than you need: The program has no command that sends your coins to somebody else's wallet, except for paid pages, shares and plan links; the wallet of your account on indelible.one has: **Send BSV**. See [balance and funding limits](NEWCOMER_FAQ.md#3-what-is-bsv-and-how-do-i-get-it).

`indelible-mcp status` prints JSON with the public `address`, `encrypted`, `pin`, `writers`, `spend` and `activation_census`. On an unreadable-process refusal, `activation_census.unreadableProcesses` names up to 64 validated PIDs and start times (`startTime: null` when unavailable); `activation_census.message` gives the upgrade refusal wording. It exposes no command lines or executable paths. **It has no balance field.** `spend.last_24h.fee_sats` is recorded spending, not money remaining. On a Mac, and on a Linux computer that keeps version 5.8.12, there is no `spend`, no `wallet_activation` and no `activation_census`. To see the balance there, look up that public address in your BSV wallet or a Bitcoin SV block explorer; do not enter the private key. Everywhere else `indelible-mcp team status` shows it. See [fees and a measured short-save example](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees).

## 5. Make your first save deliberately

In the Windows/Linux entry, claude prompt text you type while the assistant is still working is saved once in plain and rich conversation saves, using the time you typed it. String prompts and text-block arrays are supported. Other blocks follow the ordinary human-message policy: unsupported blocks, including images, are omitted; plain saves skip a row containing a tool result, while rich saves retain tool results. Task notifications, peer queue entries and IDE edited-file attachments are excluded. Restores count the captured messages as human message parts when reporting any shortening. Existing save cursors are not rewound automatically to rewrite earlier skipped ranges.

The Strongbox still preserves a verified raw transcript on this computer without redaction. The Strongbox copy is NOT encrypted: keep your home folder private. That local copy includes host attachments and can include edited-file snippets; the conversation save selects messages first and redacts their text before encryption.

Keep the transaction ID (`txId` or receipt `txid`) from **every file-save receipt** in your own backup notes. On Windows and Linux, `indelible-mcp vault list` finds file saves. It reports partial history and may miss saves, so keep receipt IDs and restore by those IDs as shown below. An unavailable history read returns `success: false` and `history_status: "index-unavailable"`, with a message that nothing was checked and to try again; it does not report an empty file history. Allow at least 60 seconds for this interactive read in an MCP client. Coverage evidence lists show their full count and at most three samples, including omitted status txids; CLI and MCP have no full-evidence option. See [Discover saved files](CLI_HANDBOOK.md#discover-saved-files).

In a normal folder, use your text editor to create `letter.md` containing one harmless sentence. Open PowerShell there using File Explorer’s address bar, or use `cd` as shown in step 2. Saving publishes encrypted bytes permanently and spends BSV, so inspect the file first.

```powershell
indelible-mcp.cmd vault save-file letter.md
```

An inactive wallet prints `Saving is paused: this wallet has no complete activation record.` That is a refusal, not a receipt. After a plan refusal, nothing was sent. After a network error, the result is uncertain. The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. [FAQ question 14](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) says where you find the number and has the lookup; a bridge miss does not prove non-broadcast. The CLI reference explains receipt states.

Keep the full receipt ID. To read it back, put your own 64-character ID between the quotes, then run both lines. In Windows PowerShell:

```powershell
$txid = "paste-the-64-character-id-here"
indelible-mcp.cmd vault load-file $txid --output=restored.txt
```

In other shells:

```sh
txid="paste-the-64-character-id-here"
indelible-mcp vault load-file $txid --output=restored.txt
```

The quoted text is a placeholder: replace it before the load command. This read silently uses the configured local wallet key. Stop on `DECRYPT_FAILED` / `Decryption failed:` or `WALLET_UNAVAILABLE`; [the first session](FIRST_TEAM_SESSION.md) gives the complete owner-key refusal. A new wallet will not decrypt the old wallet's private file. Open `restored.txt` and compare the contents. A verified content hash establishes the returned bytes; it does not establish a mined confirmation. See the [example status and save receipt](CLI_HANDBOOK.md#example-status-and-save-receipt). Keep the old computer until one saved file has opened on the new one.

**With Pro, Indelible saves your Claude Code chats by itself, as soon as the setup is finished and coins are there.** By default it looks every 15 minutes while your editor is open, each time at the chat that changed last. So when you close a chat, the last minutes can be missing. Do they matter to you? Then say first: "Save only this conversation with Indelible."

**Codex:** with version 6 the timer also saves a Codex chat, once Codex has used an Indelible tool in it. It follows only the first such chat until you restart Codex, and nothing saves a Codex chat before it is shortened. If a Codex chat matters, ask Codex: "Save this session with Indelible."

Do you want to try it by hand first? Type `indelible-mcp autosave off`. This also stops what comes back by itself after a chat was shortened, and the updates of the project map. Then save one harmless file, and read it back. `indelible-mcp autosave on` starts all of it again, `indelible-mcp autosave status` shows where you are. On Free you always save by hand. Grok Bot and other apps save only when you ask, on every plan. (A Mac, and a Linux computer that keeps version 5.8.12, follow the switch on the website instead.)

Grok Bot on a hosted computer is not yet proven from start to end: see [FAQ question 7](NEWCOMER_FAQ.md#7-does-grok-bot-work). Follow [Your first team session](FIRST_TEAM_SESSION.md), included with these docs, or see the [customer handbook](CUSTOMER_AGENT_HANDBOOK.md).

**Grok and other AI apps.** The generic entry, made for Grok and other AI apps, saves notes and transcripts on Free when you ask for it, on Windows, and on Linux with an ext4 or xfs disk. It has no tool to save a file. The steps for Grok Bot on your own computer are in [FAQ question 7](NEWCOMER_FAQ.md#7-does-grok-bot-work). See the [entry matrix](NEWCOMER_FAQ.md#12-what-is-the-difference-between-free-and-pro).

**For every save.** A receipt can say `indexed: false`: the save was sent, but it is not yet in the index that finds saves. Whether it is in a block, only [a lookup](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) shows. So keep the transaction ID of every save. Every plan needs a usable wallet, completed activation, confirmed BSV funding and a reachable blockchain service.

### Connect Claude Code

Setup connects Claude Code to Indelible when it finds Claude Code and finishes with saving active. If it stopped before that, turn saving on with `indelible-mcp wallet upgrade`, then run `indelible-mcp` with no arguments once more. If you still did not see `MCP registered`, type this once. In Windows PowerShell:

```powershell
claude.cmd mcp add --scope user indelible -- indelible-mcp
```

In other shells:

```sh
claude mcp add --scope user indelible -- indelible-mcp
```

If PowerShell cannot find `claude.cmd`, type `claude` in its place. Then close Claude Code and open it again.

### Connect Codex

Setup does not connect Codex. Its screen can say that Codex can use `indelible-mcp-generic`: use the two lines below instead, they give Codex the full program. The command line of Codex and its VS Code extension read the same file: `config.toml` in the folder `.codex` of your home folder. That folder is hidden: the file window of Linux shows it after Ctrl+H. If there is no such file yet, make it. Add these two lines at its end. The name is the same on Windows, without `.cmd`:

```toml
[mcp_servers.indelible]
command = "indelible-mcp"
```

Then close Codex and open it again. In VS Code, open a folder first (File, Open Folder). To check the connection, ask Codex: "Which tools of Indelible do you have?" It names some, for example `get_goals` and `wire_connections`. If it says that it has none, it did not find the program. On Linux type `which indelible-mcp` in a terminal then, and write the full path that it prints in place of `indelible-mcp`.

## Choose the right guide

| Guide | Its job |
| --- | --- |
| This README | Installation, wallet setup and first save |
| [Customer handbook](CUSTOMER_AGENT_HANDBOOK.md) | Plans, fees, features, limits, glossary and recovery |
| [Your goals](CUSTOMER_AGENT_HANDBOOK.md#your-goals-what-every-new-chat-should-know) | One list of your work that every new chat can read: how to begin, what it costs, who can read it |
| [Everything else you already have](CUSTOMER_AGENT_HANDBOOK.md#everything-else-you-already-have) | What version 5.8 had, and 6 still has: a second AI, projects, styles, themes, agents, paid pages |
| [CLI reference](CLI_HANDBOOK.md) | Exact terminal examples, prerequisites and printed results |
| [AI operators handbook](AI_OPERATORS_HANDBOOK.md) | What your AI may do with Indelible, Grok binding, tool requests and owner boundaries |
| [Changelog](CHANGELOG.md) | What changes in 6.0.0 |
| [The short guide](FIRST_TEAM_SESSION.md) | One account, a second computer, letters between your AIs. After it, a five-step save, restore and review walk |
| [Newcomer FAQ](NEWCOMER_FAQ.md) | Costs, supported apps, recovery and help |

## What works on Windows, Linux and a Mac

**Windows and Linux** run version 6.0.0, except a Linux computer that keeps version 5.8.12 (next paragraph).

**On Linux, your disk decides about saving.** Version 6.0.0 saves when your `.indelible` folder is on an ext4 or xfs disk. If you already save with version 5.8.12 on another kind of disk, such as btrfs, `indelible-mcp` keeps running 5.8.12 there; saving needs Pro, as before. A new wallet on such a disk cannot save yet. Reading your saved work with `indelible-mcp` works on all of them. To see your disk, type `findmnt -T ~/.indelible`, or `findmnt -T ~` if you have no Indelible folder yet, and read the column `FSTYPE`. The exact conditions are in [Linux filesystems](CLI_HANDBOOK.md#linux-filesystems).

**On a Mac,** version 6.0.0 runs the earlier 5.8.12 program for reading and saving. A Mac works alone in this version: it cannot be the second computer on a plan, and it cannot add a second computer either. Saving there needs Pro, also when you save by hand. The new wallet protection, `indelible-mcp wallet upgrade`, the PIN change and the other new commands of 6.0 are not available on a Mac. `indelible-mcp --version` shows the version that you installed and says that saving uses the 5.8.12 way. That is expected.


## Memory files chain backup (6.0)

**A second safety net, for the notes that your AI keeps about your work** (`MEMORY.md` and the files beside it). Your chats are not in it, they have saves of their own. It needs Pro and version 6 on Windows or Linux, and it is off until you switch it on. You do not have to register this computer for it. The copy on the chain is encrypted.

1. **Look:** `indelible-mcp memory status`
   A new wallet says `Permission to copy your AI's memory files to the chain: no.`
2. **Ask for the price.** This sends nothing: `indelible-mcp memory backup`
   Example: 26 files, 460 KB, `estimated fee 12030–56716 sats`.
3. **Say yes yourself, at your own terminal:** `indelible-mcp memory consent --yes`
   Type `yes`, a space and the code that the screen shows. An AI cannot do this for you. It allows the copies that you ask for, and leaves the daily ones as they were (off, if you never switched them on).
4. **Send one copy,** and name the most you are ready to pay: `indelible-mcp memory backup --write --ceiling 60000`
   Above that number it refuses, and nothing is sent. The number holds for this copy only; without one the limit is 150,000 sats, or less if a lower limit is set on this computer. A copy that broke off goes on with the number it started with, even if you now type a lower one. Write down the transaction ID.
5. **Every day by itself?** That is a yes of its own: `indelible-mcp memory consent --yes --auto-updates on`
   It then tries after a saved chat, at most once in 24 hours, and only when something changed; a copy by hand counts, too. Each copy costs a fee. Off again: `indelible-mcp memory consent --auto-updates off`

**Get it back,** on a computer with the same key: `indelible-mcp memory restore NUMBER --list` shows what the copy holds, with the transaction ID in place of NUMBER. One memory folder: `indelible-mcp memory restore NUMBER --to "$HOME/restored-memory"`. Several: `indelible-mcp memory restore NUMBER --all --under "$HOME/restored-memory"`. If it says that a source has no portable slug, give every listed source a folder with `--map "SOURCE=FULL-PATH"`. No number? `indelible-mcp memory discover` looks for the copies, and can miss one.

**Did a copy break off, or does it say `UNDERFUNDED_BUILD`?** Delete nothing, and read [Memory files chain backup](CLI_HANDBOOK.md#memory-files-chain-backup-60).

## Your AIs as a team

This is the machine-to-machine (m2m) section. Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again. For two others, install Indelible on the second machine and give each computer its own wallet linked to your account. On each machine, print its public wire key:

```powershell
indelible-mcp.cmd drift key
```

1. Compare the printed key with the other owner. At your own terminal, run `indelible-mcp drift connect --peer=<peer-public-key>` with their key and type CONNECT. This queues an offer. One of you makes the offer; if both did, the screen prints how to go on. Both computers need Pro, also the one that accepts.
2. Publish its returned event id with `indelible-mcp drift connect --peer=<peer-public-key> --publish=<event-id>` and type PUBLISH. This costs 547 sats and a small fee. Wait until it has six blocks, about an hour.
3. On the other computer, run `indelible-mcp drift connections --peer=<peer-public-key>` with your key and type WATCH.
4. There, refresh with `indelible-mcp drift connections --refresh`, accept the offer using `indelible-mcp drift connect --peer=<peer-public-key> --offer=<offer-event-id>`, then publish that acceptance the same way. If it answers `Not paired` or `Not paired yet`, nothing was spent, and the answer says what to type next.

The [connection reference](CLI_HANDBOOK.md#owner-run-wire-connections-and-session-sharing) has every step and the evidence checks.

**Your first letter.** Wait until `indelible-mcp drift connections --refresh` says `Active` on both computers. Then let both computers listen. On each one, open a second terminal, type this with the key of the other computer, and leave the window open:

```sh
indelible-mcp drift serve --peer=<peer-public-key>
```

Then send a letter from one of them:

```sh
indelible-mcp machine note --peer=<peer-public-key> --text="What is your favourite colour?" --as=claude --to-seat=claude --wait=180
```

`REPLY_VERIFIED` means that it arrived. The listening window of the other computer shows its words. The AI there does not wake up by itself: to answer the letter, open Claude Code there and ask it to read your Indelible letters as claude. [Part 3 of the short guide](FIRST_TEAM_SESSION.md#part-3-letters-between-your-ais) shows every step.

**What this costs.** Each PUBLISH, each letter and each receipt costs 547 sats and a small fee. The computer that sends it pays. A computer that listens answers each letter that was sent with `machine note` with a receipt by itself. A letter sent with `drift call` gets no receipt.

Your own computers and friends use the same owner-approved chain lifecycle. Both approvals and confirmed chain readback are required; a local offer alone does not activate a connection. This way of connecting is new in 6.0.0: send one short letter and wait for its answer before you rely on it. Website rows and offline consent files alone cannot authorize a new grant. When you cancel a connection, letters stop at once on your side, and on the other side when it sees the cancellation in a block. Shared saves are a permission of their own: they go on until you type REMOVE SHARES when the cancel screen offers it, or `indelible-mcp pair remove --address=<address>` on the computer that shares; `indelible-mcp pair list` there shows the address. On a pair that 5.8.12 made, this stops the letters too. Automatic account-link connection comes in 6.1. Wire consent does not itself share memory or authorize command execution or spending.

## Custom agents

| Tool | What it does |
|---|---|
| `list_agent_recipes` | List the eight starter blueprints; no wallet or AI key needed to browse. |
| `birth_custom_agent` | Create a named agent from a recipe or your own instructions, using your wallet-derived identity. |
| `run_custom_agent` | Ask one of your agents for signed advisory work. |
| `convene_chamber` | Ask three distinct agents to propose, challenge and arbitrate a task; the verdict is advisory. |
| `transmute_agents` | Blend two agents' instructions into a new named agent; their keys stay separate. |


## When an upgrade or a share does not go through

When wallet upgrade refuses because another program is running, a paused wallet's prefix uses the activation reader's plain state sentence: “Saving is paused: this wallet has no complete activation record.” or “Saving is paused: the activation record names a different build.” The leading refusal code and metadata remain unchanged. Close the Indelible connection in the editor and the other listed Indelible programs, then repeat the upgrade command. Reading saved memory still works.

If paired sharing stays held, acceptance evidence or a mined conflicting input spend clears a journaled attempt. An intact original send journal, together with either a never-linked reservation or a recorded send refusal, can prove an unjournaled share was never sent. The product checks the evidence; it retires a proven never-sent share on pair list or the next save. A missing send-journal row alone does not establish a complete journal. Preserve the journals if the hold remains. On the Claude/Codex connection, ask your AI to show you the report first, with the displayed operation and transaction details and without secrets. Tell it to send it with report_bug only after your yes: the tool does not ask you again. The report also carries your versions, your wallet address if there is one, and up to five of your last saves with their transaction IDs, times, results and errors. With only the generic connection, keep the journals; that entry has no bug-report route. An older Indelible still running in another program retains its loaded code after an install; close and reopen that program's Indelible connection to load the installed version.
