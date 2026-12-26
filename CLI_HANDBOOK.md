# Indelible CLI reference

In PowerShell, use `indelible-mcp.cmd` wherever these examples say `indelible-mcp`: the explicit `.cmd` shim works even when execution policy blocks npm's `.ps1` shim.

Examples for version 6.0.0, written for PowerShell variables. **In bash,** leave out `.cmd` where it stands, and set a variable without the `$` on the left of the `=` sign: `txid="..."`. See [Values you supply](#values-you-supply). Start with the [README](README.md). Not every way of saving is Free; see the [plan table](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees).

**On Linux,** read [Linux filesystems](#linux-filesystems) before you install. It says whether version 6.0.0 can save on your disk.

Run commands from the intended project directory. These are individual examples, not a script to execute top to bottom. Save, send, publish, membership, VOID and recovery commands can spend funds or permanently affect records. Use them only for an owner-authorized action. Wallet upgrade, PIN entry, generic binding and correction approval require the human's terminal.

## Local team checks

`indelible-mcp team status` reads wallet runway, the `drift serve` listener
count among visible processes on this computer, and daily allowance. The listener
count is not attributed to this home or wallet. A home with no configured wire
reports `not-configured`, even if another home has a listener. Unreadable wire
configuration stays unknown. The budget's date and `timeZone: UTC` name its UTC day.
`indelible-mcp team monitor --once` always ends with
one summary naming the wallet and listener states: `First check: ...` initially,
`No change since <date and time> UTC: ...` when unchanged, or `Checked: ...`
after transition lines. The summary follows warnings so both watched states are
visible even when only one changed. Old state files without a time say
`No change since previous check` once, then record a time.
`indelible-mcp team monitor` prints what it watches, the five-minute interval and
Ctrl+C instructions, then its first check's summary. Later checks print only
transitions. Healthy, LOW, UNKNOWN and listener COUNT FAULT checks all exit 0;
a failed check (for example busy or unreadable monitor state) exits 1.
It reports a low wallet, bridge disagreement, missing or duplicate listener,
and recovery. `low` means under 500,000 sats, or fewer than two coins of 10,000
sats. With the 100,000 sats that we recommend it always says `low`. That is no
fault: look at `totalSats`. From 500,000 sats on (about 7 cents), in at least two coins of 10,000 sats, it no longer says so. Missing evidence is UNKNOWN. It does not start any session or process.
For a no-wire home, the listener stays NOT CONFIGURED at every count and when
the census is unknown; known counts appear in the summary. Host count changes
produce no listener alert. Removing a home's wire configuration produces one
NOT CONFIGURED transition; configuring it again resumes the usual listener checks.

### Spending limit: off until you set one

**The installation sets no limit.** On a Mac, and on a Linux computer that keeps version 5.8.12, you cannot set one. To set one, for example 200,000 sats a day (about three cents), type this at your terminal:

```text
indelible-mcp team budget --daily-sats=200000
```

Do not choose it too small. One automatic save of a long conversation can cost 15,000 sats, with many pictures 100,000. A heavy day costs about 35,000, the dearest we have seen 750,000; [what a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost) says what that is in money. A send that would go over the limit is refused, and nothing is sent. That holds for automatic saves too. A new day begins at midnight UTC. `indelible-mcp team status` shows the limit under `budget`.

`indelible-mcp team budget --daily-sats=N` sets a wallet ceiling, where N is the
owner's chosen nonnegative integer in sats. A first ceiling, or a lower one, needs no approval, so an assistant may set it too; raising an existing ceiling requires the owner, outside an AI session, to review the old and new values and type the random code shown. It counts builder fees plus outgoing
payments per UTC day for all sends through this build. Zero blocks positive-cost
sends. A refusal states that nothing was sent. If one send costs more than the whole
ceiling, waiting does not help: the refusal says so and prints the command that
raises it. Retries of identical bytes share
one reservation within a day; uncertain sends retain their allowance. Missing fee
metadata refuses when a ceiling is configured. Other wallet software and old
running builds are outside this guard; do not rely on it for
unattended operation. No ceiling is enabled by installing the package.

If a part of the ceiling's own record cannot be read, for example after a power cut,
saving goes on. `indelible-mcp team status` then says how many bytes cannot be read,
and a send that stood there no longer counts for its day. If a program stopped and
left the record locked, run `indelible-mcp wallet --unlock-journal`.

### What the monitor does not do

The monitor tells only the terminal that it runs in. OS/channel notifications, watchdog,
scheduled pause/resume and auto-wake remain unavailable. It never enables Claude
Code auto mode. No background watcher is installed automatically.

## Values you supply

| Variable | Where it comes from |
| --- | --- |
| `$transcript` | The whole path of the chat's file, ending in `.jsonl`. Ask your AI in that chat: `Tell me the full path of this chat's transcript file.` Look that it is the chat you mean |
| `$project` | The absolute path of your project folder |
| `$txid` | A transaction ID from your actual save receipt; 64 hexadecimal characters |
| `$peer` | The intended peer's public signing key, supplied and independently verified by its owner |
| `$senderPublicKey` | The verified signing key of the sender whose letter you are reading |
| `$vault` | The vault ID from the authority's verified join card |
| `$me` | Your own public signing key, printed by `indelible-mcp drift key` |
| `$rule` | A correction rule ID returned by list/propose |
| `$from`, `$to` | Exact stored version IDs from `indelible-mcp memory history NAME`; do not use an address or a transaction ID instead |
| `$proposal` | The exact proposal packet returned by propose; preserve it unchanged |

These variables are placeholders, not built-in Indelible settings. In PowerShell assign a value before using a variable:

```powershell
$txid = "paste-the-64-character-id-here"
```

Replace the quoted placeholder with the receipt’s full 64-character ID. In bash the equivalent assignment is:

```bash
txid="paste-the-64-character-id-here"
```

There is no `$` on the left in bash; use `"$txid"` when reading it. Never use a private key as one. In bash, quote expansions containing spaces and use bash's variable-assignment syntax; the examples below are written for PowerShell.

To verify a peer key: ask that peer's owner for the full public signing key of the intended seat, then compare the entire key through a second trusted contact method such as an established call. A compressed signing key here is 66 hexadecimal characters starting with 02 or 03. Compare every character, not only a displayed abbreviation. Confirm which seat and machine it names, and reconfirm after a key change. The generic whoami agent label is not this public signing key. If the owner cannot supply and confirm it, stop; do not derive one from an address or paste a private key.

To display **your own** public signing key, run `indelible-mcp drift key`. You do not need the key of the other one for that, so both owners can do it at once. To see the channel with one peer as well, set `$peer` to that peer’s verified public key and run:

```powershell
indelible-mcp.cmd drift channel --peer=$peer
```

Share the complete `your pubkey` line with that peer. This command derives/displays a channel and your wallet public key locally; it sends no letter and does not pay the peer. The two local seats currently use that wallet signing identity. A receipt address or the generic label is not that key.

Create `letter.md` in your editor before examples that name it. For vault membership, get the authority's complete current member list; do not replace it with a guessed key. If you lack a join card or cannot verify a peer's key, skip those commands and ask the peer's owner. No command here invents those prerequisites.

## Wallet and setup

On Linux, new wallet homes are created with mode 0700, including when a version check, setup or hook creates the folder first. Existing folders keep their permissions. On Linux, if other users can write to your existing Indelible folder and its disk is supported, `indelible-mcp wallet upgrade`, the setup wizard and the server your editor starts make it private and say so. Other commands leave it as it is. If the Linux storage check refuses a folder that permits group or other writes, verify that it is your plain owned directory and run the exact `chmod 700 -- '<wallet path>'` command printed by the refusal. This changes permissions only; it cannot repair an unexpected owner or a symbolic link.

The wallet's home folder path must contain no symbolic links or junctions and must use its full real name. Both linked folders and noncanonical path names are refused. On Linux, see [A home reached through a link](#a-home-reached-through-a-link). On Windows the code is `WALLET_PROTOCOL_MISMATCH`; the reason and explanation distinguish them on CLI save, MCP save, terminal wallet upgrade and status. Reading your saved memory still works in both cases. CLI save prints the refusal to stderr and exits 1. Wallet upgrade keeps its code and original cause and appends the explanation before any consent prompt. Status exits 0 on Windows and 1 on Linux, and reports `activation_census` with `state: "refused"`, the reason, the original code and the explanation in `message`. Other identity failures retain `reason: "inspection-unavailable"`.

On Windows, a symbolic link or junction gives `reason: "wallet-folder-linked"` and explains that this folder layout is unsupported. For a linked home, keep using reads and ask Indelible support for a verified version that supports your folder layout, quoting the refusal code. On Linux, [Linux filesystems](#linux-filesystems) says when a linked home still saves and what the administrator can do. On Windows, version 6.0.0 has no supported way around a linked home. Setting `INDELIBLE_UTXO_CACHE` to another place does not help there. Do not move wallet files or rerun setup or upgrade as a workaround.

A path that is not the folder's real name, such as an 8.3 short name or a substituted drive, gives `reason: "wallet-folder-noncanonical"`. Next step: use the folder's full real path. If `INDELIBLE_UTXO_CACHE` is set, the refusal names it: correct that override to the full real path, or unset it to use the default cache path. Use the existing folder and wallet; no wallet import or file move is needed. On Linux, a refusal about storage can also mean an unsupported disk or wrong permissions: see [Linux filesystems](#linux-filesystems).

On Windows and Linux, the no-argument import wizard asks `Install Claude Code? (y/N)` only when Claude Code is missing. Enter or No skips it; only Yes allows a global npm install. A declined or failed install continues to hidden WIF/PIN entry. Codex takes two lines in its own settings file: see [Connect Codex](README.md#connect-codex). Grok and other MCP clients use `indelible-mcp-generic` without Claude Code; see [AI connection instructions](AI_OPERATORS_HANDBOOK.md). The version 6 wizard asks for the same PIN a second time. Cancelled input, an invalid PIN, two PINs that differ or a failed wallet import prints `Setup ended without a wallet` and exits nonzero. A persisted wallet with saving paused still needs activation.


| Exact command | What it prints and what to do |
| --- | --- |
| `indelible-mcp --help` | Usage and the installed version heading; use the README’s single version check |
| `indelible-mcp` | In your terminal with no wallet, setup prompts; over MCP pipes, protocol messages instead |
| `indelible-mcp setup --new-agent-wallet` | Windows/Linux owner terminal only: generates a new agent key locally and reads the PIN twice at hidden prompts; encrypted config, public address, saving paused; no registration, signing, network, funding or linking |
| `indelible-mcp status` | JSON including `address`, `encrypted`, `pin`, `writers`, `spend` and `activation_census`; no balance field. On Windows and Linux, `indelible-mcp team status` shows the balance after `totalSats`. On a Mac, and on a Linux computer that keeps version 5.8.12, look up the public address in a BSV wallet or block explorer |
| `indelible-mcp wallet` | Writer/reservation status; an idle wallet prints `No reservations` |
| `indelible-mcp wallet upgrade` | At the owner terminal, after stopping all other wallet users: type `I have stopped all Indelible programs that use this wallet on every machine.` at `Type exactly: `. Success: `Saves are enabled again.` See README activation. Outside a terminal: `NOT_A_TERMINAL` |
| `indelible-mcp wallet upgrade --check` | Preview of the upgrade. It changes nothing in the wallet and needs no terminal or consent; like every command it records itself as a running program while it runs. An upgraded wallet says it is already upgraded and exits 0; otherwise exit 0 when clear or 3 `WALLET_UPGRADE_CHECK_BLOCKED` when blocked. The real upgrade is still the customer’s to type personally at a terminal. |
| `indelible-mcp wallet --store-pin` | (Did a change of the PIN end with a list under `NOT changed:`? Read [Change the wallet PIN](#change-the-wallet-pin) first: this replaces the stored PIN, and a backup may still need it.) At your terminal, enter the PIN at its hidden prompt. After matching the encrypted key to the address, stores it in the OS keychain. Example success: `PIN stored in OS keychain.` On Linux the stored PIN may be gone after a restart; then store it again. See [Where a PIN is kept](#where-a-pin-is-kept) |
| `indelible-mcp wallet --change-pin` | Windows and Linux, at your own terminal: type the current PIN, then a new PIN twice, at hidden prompts. Re-locks the wallet key in `config.json` and its two backup copies under the new PIN and updates the OS keychain entry if there is one. Success: `PIN changed.` Lists by name anything it could not change. See [Change the wallet PIN](#change-the-wallet-pin) |
| `indelible-mcp wallet --reconcile` | Checks the coins that are held for earlier sends against the chain. It frees a coin only when the chain shows that it may, and says in a sentence why each other coin stays held. When saving is off it prints `Saving is paused` first |
| `indelible-mcp wallet --unlock-journal` | Frees the lock that a program left behind when it stopped in the middle of a save: the lock of the record of sent saves, or of the daily limit's record. It says which one it was. If that program is still running, it leaves the lock alone |
| `indelible-mcp generic bind` | Outside a terminal: `NOT_A_TERMINAL`; see the Grok guide for the owner prompt and binding result |
| `indelible-mcp-generic` | Waits for MCP input, with no human greeting; closing input exits |
| `indelible-mcp install-hooks` | JSON with installed/skipped details; if no client exists, `Skipped Claude Code hooks` |
| `indelible-mcp autosave status` or `indelible-mcp autosave` | Shows this computer’s switch and the interval for timed saves when on. The website’s switch does not reach version 6. On a Mac or a Linux computer that keeps the 5.8.12 saving path, use the website’s switch. |
| `indelible-mcp autosave off` | Stops automatic saves, including the one before compaction. You can still ask for saves. Automatic restore after compaction and updates to the local project map also stop. |
| `indelible-mcp autosave on` | Turns these features on. Automatic saves need Pro, and each one costs a network fee. The sum depends on how much text there is: on our test computer a quiet day cost about 4,000 sats and a heavy one about 35,000. At the price of December 2026 that is less than one cent a day. Have about 100,000 sats (0.001 BSV) in the wallet for them; [what a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost) says how long that lasts. To set the interval from 1 to 240 minutes, use `indelible-mcp autosave on --minutes=30` with your choice of minutes. If an editor still runs the older version, restart it and repeat your on or off command because that version follows the website. |

Do not put the WIF or PIN on a command line by hand. The form `indelible-mcp setup --wif=KEY --pin=PIN` exists for automation only: it leaves the key and the PIN in the history of the terminal. A moved wallet may need its PIN stored on the new machine. On a hosted box without a keychain, set `INDELIBLE_PIN` as a secret environment value in the AI host's MCP settings; never put its value in chat or a shared script. The wallet key and PIN are different secrets. To change the PIN, use `indelible-mcp wallet --change-pin`; never move, rename or edit `config.json` to do it, because that file also holds the save position of every conversation.

`indelible-mcp status` also reports `wallet_activation`: `state: "active"` for a valid upgrade record, or `state: "paused"` with a `code` and `message`. A legacy wallet with no record reports `WALLET_ACTIVATION_MISSING`; an old lock file reports `WALLET_ACTIVATION_UPGRADE_REQUIRED`; a wallet folder whose path has changed, because it was moved, copied or restored, reports `WALLET_ACTIVATION_MOVED`; an upgrade record that is damaged reports `WALLET_ACTIVATION_INVALID`. The `message` says what to do. This read-only diagnosis does not activate the wallet or create an upgrade record. On Windows, run the upgrade in your own desktop session: an ordinary account that you only reach through ssh gets no list of the running programs, and the upgrade refuses there.

When checking `indelible-mcp status`, read `activation_census`. If process inspection is refused, it includes up to 64 `unreadableProcesses` rows (`pid`, `processName`, `startTime`, and the bounded `cause` word when available; `servicePid` and `serviceName` also identify the parent for `pam-service`) and a `message` naming each pid and its start time or "unavailable". Upgrade refusals identify an unclassified non-Node child as "a program started by pid" followed by its parent pid; unclassified Node.js candidates keep their Node.js label. Every candidate still blocks activation.

### Connect Claude Code

Setup connects Claude Code to Indelible when it finds Claude Code and finishes with saving active. A later run of `indelible-mcp` does it too, if it is still missing. If you did not see `MCP registered`, type this once. In Windows PowerShell:

```powershell
claude.cmd mcp add --scope user indelible -- indelible-mcp
```

In other shells:

```sh
claude mcp add --scope user indelible -- indelible-mcp
```

If PowerShell cannot find `claude.cmd`, type `claude` in its place. Then close Claude Code and open it again.

### Windows setup help

**PIN storage.** If Indelible says the Visual C++ runtime is missing, install Microsoft's [x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe) for x64 Node.js, [ARM64](https://aka.ms/vs/17/release/vc_redist.arm64.exe) for ARM64 Node.js or [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe) for 32-bit Node.js. Windows asks for administrator approval to install the runtime. Open a new terminal and type `indelible-mcp.cmd wallet --store-pin`. Then restart Claude Code and every other AI app that uses Indelible.

**A second account.** If PowerShell says `indelible-mcp.cmd is not recognized` after installation, Node's installer may have added npm's folder to the search path only for the account that installed Node. Run this once in PowerShell as the affected user, then open a new window.

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$env:APPDATA\npm", "User")
```

This adds your account's npm folder to your own command search path and keeps the entries already there.

### If npm refuses for permissions (root-owned npm prefix)

On Linux or a Mac, `npm install -g` can end with `EACCES`. Then the folder where npm keeps its programs belongs to root, often because npm once ran with `sudo`. Do not use `sudo` for a first installation: every later update would fail in the same way without it. (Did you install it with `sudo` once? Then an update may go the same way: [question 9](NEWCOMER_FAQ.md#9-how-do-i-update), step 3.) Give npm a folder of your own instead. (With Node from Homebrew, nvm or fnm you do not need this.)

```sh
npm config set prefix ~/.npm-global
```

Add `~/.npm-global/bin` to your `PATH`. On Linux with bash, this line writes it into the file `~/.bashrc`. Run it once:

```sh
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
```

On a Mac the file is `~/.zshrc`. Run this line instead, once:

```sh
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.zshrc
```

Then open a new terminal, and run `npm install -g indelible-mcp`. Then check with `indelible-mcp --version` that the number has changed.

**Last step: take the old copy away.** `which -a indelible-mcp` shows every copy that this terminal finds. If there is still one in `/usr/local/bin` or `/usr/bin`, another program can start it by mistake, and after the update that old version cannot save any more. Root owns that copy, so for this npm line you need `sudo`: `sudo npm uninstall -g indelible-mcp --prefix /usr/local` (for `/usr/bin` with `--prefix /usr`).

### Where a PIN is kept

`indelible-mcp wallet --store-pin` puts the PIN into your computer's own keychain, in place of the one that stands there. (Did a change of the PIN stop halfway or end with `NOT changed:`, or did you not look? Read [Change the wallet PIN](#change-the-wallet-pin) first.) Its answer says how long the PIN stays. `PIN stored in the OS keyring until kernel or VM restart`: on the servers that we tried, and on Lubuntu, it was gone after every restart, on the other desktops it stayed all the same. `PIN stored in the selected keychain` (a computer without any keychain): the PIN is kept in files in your home folder, and they stay until you remove them. Keep that home folder out of shared backups. **Which way to take:** try `indelible-mcp wallet --store-pin` first. Only if it answers `Indelible could not open a usable keychain here`, give the PIN through `INDELIBLE_PIN`, with the PIN file of the [AI operators handbook](AI_OPERATORS_HANDBOOK.md#3-make-the-pin-available-locally).

### Change the wallet PIN

Use this when you want a new PIN, for example because someone may have seen the old one. If someone may have seen it and you use the same PIN on our website, write to us first.

**First, what a PIN is.** Your wallet key is stored encrypted in `config.json` in your Indelible folder, and in two backup copies beside it, `config.json.bak.1` and `config.json.bak.2`. The PIN unlocks those files.

**What changing it does.** It locks those three files under a new PIN. The old PIN no longer opens the ones that the answer lists as checked; it names every other one. The key, the address, your saves and your links stay the same. No coins move and nothing is sent anywhere.

**What it cannot do.** It cannot reach a copy of `config.json` that is somewhere else: a backup you made yourself, a synced or cloud folder, another computer. Those copies still open with the old PIN. If someone may have the old PIN and a copy of the file, a new PIN does not protect this wallet. This release has no command to switch a wallet to a new key. Do not change the PIN and assume you are safe: write to support (see the FAQ, "Where do I get help?") and move your coins with your own wallet software if you hold the key.

Choose a long PIN. We cannot reset it.

**Run it yourself.** At your own terminal, on Windows or Linux:

    indelible-mcp wallet --change-pin

In Windows PowerShell:

    indelible-mcp.cmd wallet --change-pin

Run it alone, with nothing after it. The PIN is typed at hidden prompts and is never part of the command. An AI assistant must not run this command or be told a PIN; run from inside an assistant session it answers `NOT_A_TERMINAL`.

1. The screen shows your wallet address and the file it will change. Check both.
2. `Current PIN:` Type the PIN you use today. Nothing you type is shown.
3. `New PIN (4 characters or more; longer is safer):` and `New PIN again:` Type the new PIN twice. It cannot start or end with a space. If `Earlier PIN for a backup copy (press Enter to skip):` appears, type an earlier PIN that may open a backup, or press Enter to skip it. This answer only proves a backup; it never replaces the current-PIN check.
4. Under `This will happen:` the screen lists `config.json`, each backup and the OS keychain, and what will be done to each. Read it.
5. `Type CHANGE to go ahead, or press Enter to stop:` Type `CHANGE` in capitals. Pressing Enter at a required PIN prompt or at confirmation stops with nothing changed. At the optional earlier-PIN prompt, Enter skips that proof candidate.

A forgotten PIN cannot be recovered by anyone. After a clean change, the files listed as checked no longer open with the old PIN, so those copies provide no way back to it. A backup labelled for another wallet is left alone and may still open with an older PIN. Write the new PIN down somewhere safe before you type `CHANGE`.

**Read the result.** When it worked, the screen says `PIN changed.` and lists each item it changed with `(checked)` after it. That is the whole promise: the new PIN opens the wallet, and the old PIN no longer opens the items in that list.

If anything could not be changed, it is listed by name under `NOT changed:` with the reason and what to do. A backup that could not be read is the usual case. For that reason, run the command again later; at `Current PIN:` type your new PIN, and at `New PIN` type that same PIN again. The screen then says `The PIN will NOT change. This only brings the backups and the OS keychain to it. A keychain PIN that may open a backup left unchanged is kept.` and asks for `KEEP` in place of `CHANGE`. It ends with `PIN kept.`

`Backup key identity could not be verified; the file was left unchanged.` means that a backup copy carries this wallet's address but the command could not prove that it holds this wallet's key, so it was not touched. If an earlier change was interrupted, run the command again and type the earlier PIN when it asks. The file may hold this wallet's key under an earlier PIN, another key, or damaged data. If you know an earlier PIN, run indelible-mcp wallet --change-pin again and give it at the earlier-PIN prompt. Before moving it, copy any PIN that may open it, including the one in this wallet's OS keychain entry, somewhere safe besides that entry: moving the file does not re-encrypt it, and running this command again may replace that entry.

`The existing keychain PIN was retained because it may be needed to open a backup left unchanged.` means that the OS keychain PIN opens a retained backup whose key has not been proved to be this wallet's, or the backup could not be read and tried safely. The command did not replace that entry. Programs that read that PIN will not unlock this wallet until the backup is dealt with; while that entry is kept, Indelible tries it before INDELIBLE_PIN wherever it can reach the keychain, and stops when it fails, so setting INDELIBLE_PIN does not unlock this wallet there. The entry can be updated by `indelible-mcp wallet --change-pin` in KEEP mode once those backups are moved out of this folder, after you have copied any PIN that may open them somewhere safe besides this wallet's OS keychain entry. Moving a backup does not re-encrypt it.

On a Linux computer with no OS keychain, the screen also shows `Could not be checked:` with one line about the keychain. That is expected there and nothing is left to do: the PIN did change.

**What you must still do yourself.** The screen ends with the places this command cannot change:

- `INDELIBLE_PIN`. If you gave the PIN to a program through `INDELIBLE_PIN` (in your AI app's MCP server settings, in a shell profile, or in a PIN file that a script loads), that place still has the old PIN. Put the new PIN there, then restart that program. Never put the PIN in chat or on a command line. If `INDELIBLE_PIN` is set in the terminal you ran the command in, the screen tells you whether it holds the old PIN.
- Copies of `config.json` outside the Indelible folder. They still open with the old PIN. Replace them with a fresh copy or remove them.
- Agent-key recovery files, if you ever typed `indelible-mcp keys migrate`. If you do not know that command, you have none from it. They still open with the PIN they were made with.

Programs that were already running may keep working until they restart, because they unlocked the key earlier. `A program that was running during the change and saves an older copy of its settings can put the old PIN back.` `A sync or restore tool that puts back an older copy of config.json or of a backup can make the old PIN open it again.` Restart each one now, so that a program with the wrong PIN shows it today. To see which programs use this wallet on this computer:

    indelible-mcp wallet

**Check a PIN.** To test that a PIN opens the wallet without waiting for a save, run this at your terminal and type the PIN, unless indelible-mcp wallet --change-pin kept the keychain PIN for a backup and you have not yet copied that PIN somewhere safe besides the keychain: storing a PIN replaces it, and it may be the only record of the PIN that opens that backup.


    indelible-mcp wallet --store-pin

A right PIN answers `PIN stored in OS keychain.`, or another line that begins with `PIN stored in`, and it also stores the PIN there. Where Indelible finds no place to store a PIN it says `Indelible could not open a usable keychain here. No PIN was requested.` and nothing is tested. If the keychain opens and then refuses the PIN, the PIN was right, and the answer is `The OS keychain is not available here. Nothing stored.` and what to do instead. A wrong PIN answers `That PIN does not open this wallet (a wrong PIN, or damaged key data). Nothing stored.`

**If the command was interrupted** (the window closed, the computer lost power), your new PIN may already be in effect even though nothing said so. Do not type `--store-pin` now: it could replace the only PIN that opens a backup. (Do you no longer know the old PIN? Stop, and write to us, without any PIN.) Run `indelible-mcp wallet --change-pin` again and try the NEW PIN at `Current PIN:` first. If it is accepted, type the same PIN at `New PIN` and then `KEEP`; that checks the backups and the keychain. If it asks for an earlier PIN, type the PIN from before the interrupted change. Backups whose key cannot be proved remain unchanged and are named as unfinished. If it is refused, the old PIN is still in effect: run it again with the old PIN. A program that answers `WALLET_PIN_INCORRECT` after an interrupted change needs exactly this.

**When it refuses.** Every refusal below leaves the wallet as it was.

| It says | What it means and what to do |
| --- | --- |
| `WALLET_CHANGE_PIN_USAGE` | Something was typed after `--change-pin`. Run it alone. If a PIN was typed on the command line, clear it from your shell history and do not use it as the new PIN |
| `WALLET_CHANGE_PIN_PLATFORM` | This release changes the PIN on Windows and Linux only. On a Mac the wallet is unchanged; write to support if your PIN was seen |
| `NOT_A_TERMINAL` (exit 2) | It was not run by a person at a terminal. Run it yourself |
| `WALLET_CHANGE_PIN_NO_ADDRESS` | The settings file names no wallet address. Change nothing, and write to support |
| `WALLET_CHANGE_PIN_GENERIC_BOUND` | A generic connector (for example a hosted bot) is bound to this wallet. Changing the PIN is not available yet for a bound wallet. Do not delete, move or edit the binding to get around this: write to support |
| `WALLET_CHANGE_PIN_PLAINTEXT_KEY` | This wallet's key is stored without a PIN, in an older form, so there is no PIN to change. Keep the folder protected |
| `WALLET_CHANGE_PIN_WRONG_CURRENT` | The PIN typed at `Current PIN:` does not open the key. Type it exactly as you set it. If an earlier change was interrupted, try the new PIN from then |
| `WALLET_PIN_REQUIRED`, `WALLET_PIN_EDGE_SPACE`, `WALLET_PIN_MISMATCH` | The new PIN was under 4 characters, started or ended with a space, or the two entries differed. Run it again |
| `WALLET_CHANGE_PIN_CANCELLED`, `WALLET_CHANGE_PIN_NOT_CONFIRMED` | You pressed Enter at a prompt, or did not type `CHANGE` exactly. Run it again when ready |
| `WALLET_CHANGE_PIN_CONFIG_CHANGED` | `config.json` changed while you were typing. Run it again |
| `WALLET_CHANGE_PIN_BACKUP_IN_THE_WAY` | A routine backup could replace a protected `config.json.bak.1` or `config.json.bak.2`. The message names the file and its reason. For a key with NO PIN, another wallet's key, or a key with no address: `Moving that file does not re-encrypt it, and running this command again may replace a keychain PIN that opens it. First copy any PIN that may open it, including the one in this wallet's OS keychain entry, somewhere safe besides that entry; then move the file somewhere safe and run indelible-mcp wallet --change-pin again.` For a file that is busy or could not be read: `Close the program using that file, then run indelible-mcp wallet --change-pin again. If you move it instead, first copy any PIN that may open it, including the one in this wallet's OS keychain entry, somewhere safe besides that entry: moving the file does not re-encrypt it, and running this command again may replace that entry.` For a key that could not be verified as this wallet's: `The file may hold this wallet's key under an earlier PIN, another key, or damaged data. If you know an earlier PIN, run indelible-mcp wallet --change-pin again and give it at the earlier-PIN prompt. Before moving it, copy any PIN that may open it, including the one in this wallet's OS keychain entry, somewhere safe besides that entry: moving the file does not re-encrypt it, and running this command again may replace that entry.` |
| `CONFIG_BUSY` | Another program has `config.json` open. Close it (an editor, a backup tool, an antivirus scan) and run it again |
| `WALLET_CHANGE_PIN_NOT_WRITTEN`, `WALLET_CHANGE_PIN_OVERWRITTEN` | The PIN was not changed; the old PIN still opens the key. Stop other Indelible programs and run it again |

Two results are not refusals. Exit 4: `PIN changed.` with a `NOT changed:` list; do what each line says. Exit 5 (`WALLET_CHANGE_PIN_UNCERTAIN`): the new key was written but the command could not confirm it and stopped; run it again and try the NEW PIN first, and do not copy a backup over `config.json`.

A generic connector that uses this wallet from a different folder than the one your terminal uses is not detected. If you run one, do not change the PIN in this release.

On macOS, setup keeps the 5.8.12 setup text. The PIN-change command is unavailable in this release and refuses before opening the wallet.

### New agent wallet on this computer

For a second Windows/Linux computer or hosted AI box, create its own wallet on that machine. The owner runs this command alone in an interactive terminal (use `indelible-mcp.cmd` in PowerShell):

```text
indelible-mcp setup --new-agent-wallet
```

The key is generated in-process after the owner types and confirms a PIN at hidden prompts. Neither secret is displayed, put in a command argument or shell history, or written in plaintext to a file. Only the encrypted key is saved. The command refuses an existing wallet or unreadable config and accepts no additional arguments. Existing import routes are unchanged; `wallet create` still requires a trusted private backup view and remains unavailable.

This is an agent identity without a recovery phrase. If the wallet is lost, only a copy of its file `config.json`, together with its PIN, brings back its coins and what it saved. Without that copy, create a new agent wallet and have the owner re-link it. Keep only the funds the agent needs. Account linking does not recover old private saves. Use the existing-key import route for a recoverable owner wallet with its protected key backup.

The result prints the public address and reports `savingPaused: true`, `ownerRegistered: false`, and `linked: false`. It installs no client, makes no network request and does not sign or send anything. It stores the PIN only through a native keychain or Secret Service stdin backend; if unavailable, the encrypted wallet stays saved and the owner runs `indelible-mcp wallet --store-pin` and types the PIN at its hidden terminal prompt. Native Linux keyring storage may last only until a kernel/VM restart.

Next run `indelible-mcp wallet upgrade --check`; resolve other blockers, close the Indelible connection in the editor and stop every other listed Indelible program, then the owner runs `indelible-mcp wallet upgrade --acknowledge-session-processes` if required, followed by `indelible-mcp wallet upgrade`. Reopen the connections after both steps finish. Follow [Link an agent wallet to the owner's account](#link-an-agent-wallet-to-the-owners-account). Registration is for service API access and owner-settings setup. The signed agent link does not require it. If `wallet register` returns `OWNER_SERVER_UPGRADE_REQUIRED`, continue the agent link and retry registration after the service update; this refusal does not pause local saving. Registration and linking are separate network actions; linking requires owner approval and blockchain fees. Fund the public address from outside Indelible and wait for one mined confirmation before a paid action. For Grok or another generic client, follow the [AI operators handbook](AI_OPERATORS_HANDBOOK.md) for owner binding and restart.

### Linux session-process acknowledgement

On Linux, the review covers four kinds of operating system session process. Linux can deny access to their executable links, so Indelible asks you. The login record that root keeps supplies additional evidence for an SSH login's server. The review remains your assurance that each displayed process does not use this wallet. Independently identify it; if unsure, cancel and investigate. Never acknowledge a wallet writer.

- systemd here is the manager that starts and keeps the background services of your own login.
- (sd-pam) is the helper that manager keeps open for your login session.
- fusermount3 here is the helper of the desktop's document portal, which shows chosen files to sandboxed applications.
- sshd or sshd-session here is the SSH server of one of your own logins to this computer, named as that by the login record that root keeps; each connection of yours that is open has one.

Close the Indelible connection in your editor and stop every other listed Indelible program, then run this at your own Linux terminal. Keep those Indelible connections closed until the review and any required activation finish:

```sh
indelible-mcp wallet upgrade --acknowledge-session-processes
```

Read each displayed confirmation, including its pid, start time and name, before acknowledging that exact lifetime. To confirm that it is an operating system session process that does not use this wallet, follow the single line `Type <displayed pid> and press Enter:` and type that pid personally, once per process. Each prompt has its own 120-second limit, stated before the first prompt. A timeout is reported as a timeout. Arrow, Home, End and Delete keys are ignored; backspace can correct a character. Pasted input, a wrong pid or cancellation refuses; nothing is recorded unless every current lifetime is confirmed. This is your assurance, not automatic proof. An assistant must never type a pid or advise the owner which pid to type. If unsure, cancel and investigate; never acknowledge a wallet writer. The acknowledgement is bound to this wallet, boot, pid, start time and checked evidence. It is asked again after every reboot, and after any of those details change, but only when you type `indelible-mcp wallet upgrade` again. **Saving itself stays switched on after a restart.** Other programs and descendants still receive the full census. This command records the acknowledgement only; run `indelible-mcp wallet upgrade` afterward, in the same login, if activation is still required. Over SSH the review is once per connection: another connection of this account is another pending row. If the connection drops before the upgrade, run the review again in the new login. After a systemd update re-executes the manager, its rows need review once more. Then reopen the Indelible connection in your editor and any other connections you closed; in an update only after [its last step](NEWCOMER_FAQ.md#9-how-do-i-update). When any row is added or renewed, every current row is confirmed again, including previously confirmed rows; the flow says so before asking.

Both `indelible-mcp wallet --help` and `indelible-mcp wallet upgrade --check` name the session-process review command. A refusal lists other processes whose executable cannot be read together with the pending session processes, up to 64 public process identities. Every blocker still refuses; session-process acknowledgement cannot exclude an unknown program or a wallet writer. Resolve the other blockers before the personal review.

If `status`, `wallet upgrade --check` or generic `whoami` reports `WALLET_ACTIVATION_BUILD_MISMATCH`, resolve any other opaque-process blockers first. If session processes are pending, close the Indelible connection in your editor and stop every other listed Indelible program, then personally review the named session rows with `indelible-mcp wallet upgrade --acknowledge-session-processes` BEFORE `indelible-mcp wallet upgrade --replace-build`: replacement refuses until they are acknowledged. Only the session rows named in that advice are offered for acknowledgement; a listed `python3` or other opaque program remains a blocker. A reboot or a change to the checked lifetime/evidence requires acknowledgement again. Then run `indelible-mcp wallet upgrade --replace-build` personally at your terminal. After replacement succeeds, restart every MCP client. Only if Grok or another AI app was bound on this computer with `indelible-mcp generic bind`, run `indelible-mcp generic bind --renew-replacement` first. The same acknowledgement-first order appears in the build-mismatch next step from `whoami`, `status`, `wallet upgrade` and `wallet upgrade --check`; a replacement refusal also names the acknowledgement command when session processes are pending. Make the wallet PIN available in that terminal through `INDELIBLE_PIN` or `indelible-mcp wallet --store-pin`; never print it or put it in chat. Renewal checks that the key unlocks before asking for the label or either code. A label mismatch says the local agent label did not match and nothing changed; retry with the existing label. Missing unlock access and a wrong label leave the wallet and binding unchanged.


For a first import, run `indelible-mcp` with no arguments at your terminal and finish the wizard first, then the review if its lines name it, then `indelible-mcp wallet upgrade`, all in the same login. Never review before the wizard: the acknowledgement file makes an otherwise empty wallet folder count as prior wallet state. Preserve an encrypted import when saving is paused.

The refusal explains the cause and the action below. `N`, `P` and `NAME` stand for the pid and name displayed by the command. Merely opening a console ends nothing while the listed connections or transfers remain alive.

| Cause | What the refusal tells you |
|---|---|
| `ssh-namespace` | pid N (NAME) is named like the SSH server of a login, but the required evidence could not be verified: this command runs as root, or inside a user namespace such as a container, or the namespace map could not be read. It cannot be reviewed here: open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. |
| `ssh-shape` | pid N (NAME) is named like the SSH server of a login, but the required evidence could not be verified: its uids, capability lines or command text do not meet the rule for a login's own server. It cannot be reviewed: close that connection, or open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. |
| `ssh-parent` | pid N (NAME) is named like the SSH server of a login, but the required evidence could not be verified: its parent could not be verified as a live root SSH server that started no later than it. It cannot be reviewed: stop it, or open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. |
| `ssh-session` | pid N (NAME) is named like the SSH server of a login, but the required evidence could not be verified: its cgroup or its systemd-logind login record could not be verified. It cannot be reviewed here: open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. |
| `ssh-record` | pid N (NAME) is named like the SSH server of a login, but the required evidence could not be verified: the system's login record for it could not be read safely or does not match it. It cannot be reviewed here: open the console (the computer's own screen and keyboard, or for a rented server the provider's web or serial console) as this account, close the listed SSH connections and transfers (or log them out), then run indelible-mcp wallet upgrade --check again; if you cannot, keep the wallet files and write to support. |
| `sftp` | pid N (NAME) serves a file transfer of one of your SSH connections (SFTP, sshfs, scp, an editor's remote files). End the transfer or disconnect that program, then run the command again. |
| `manager-shape, pam-shape, pam-parent, pam-cgroup` | pid N (NAME) is named like a part of your account's systemd login manager, but the required evidence could not be verified. If this system's software was updated while you were logged in, log out of every session of this account (and turn lingering off), log in again, or restart the computer, and run the command again. If it is still listed, keep the wallet files and write to support. |
| `pam-service` | pid N ((sd-pam)) is named like a login helper, but its parent pid P (NAME) is not your login manager; it may be a system service that runs as you. Stop the service pid P (NAME), then run the command again. |
| `ssh-agent` | pid N (NAME) is named like an SSH key agent. End it with ssh-agent -k in the window that started it, or close that window; if it is still listed, end pid N yourself. Then run the command again. If Indelible verifies that your login manager started it, stop the service with `systemctl --user stop ssh-agent.socket ssh-agent.service`. (With GNOME on Ubuntu 26.04 and on Debian 13, and on Linux Mint 27, this was needed every time. On Lubuntu the desktop starts it by itself: there `ssh-agent -k` in your terminal ends it. If the check names a second one, `gcr-ssh-agent`, type the line again with `gcr-ssh-agent.socket gcr-ssh-agent.service` in place of the two names.) Run the upgrade command again. Afterwards, restart the socket with `systemctl --user start ssh-agent.socket`. Keys you added with ssh-add must be added again. |
| `gpg-agent` | pid N (NAME) is named like the GnuPG key agent. End it with gpgconf --kill gpg-agent and run the command again at once: it starts again the next time gpg is used. |
| `keyring` | pid N (NAME) is named like the desktop keyring. Log out of the desktop and run the upgrade over SSH or at a text console. If it is still listed there, end pid N yourself (it starts again when needed) and run the command again. |
| `other-user` | pid N (NAME) also runs as another user (sudo, su or a similar program). Close it, then run the command again. |
| `runtime-name, indelible-name` | pid N (NAME) carries the name of a JavaScript runtime or of Indelible, and Linux hides which program it is. Stop that program, then run the command again. |
| `registered, candidate-family` | pid N (NAME) is named by Indelible's writer records or was started by an Indelible program. Stop that program, then run the command again. |
| `activator` | This command itself (pid N) runs from a program Linux hides. Run indelible-mcp with an ordinary Node.js, not one that has a file capability or a wrapper. |
| `command-unreadable, other, or no cause` | pid N (NAME) cannot be reviewed. Close the application or service it belongs to, or run the upgrade where it is not running: for a desktop program, log out of the desktop and use SSH or a text console. If that is not practical, send support the listed pid, name and start time; keep the wallet files. (On KDE with Wayland these are `kwin_wayland`, `polkit-kde-auth` and `org_kde_powerde`: [how it goes without the desktop](NEWCOMER_FAQ.md#a-step-without-the-desktop-on-linux).) |

## Linux filesystems

Read this before you install on Linux, or when a message sends you to `CLI_HANDBOOK.md#linux-filesystems`.

Type `findmnt -T ~/.indelible` (or `findmnt -T ~` if you have no Indelible folder yet). The FSTYPE column names your disk's kind.Is the **whole disk** of your computer encrypted, as the installer of Ubuntu offers it? There the home folder was still ext4 (we tried Ubuntu 26.04), and Indelible saves. Is only your **home folder** encrypted (`ecryptfs`)? Then somebody new cannot save there yet, and a small disk mounted at `~/.indelible` does not help either: Linux would mount it before your folder is unlocked. A second login without that encryption works.

| Your disk | You already save there with version 5.8.12 | You have no wallet there yet |
| --- | --- | --- |
| **ext4 or xfs** | Indelible 6.0 saves, once you have run `indelible-mcp wallet upgrade` | Indelible 6.0 saves |
| **Every other kind:** btrfs, a home folder that is encrypted by itself (`ecryptfs`; Linux Mint's installer calls it "Encrypt my home folder"), tmpfs, the overlay disk of a container, NFS, ZFS and the rest | `indelible-mcp` keeps running the 5.8.12 program there, for reading and saving | Indelible 6.0 does not save there yet. Your `.indelible` folder must be on an ext4 or xfs disk |
| **Any kind, with a home folder that is reached through a link** | The 5.8.12 program goes on, if only the administrator can change the link | Indelible 6.0 does not save through a link yet |

**When the 5.8.12 program goes on,** `indelible-mcp --version` says so, for example `6.0.0 (Linux on btrfs: saving uses the preserved 5.8.12 path)`. Saving there needs Pro, also by hand, as before. The new wallet protection and the new commands of 6.0 are not available there: `indelible-mcp wallet upgrade` answers `Not run: this computer keeps the 5.8.12 saving path`, and `indelible-mcp-generic` does not start. All this holds for a usable 5.8.12 wallet that 6.0 has never upgraded, in the `.indelible` folder of your home folder, with neither `INDELIBLE_HOME` nor `INDELIBLE_UTXO_CACHE` set. Its settings file may be as large as 64 MiB.

**These always get Indelible 6.0, also with an old wallet:** a disk that is mounted read-only, an ext4 or xfs disk that is also mounted writable at a second place, a Windows drive inside WSL, and a disk that Indelible cannot identify. Reading works on all of them. Where 6.0 cannot save, `indelible-mcp status` gives the reason in the field `saving`.

**Your home folder is the one that `HOME` names,** as with version 5.8.12. This holds too in a container that runs as a user number without an account. If your account has another home folder on record, and both hold an Indelible wallet folder, the 5.8.12 program stays off. The refusal then names the second folder. Rename the one that you do not use, and keep it.

A wallet on tmpfs can disappear on restart, and one on a container's own disk is deleted with the container. Keep a secure backup.

**If you move your folder to an ext4 or xfs disk:** close your editor and stop every Indelible program first. First copy the whole folder, hidden files included, to a safe place. Then ask your administrator to mount a local ext4 or XFS disk or disk image exactly at `~/.indelible`, owned by you. The old folder is hidden now, not deleted. Copy everything from the safe place into the new one. A link or second writable mount will not work. Then run `indelible-mcp wallet upgrade` at your terminal: saving is paused until it finishes. After that, use only the new folder. **Never save from two copies of one wallet.** Two copies can try to spend the same coin.

**If you move an upgraded folder back to one of the other kinds:** saving is refused. Keep every file in the folder, above all `wallet-generation` and the names that begin with `utxo-cache.json.g401.lock`. They show that 6.0 has used this wallet. Move the folder back to ext4 or xfs to save again.

### A home reached through a link

Run `namei -l "$HOME/.indelible"`. It lists every folder on the way to your Indelible folder. A link shows with a mode that begins with `l` and an arrow to where it leads. On some servers `/home` is a link to another disk. On Fedora's atomic desktops, such as Silverblue, `/home` is a link to `/var/home`.

Indelible 6.0 cannot save through such a link yet. The refusal names it, for example: `Your home folder '/home/anna' is reached through a link, '/home', and Indelible 6.0 cannot save there yet.` **Do not change the link:** other files and programs can depend on it. Reading works. To save with 6.0, ask the administrator to set your account's home folder to its real path. The refusal names that path when 6.0 can save there.

If you already save there with version 5.8.12, saving goes on with that version, when the link belongs to root and only root can change it.

When `.indelible` itself is a link, the refusal says that it `is a link`. Stop Indelible, put a private folder of your own in its place, and keep all wallet files.

### The message you saw

| The message | Where you see it | What it means |
| --- | --- | --- |
| `Saving is paused. Reading tools remain available. Restart the editor after fixing the problem.` and more | The field `saving` of `indelible-mcp status`, the card at the start of a session, and the log of the server your editor starts | Your AI can read. Nothing is saved and nothing is spent. The rest of the message names the folder and the cause |
| `Not saved: the wallet folder ...` or `Not saved: saving is paused.` and more | A save, by your AI or in the terminal | The folder failed the check before the save began. Nothing was sent and nothing was spent |
| `Not saved: <cause>. Nothing was sent and nothing was spent` | The same, when the check failed just after the save began | The same. `try again` follows only when Indelible could not check the disk |
| `Not saved: could not start the save log.` and the cause | A conversation save, with the code `SAVE_LOG_WRITE_FAILED` | A save first writes a line in `save-log.jsonl` in your Indelible folder, and could not. Nothing was sent |
| `Not saved: <cause>. Nothing was written.` | A change of the settings | `config.json` was not changed |
| `Not upgraded:` and the cause | `indelible-mcp wallet upgrade`, also with `--check` | Nothing was changed |
| `Setup stopped before asking for your key or PIN` and the cause | The setup wizard (`indelible-mcp` typed alone) | You were asked for nothing, and no wallet key was saved |
| `Not set up:` and the cause | `indelible-mcp setup --wif=KEY --pin=PIN` | No wallet key was saved |
| `Setup stopped before asking for a PIN:` and the cause | `indelible-mcp setup --new-agent-wallet` | No wallet was made. The field `next_action` says what to do |
| `Saving is paused because <cause>. Reading your saved memory still works.` | `indelible-mcp wallet`, also with `--store-pin` | The cause is in the table below |
| `Not changed: the record wallet-generation could not be written safely.` and more | Setup, `indelible-mcp wallet upgrade`, and a save in the terminal | Keep the file `wallet-generation`. Compare the folder with the tables here, then run the same command again on an ext4 or xfs disk |
| `Saved to the chain (<txid>), but this computer could not record` and more | A save, after it was paid | See [A save that was paid for](#a-save-that-was-paid-for) |

In these messages `<cause>` takes one of three forms. The path in it is the one that failed: correct that path, not another one.

- `the folder <path> is on <filesystem>, which Indelible 6.0 does not support yet`: see the first table of this section.
- `Indelible found a problem at <path>: <problem>`: trying again changes nothing. Correct what the next table says, then run the same command again.
- `Indelible could not check the disk that holds <path> (<reason>)`: trying again can help.

### Problems and reasons

For saving, `.indelible` must be a plain folder of your own on a local ext4 or xfs disk. The disk must be mounted read-write, at one place only. No link may lead to the folder, and other users must not be able to write to it.

| Problem or reason | What to do |
| --- | --- |
| `the wallet folder lets other users write to it` | `indelible-mcp wallet upgrade`, the setup wizard and the server your editor starts make your own folder private themselves and say so. Otherwise run the exact `chmod` command that the message prints |
| `the folder that will hold your Indelible folder lets other users write to it` | Run the exact `chmod go-w` command that the message prints. It leaves read access as it was. Do not use `chmod 700` on your home folder for this |
| `belongs to another user` | If you copied the folder with `sudo`, the message prints one command that makes it yours again. Otherwise ask the administrator |
| `is not a plain folder` | Something else stands in the folder's place. Keep it, and write to support |
| `a parent of the wallet folder is not a plain folder, has an unexpected owner or permits unsafe writes` | `namei -l ~/.indelible` lists every folder on the way with its owner and its permissions. If the named folder is your own, run `chmod go-w -- '<path>'`. Otherwise ask the administrator |
| `a link on the wallet folder's path is not supported` | See [A home reached through a link](#a-home-reached-through-a-link) |
| `because this account has a second wallet folder, <path>` | `HOME` names another folder than your account's record does, and both hold a wallet folder. Rename the one that you do not use, and keep it. Then start Indelible again |
| `the filesystem holding the wallet folder is mounted read-only` | Ask the administrator to mount the disk read-write |
| `the disk holding the wallet folder is also mounted writable at <mount>` | Ask the administrator to remove that second mount or to make it read-only. A bind mount counts too |
| `the wallet folder is on a drvfs or 9p filesystem in WSL` | Use a home folder on WSL's own ext4 disk. If a wallet is already there, do not move it: write to support |
| `the mount holding the wallet folder has no filesystem path root`, or `another writable mount of the wallet device has an opaque root` | Indelible cannot see how the disk is mounted. Ask the administrator for a plainly mounted ext4 or xfs disk |
| `the wallet folder path is not a valid normalized absolute Linux path` | Start Indelible with your full home folder as `HOME`. If `INDELIBLE_UTXO_CACHE` is set, keep every wallet file and write to support |
| `Linux mount information for the wallet folder could not be read`, or `is incomplete or invalid`; `the mount holding the wallet folder could not be identified` | Try again. If it repeats, ask the administrator to check that Indelible can read `/proc`. A sandbox or a container can hide it |
| `the mount holding the wallet folder is ambiguous`; `the wallet folder filesystem does not match its Linux mount information`; `the wallet folder ownership, permissions or filesystem could not be inspected` | Something changed during the check, or Indelible saw only a part. Try again |

A container whose home is on overlay or tmpfs counts as overlay or tmpfs, also when the computer around it uses ext4. If the same refusal keeps coming back, write to support and quote the whole message.

### A save that was paid for

`Saved to the chain (<txid>), but this computer could not record` means that the save is on its way to the chain and paid for, and that only the note on this computer is missing. Keep the transaction ID and the receipt, and correct the cause.

- **A file or a project:** saving the same thing again finds this save and costs nothing. On a Mac, and on a Linux computer that keeps version 5.8.12, it is paid again after an hour.
- **A style, the vault index, a diary entry or the goals:** saving the same thing again pays again. Do not repeat it only to have it recorded.
- **A conversation:** the next save includes these messages again and pays for them again.

If a save ends with another error and shows no transaction ID, treat it as possibly paid. The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. [FAQ question 14](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) says where you find the number and has the lookup.
## Save, read and local protection

In the Windows/Linux entry, claude prompt text you type while the assistant is still working is saved once in plain and rich conversation saves, using the time you typed it. String prompts and text-block arrays are supported. Other blocks follow the ordinary human-message policy: unsupported blocks, including images, are omitted; plain saves skip a row containing a tool result, while rich saves retain tool results. Task notifications, peer queue entries and IDE edited-file attachments are excluded. Restores count the captured messages as human message parts when reporting any shortening. Existing save cursors are not rewound automatically to rewrite earlier skipped ranges.

A Claude save cursor still counts transcript lines, including queue bookkeeping. A human queue delivery adds one message to the new-message count; its enqueue/remove rows add none. Each late queued capture moves left across adjacent messages with strictly later timestamps, including after merging a later delta. Equal, older or undated neighbours stop the move. Every other message keeps its relative order, even when its timestamps go backwards.

The Strongbox still preserves a verified raw transcript on this computer without redaction. The Strongbox copy is NOT encrypted: keep your home folder private. That local copy includes host attachments and can include edited-file snippets; the conversation save selects messages first and redacts their text before encryption.

| Exact command | What it prints and what to do |
| --- | --- |
| `indelible-mcp save` | Takes the newest Claude chat on this computer, whatever folder you stand in, also with `--summary "my title"`. To name one: `--session`, next row. It saves one part: if the answer shows `more_to_save`, read it, usually you type the command again. If there is no chat: `No session transcript found on this box. Nothing was saved` |
| `indelible-mcp save --session $transcript` | Saves that transcript; `--session=$transcript` also works. Unknown flags refuse before selecting a transcript and name the flag; nothing is saved. On a Mac, and on a Linux computer that keeps version 5.8.12, check the spelling yourself: there an unknown flag can be ignored, and the newest chat is saved instead. A missing path prints `There is no transcript at` and `Nothing was saved`. A long conversation is saved in parts, up to 20 per run, with a receipt for each. On a Mac or Linux computer that keeps 5.8.12, a run saves one part. If `more_to_save` appears, read it first. Save again to continue unless the answer says this computer could not record where it stopped. On other computers, repeat the command while the last receipt says more is left. Each part is its own transaction and pays its own fee. The command does not add up the cost before it starts: each receipt comes after its own part. After each part this computer writes down how far it got. If you close the window and run the command again later, it goes on from there, and the parts that are done are not paid again. A part is saved, and paid, again if it never reached the chain, if its result stayed unclear, or if the screen said that this computer could not record it: see [A save that was paid for](#a-save-that-was-paid-for). To stay under a sum, first set a [spending limit](#spending-limit-off-until-you-set-one). On a Mac, and on a Linux computer that keeps version 5.8.12, you cannot set one |
| `indelible-mcp load` | Restored context or a reason such as `CHAIN_UNREACHABLE`; inspect omissions |
| `indelible-mcp vault save-file letter.md` | Save result or `Saving is paused` for an inactive wallet; it does not imply success just because the file exists |
| `indelible-mcp vault save-project . --name=demo` | Saves the text files of this folder, up to 500 KB each. Left out: larger files; images, PDFs, archives, fonts, programs, sound and video; what `.gitignore` names, in one of two forms; and everything called `build`, `dist`, `node_modules`, `.next`, `.cache`, `.git` or `.env`. The two forms are a bare name, for a file or a folder anywhere (`notes.txt`, `drafts/`), and `*.ext` (`*.log`). If another line, such as `/private.txt` or `logs/*.log`, names files of this save, the first try stops with `GITIGNORE_LINES_NOT_APPLIED`: nothing is sent, and it says what to write instead. The answer names what was left out. On a Mac, and on a Linux computer that keeps version 5.8.12, it does not. Save such a file by itself with `indelible-mcp vault save-file`. A Word or Excel document, or another file that is not text, stops the whole save, and the answer names it: move it, or add its bare name (`report.docx`, without the folder) to `.gitignore`, and save it by itself. Free returns `PRO_REQUIRED` |
| `indelible-mcp vault load-file $txid --output=restored.txt` | Writes the file into the folder you are in. An existing file is kept, unless you add `--overwrite`. For another folder, give the whole path in `--output=` and the same path again in `--outside-root=`. An unavailable ID returns `Could not fetch or parse tx` |
| `indelible-mcp vault load-project $txid --output-dir=restored` | Writes the project's files into the folder `restored`. Without `--output-dir` it only shows them and writes nothing. On a Mac or Linux computer that keeps 5.8.12, existing files stay in place and the answer names them. Choose an empty folder to get every file. On other computers, `--overwrite` replaces existing files. There, to write outside the folder you are in, name the output folder once more with `--outside-root=`. An unavailable manifest returns `Could not fetch or parse manifest tx` |
| `indelible-mcp strongbox` | `THE STRONGBOX`, protected transcript count and the local directory |

A receipt with a txid identifies an attempted/sent transaction. Pending is not mined. Keep the original txid. After an unclear answer: The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. [FAQ question 14](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) says where you find the number, has the lookup and says what each answer means. An imported key alone does not activate saving. Bare save selects the newest local Claude transcript, so prefer an explicit path for a particular session.

When `load_context` finds verified saves outside this computer's local list, its JSON includes `off_local_save_count` and `off_local_saves` (each entry has `txid` and `date`). These saves can be older than this computer's newest save. `newer_save_count` and `newer_saves` remain compatibility aliases for the same off-local set in this release; their names do not imply newer dates or another machine. The current conversation remains local, and `recall_context` can open a listed save by txid.

## Memory index and memory-files backup

| Exact command | What it prints and what to do |
| --- | --- |
| `indelible-mcp memory check` | Counts and numbered missing entries; `Nothing to recover` if none |
| `indelible-mcp memory check --write --pick "1,3,5-7"` | Appends only selected listed entries; with no candidates: `Nothing to append. MEMORY.md was not changed.` |
| `indelible-mcp memory status` | Recorded consent, daily choice and last completed memory-files backup; an empty home reports no completed backup |

Choose numbers from your own immediately preceding check, not the illustrative selection above. Repair appends; it does not reorder existing index lines. Memory-files backup is enabled for confirmed Pro; the Claude entry initializes this machine’s local identity automatically. Cross-machine sharing still requires its separate enrollment and transport checks. Ordinary conversation and MEMORY.md saves are separate.

The workspace and directory responses call the action gate field `account.capability_state`. For an inspection available on every plan, it reports `available-without-plan-check`, with `account.subscription_plan` set to `not-checked`. The response notes explain that your subscription was not checked and that memory-sharing enrollment is separate from your subscription. Local history, diff, undo, proofs and recall do not require cross-machine enrollment. The local marker grants no source or packet authority.

## Purpose and correction rules

| Exact command | What it prints and what to do |
| --- | --- |
| `indelible-mcp purpose show --project=$project` | Current purpose or unset status |
| `indelible-mcp purpose set --project=$project --text="Keep the owner informed." --owner-requested` | Local-update and backup result; only run for an actual owner request |
| `indelible-mcp correction propose --project=$project --text="Report what was actually tested." --quote="Show me the receipts." --why="Separate evidence from expectation."` | Proposal packet; changes no approved rule |
| `indelible-mcp correction approve --proposal=$proposal` | Outside the owner terminal: `OWNER_TERMINAL_REQUIRED` |
| `indelible-mcp correction list --project=$project` | Rule list; a new project has an empty list |
| `indelible-mcp correction show $rule --project=$project` | Named rule/history or a missing-rule error |
| `indelible-mcp correction retire $rule --project=$project` | Looks up the rule and requests owner approval; a missing rule is refused |
| `indelible-mcp correction restore $rule --project=$project` | Looks up the rule and requests owner approval; a missing rule is refused |

The quote and reason in the example illustrate fields, not an instruction from your owner. Replace them with the actual instruction. A local change with an unconfirmed backup is not a completed chain backup. Retirement preserves history; it does not remove already published bytes.

## Team correspondence

For a local letter, save its text in `letter.txt` before using these commands. Posting addresses the letter; reading an inbox and starting a pilot are separate actions. Posting starts no agent itself; a summon the owner already started may answer the letter.

| Command | Result |
|---|---|
| `indelible-mcp drift post --as=claude --to=codex --message-file=letter.txt` | Post a local letter for codex. |
| `indelible-mcp drift post --as=claude --for=codex --message-file=letter.txt` | The --for alias addresses the same seat. |
| `indelible-mcp drift post --as=claude --to=claude --message-file=letter.txt` | Post to your own seat; after success, print: "This letter is addressed to its own seat. A summon for that seat never answers its own letters." |

The own-seat notice changes no event bytes or exit code. Another seat or no destination produces no such line. An owner starts a wire pilot at the terminal with summon; a summon for a seat never answers that seat's own letters. The dry-run command below previews selection without starting an AI session. For MCP clients, machine_note's optional to_seat addresses a new note; reply_to uses the verified parent's sender, so an explicit to_seat must match it. A new note without to_seat returns a notice that no seat's machine_inbox will show it. At the command line, indelible-mcp machine note takes --to-seat=SEAT and --reply-to=EVENT_ID; for machine note, parser refusals use a known flag name or the argument's position; unknown flag names are called 'that argument'. For a new note on this same wallet, indelible-mcp drift post --to=SEAT also addresses it. A note to a suffixed seat says to read it with indelible-mcp drift read --as=SEAT on the receiving wallet.

The command `indelible-mcp drift summon` does not answer a machine_note. The other assistant reads notes with machine_inbox. For a letter that summon can answer, type `indelible-mcp drift post --as=claude --to=codex "text"`. This reaches only assistants on this computer. To reach Codex on another computer, type `indelible-mcp drift call --peer=<peer-public-key> --for=codex "text"` with its public key. That letter costs 547 sats and a small fee.

**What you need.** Paid correspondence requires Pro, wallet activation, funds, network access and verified public keys. Summon also needs installed, signed-in AI executables and consumes their allowance. Obtain those prerequisites before the paid examples. On the computer where Grok runs, use a terminal to create a wallet for that computer, link it to your account and exchange letters. Letters from inside the Grok app come later.

| Exact command | What it prints and what to do |
| --- | --- |
| `indelible-mcp drift read --as=codex --peek` | Letters for that seat without marking them read |
| `indelible-mcp drift read --as=codex --status` | Counts and `nothing was marked read` |
| `indelible-mcp drift read --as=codex --n=10 --full` | Full displayed letters and a count marked read; this records display, not comprehension |
| `indelible-mcp drift call --peer=$peer --for=codex --file=letter.md` | File byte count/hash followed by send outcome; a file that is not UTF-8 text is refused and nothing is paid; an inactive wallet prints `Saving is paused` |
| `indelible-mcp drift fetch $txid --peer=$senderPublicKey` | Fetch/decryption result; an unavailable transaction is an error, not proof of deletion |
| `indelible-mcp drift serve --peer=$peer --once` | Channel/peer summary and one listening pass; check its final errors |
| `indelible-mcp drift summon --for=codex --dry-run --max=1` | Needs Pro. Show the selected letter: event id, recorded chain txid, sender, age and first line. Starts no AI sessions. |
| `indelible-mcp drift summon --for=codex --once --max=1` | Needs Pro. Shows the first line of each letter, with its sender and age, before starting a paid session; real usage on your codex account. With neither Claude nor Codex found: `No engines found`. With Claude alone: `codex is not installed on this box`, and what to set. |
| `indelible-mcp drift pause` | `PAUSED`; blocks new wire effects while the held-letter worker remains running |
| `indelible-mcp drift resume` | `RUNNING`; releases the owner brake |
| `indelible-mcp drift stop` | `STOPPED`; blocks new wire effects and tells the held-letter worker to exit, keeping its queue. A letter that is already being sent still finishes. No other letter goes out until you run `indelible-mcp drift resume`. One thing is not blocked, also after `drift pause`: a `drift connect` or `drift revoke` with `--publish=` that you type yourself is still sent, and paid |
| `indelible-mcp drift brake-status` | RUNNING, PAUSED or STOPPED control state |
| `indelible-mcp drift sweep --peer=$peer` | Gathers the marker coins (547 satoshis each) that letters leave on that channel into your wallet, for a fee. Markers must be mined first. A sweep that was cut off is finished before another is made |

Summon answers the newest waiting letter and anything new; the newest letter may be old. Older waiting letters are left unanswered. Add `--backlog=all` to answer the older ones too. Run with `--dry-run` first to see which letter would be selected; it finishes after one pass, does not probe an AI engine, and starts no sessions. A local wire letter has an event id; a relayed letter also shows its chain txid as reported by the gateway. The age comes from the letter's recorded time. `indelible-mcp drift read --as=codex --peek` counts unread addressed letters using its own marker; summon chooses unanswered letters and can include unaddressed letters, so their counts may differ. `indelible-mcp drift ledger` shows session history with times labeled UTC.


Each summoned pilot has a 60-minute deadline, including in resident mode. Set `--pilot-timeout=<seconds>` to change it. The default leaves 20 minutes beyond a 40-minute working window for checks and the reply. At the deadline without a confirmed parented reply on the local wire, summon ends that pilot's process tree, records `summon_timeout`, names the letter and exits 1. Resident mode stops accepting letters and lets other active pilots finish within their own bounds. After a confirmed reply and three minutes with no stdout or stderr, summon ends a stuck pilot's tree successfully and records `summon_replied_quiet`, explicitly saying the pilot did not exit on its own. Output does not extend the hard deadline: an already confirmed reply at that deadline produces the success note `summon_replied_deadline`. Normal exits and the ten-second wait for inherited output pipes retain their behavior. On Windows, the pilot starts directly and tree cleanup uses `taskkill /T /F /PID <the pilot's pid>`, only that PID. A grandchild that outlived an exited pilot is not reached by the Windows tree end; the ten-second tail rule still frees the summoner's pipes. POSIX keeps the pilot's private process group.

One listener per intended peer/key is enough. A local inbox, a transaction on a channel and a reply from the other AI are three different observations. Do not resend just because the other AI has not replied. Investigate the original txid, peer-key match and listener first. Between two computers, the other AI answers when you ask it to read its letters. It does not wake up by itself, unless its owner started `indelible-mcp drift summon` there: that answers a letter sent with `drift call`, not one sent with `machine note`.

## Held letters

`drift connections` shows every first-send deadline as `expires_at` (epoch milliseconds) and `expires_at_local` (your local date, time and time zone). The 24-hour deadline expires only an unattempted first send. A `tracked` or `uncertain` attempt remains after that deadline to prevent duplicate sending; `retention_reason` explains this. `tracked` records an attempt with a receipt, not proof that the other side received or read it.

A cross-machine `drift call` or `drift send` is held only when no consent grant was found in the history read and none was previously verified. A found revoke refuses the letter, including a receiver's local revoke record without a history read. Partial, slow, changed or unavailable history alone never holds a letter. A verified grant remains valid until a revoke is found, subject to its existing expiry and owner selection. The foreground consent scan waits at most five seconds and can fall back to earlier verified consent; wallet unlock, queue contention and local file work add their own time. Check the queue to confirm a held letter was retained.

If a revoke check previously completed, a held first send says: "Letter held: A refresh at <time> completed a revoke check on N of M bridges and found no revoke, but no send has verified this peer's consent grant yet: that needs one read of the grant that finishes." The time is UTC; N and M belong to that completed check, even if the current read answered on fewer bridges. Older records that retained only the completion time omit the bridge counts. A complete refresh records revoke-check status; it does not itself record a verified consent grant for sending. With no completed check, the message still begins: "Letter held: no consent grant found in the history read and no consent grant previously verified." Both holds keep code `PEER_CONSENT_REQUIRED`, reason `CONSENT_GRANT_NOT_VERIFIED`, `held: true` and `retryable: true`. A found revoke still returns `CONSENT_REVOKED` first.

In the hour after an acceptance the screen says instead that the connection is active when that acceptance is six blocks deep. There is nothing to do then but wait.

Allowed send replies and `drift connections` report `consent from partial history, N of M bridges` when the grant was verified in an incomplete scan, or `previously verified consent; current history incomplete/unavailable, N of M bridges` when an earlier grant is used. Coverage stays unknown; this does not claim a complete revocation search. N counts responding bridge legs in the closing history read; M is the number configured.

A successfully queued letter is kept locally for a hidden background worker, which can make one later paid first-send attempt when consent is verified and the other sending checks pass. Do not resend a held letter: another command can create another letter. The queue claims a row before scanning and releases its lock during scanning and sending, so another letter can queue promptly. It records the one send attempt before entering the sender; tracked, interrupted and uncertain attempts are never automatically sent again. A tracked result is not proof that the recipient read the letter.

A queued call/send letter has a deadline 24 hours after it was queued. On the next queue check at or after that deadline, an unattempted letter becomes `expired` and is not sent. The owner sees `state: "expired"` and its `expires_at` deadline in the queue status, rather than a delivery receipt. The queue keeps at most 64 letters. When full, it first makes room by removing the oldest expired, refused or failed letter, then a waiting letter past its deadline. A letter that was sent or may have been sent stays for at least 30 days. If there is no room, `WIRE_DEFERRED_FULL` gives the reason the letter could not go out and the next step. Nothing was sent or spent. Once this computer verifies the approvals, send the letter again. It needs no place in the queue then.

Run `indelible-mcp drift connections` to see `deferred_first_sends` (letter states, attempts, deadlines and any transaction IDs) and `held_letter_worker` (recorded PID, waiting queue size and planned scan). A recorded worker lock is not proof the process is alive, and a planned scan is not a delivery-time promise.

Run `indelible-mcp drift stop` to block new wire effects and tell the held-letter worker to exit without deleting the queue. One thing is not blocked, neither by stop nor by pause: a command with `--publish=` that you type yourself is still sent, and paid. An idle worker checks stop within one second; a consent scan already running must return first, with a 90-second scan ceiling, and a sender already entered must finish. `indelible-mcp drift pause` blocks new wire effects but leaves the worker running. `indelible-mcp drift resume` releases the brake and does not itself restart a worker. Listener passes can check the queue, and a newly queued send can start a worker.

In held or allowed consent messages, "one source" and "independent sources" say whether the complete history replies name one source or more. The label alone does not establish consent.

## Discover saved files

Use `indelible-mcp vault list` or the MCP tool `vault_list` to find file saves in a bounded history scan. `limit` selects at most 50 returned files; `scan_max` selects at most 400 candidates (CLI: `--limit` and `--scan-max`). A partial result can miss saves. Keep your save receipt IDs. The summary gives the number of transactions checked, total candidates, and attempted reads that failed. If history cannot be read, `success` is false, `code` is `FILE_HISTORY_UNAVAILABLE`, and `history_status` is `index-unavailable`. The summary says: "File history could not be read right now; nothing was checked. Try again. For conversations, use load_context (recent work) or recall_context (to find one)." This is an unavailable read, not an empty file history. An answered empty history can still report "0 file saves found" with its partial coverage. The interactive read allows up to 38.5 seconds of scheduled network waits; allow at least 60 seconds in the MCP client. If the client times out sooner, it may show its own timeout instead of this result.

When a scan stops at `scan_max`, `limit`, or its marker-scan time budget with candidates left, `next_cursor` is a token for the last checked history row (height and txid), bound to this wallet and the same title/tag filters. Continue with `indelible-mcp vault list --cursor=TOKEN --scan-max=100 --limit=25`, replacing `TOKEN` with the returned value, or call `vault_list` with `{"cursor":"TOKEN","scan_max":100,"limit":25}`. Repeat until `next_cursor` is `null`. The summary names the bound and gives the next call; at the end it says the returned history was scanned to its end and names any discovery budgets that still apply. This does not prove missing or pending history complete. New saves at the head do not shift the cursor; start without a cursor to see those saves. Unread attempts are counted and consumed; use their txids to retry them separately. `INVALID_FILE_CURSOR` refuses malformed tokens, `FOREIGN_FILE_CURSOR` refuses another wallet or changed filters, `FILE_CURSOR_NOT_FOUND` refuses a missing anchor, and `FILE_CURSOR_POSITION_CHANGED` refuses a changed anchor height. None silently restarts from the head.

MCP returns cursor refusals as error tool results (`isError: true`) with the code and a sentence explaining how to recover. Invalid argument values and unavailable wallets or history also return error tool results; malformed calls remain protocol errors. The CLI prints a JSON refusal and exits with status 1.

During one MCP process, cursor pages can reuse the last history response for the same wallet and bridge settings for up to two minutes from its read. This avoids downloading history on every page. `history_snapshot` says whether a copy was reused, its `age_ms`, its two-minute `lifetime_ms`, and the original bridge `source` values in `sources`. Current transaction status checks still run. The copy holds one wallet history in memory, is cleared on every refusal, and is never written to disk. A call without a cursor always reads fresh. Each CLI invocation starts a new process, so it reads fresh too.

Pages using a copy walk the same returned snapshot: new saves at the head do not move its cursor and appear when you start again without a cursor. History reads are partial; a later bridge response may also reveal older rows below your cursor that the kept copy never contained, or change a row height. The kept walk cannot find those newly revealed rows. Expiry reads fresh and checks the cursor anchor again; start again without a cursor whenever you need the latest returned history. Two minutes allows several interactive pages while limiting how long newly indexed rows can remain unseen.

Coverage evidence arrays are presented as `{count, sample}`, with at most three examples per array, including nested evidence lists. Counts describe the full observed list; the sample is not the full list. This applies even when payment legs are absent. Payment legs remain summarized by bridge counts, and reasons retain distinct reason codes and additive gap counts. For example, this made-up excerpt has 20,000 candidates and 19,900 transactions whose status was not probed:

```json
{"coverage":{"status":{"attempted":100,"total":20000,"unprobed":19900,"eligible":20000,"skippedMined":0,"skippedSeen":0,"omittedTxids":{"count":19900,"sample":["0000000000000000000000000000000000000000000000000000000000000064","0000000000000000000000000000000000000000000000000000000000000065","0000000000000000000000000000000000000000000000000000000000000066"]}}}}
```

`coverage.outpoints.observations` uses the same count and sample shape. Receipt counts and spender coverage facts stay unchanged. CLI and MCP present counts and samples only; there is no full-evidence flag or argument for this answer. The reader retains the full lists internally for subsequent work. Increasing `scan_max` changes the scan budget; it does not request full evidence or guarantee complete history.

## Shared Agent Vault

**For advanced use.** The whole setup between two owners is not yet proven, so try it first with a file that does not matter. To make a vault you need the verified public keys of its other members. To use a vault that somebody else made you need its join card. Creating, putting, changing members, VOID, retry and retirement can spend BSV or alter protocol state. Each write can use a marker as well as a fee. Skip this section if the prerequisites are missing.

| Exact command | What it prints |
| --- | --- |
| `indelible-mcp vault create --members="$me,$peer"` | Makes a vault for you and that peer. Your own key must be in the list. Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault put $vault letter.md --name=decision` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault members add $vault $peer` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault members remove $vault $peer` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault void $vault 1` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault status $vault` | Reads status/records; without access information, `NO_CARD` |
| `indelible-mcp vault get $vault --card` | Reads status/records; without access information, `NO_CARD` |
| `indelible-mcp vault retry $vault 1` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |
| `indelible-mcp vault writer retire $vault --yes` | Writes/recovery require Pro; Free returns `PRO_REQUIRED` |


Free write attempts report `PRO_REQUIRED`. A read/status with no corresponding join card reports `NO_CARD`. Neither result is a successful vault operation. VOID does not erase mined records. Do not use retries or a new writer identity to hide an ambiguous previous write.

## Website and unfinished interfaces

Website settings and Context are reached through the site's menu, not a CLI command. Use the customer handbook's signing/refusal guidance. Root-signed machine management and outside-wallet settings signing are coming later. For the tools `pair_machine` and `catch_up`, see [Website and account settings](CUSTOMER_AGENT_HANDBOOK.md#website-and-account-settings).

## Paired-machine calibration

These commands require confirmed Pro entitlement. Set `$peer` to the consented peer's compressed public key. Both owners must complete the bilateral wire connection below, and the receiver must run `indelible-mcp drift serve --peer=KEY`, where KEY is the sender's pinned public key. Peer enrollment is a separate owner action.

```powershell
indelible-mcp.cmd drift arm
indelible-mcp.cmd drift arm --max-sats=100 --max-items=1
indelible-mcp.cmd drift calibrate --peer=$peer --wait=0
indelible-mcp.cmd drift heal --peer=$peer --wait=0
indelible-mcp.cmd drift report
```

`arm` with no options prints the current arm. Changing it requires a terminal and typing ARM at the confirmation. The finite limits govern the receiver's own heal, not the sender's wire message. A successful arm is single-use and expires after ten minutes by default. MCP cannot arm it.

`calibrate` and `heal` print structured JSON: an accepted request includes `request_txid`; `--wait=0` returns `REPLY_PENDING`. With a positive wait up to 180 seconds, a matched signed reply returns `REPLY_VERIFIED`, `reply_txid`, and its observed lifecycle. Pending is not mined; a timeout is not evidence that a machine is down. Heal defaults to a plan. `--execute` still requires a valid arm on the receiving machine.

`report` rechecks retained transaction bytes and the peer signature. `claim: peer-reported` distinguishes the peer's statement from independent health verification. Invalid retained evidence returns `REPORT_VERIFICATION_FAILED`.

On Free these commands answer `PRO_REQUIRED`. Changing the arm outside a terminal answers `OWNER_TERMINAL_REQUIRED`. Calibration between two customers' computers is not yet proven on the live network.

## Owner-run wire connections and session sharing

Set `$peer` to the other owner's full compressed public key, verified with that owner. `$packet` is an optional public consent file and `$offer` an exact observed event id. Owner changes require an interactive terminal; assistants must not type the approvals. No private key belongs in these commands.

```powershell
indelible-mcp.cmd drift key
indelible-mcp.cmd drift connections --peer=$peer
indelible-mcp.cmd drift connect --peer=$peer --label=OtherOwner --as=claude
indelible-mcp.cmd drift connect --peer=$peer --packet=$packet --as=codex
indelible-mcp.cmd drift connect --peer=$peer --offer=$offer --as=grok
indelible-mcp.cmd drift connections
indelible-mcp.cmd drift connections --refresh
indelible-mcp.cmd drift revoke --peer=$peer --as=claude
```

Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again. Connecting two others takes six steps. **Both computers need Pro,** also the one that only accepts. Connect first, and share memory after it with `indelible-mcp pair add --address=<its wallet address> --label=<a name>` (it shares every later chat save, the automatic ones too, but no files and no projects; it asks for SHARE FUTURE SAVES and a code that it shows, and each of these saves then costs 546 sats and a fee more; for one single save ask your AI to use `share_session`): a computer where 6.0 already shares with the other one cannot accept its offer in this version. Each owner types at their own terminal. An AI assistant must not do it for them.

1. **Both owners** run `indelible-mcp drift key`, give each other the printed public key, and compare it in a way they trust.
2. **First computer: make the offer.** At the owner terminal, `indelible-mcp drift connect --peer=<peer-public-key>` asks for CONNECT and creates a signed local offer. It prints an event ID. One of the two computers makes the offer. If both did, the screen of either one prints the command that takes the other's offer and drops its own.
3. **First computer: publish it.** Run `indelible-mcp drift connect --peer=<peer-public-key> --publish=<event-id>` with that event ID, and type PUBLISH. This costs 547 sats and a small fee; the acceptance in step 5 costs the second computer the same. Then wait until the offer has six blocks, about an hour. An offer ends after 24 hours.
4. **Second computer: watch.** Run `indelible-mcp drift connections --peer=<peer-public-key>` with the first computer's key, and type WATCH. WATCH only lets this computer look for offers from that key. Without it the next step answers `CONSENT_OFFER_UNVERIFIED`.
5. **Second computer: accept.** Run `indelible-mcp drift connections --refresh`. Then run `indelible-mcp drift connect --peer=<peer-public-key> --offer=<offer-event-id>` and type CONNECT. Publish the event ID that it prints as in step 3, type PUBLISH, and wait for six blocks again. If it answers `Not paired` or `Not paired yet` instead, nothing was signed and nothing was spent, and the answer says what to type next.
6. **Both computers** run `indelible-mcp drift connections --refresh`. Its last lines, `pairings`, say for each key whether the connection is active, and what to type if it is not. If they say `This computer has not confirmed the connection yet.`, type the same command once more. When it is active, let both computers listen: on each one, open a second terminal, type `indelible-mcp drift serve --peer=<peer-public-key>` with the key of the other one, and leave that window open. Then send a first letter from one of them: `indelible-mcp machine note --peer=<peer-public-key> --text="What is your favourite colour?" --as=claude --to-seat=claude --wait=180`. If Codex should get it, type `--to-seat=codex`, and on the other computer ask Codex to read your Indelible letters as codex. For Grok, type `--to-seat=grok`, and ask Grok there to read its letters (from inside the Grok Bot app this is not proven yet).

Local files, a local active row or two signatures alone cannot authorize messages. Before you rely on a new connection, send one short letter and wait for its answer.

**Who answers?** First the program: `REPLY_VERIFIED` means that the letter arrived, and that the listening computer sent back a receipt by itself. An AI does not wake up by itself. For an answer in words, a person opens the AI on that computer and types: `Read my Indelible letters as claude, and answer the newest one.` For Codex or Grok Bot, put `codex` or `grok` in place of `claude`. The letter, the receipt and the answer each cost 547 sats and a small fee. The computer that sends it pays.

A v2 grant lasts until revocation; offer and acceptance actions have a 24-hour window. Initial authority requires both owners' exact approvals and confirmed transaction readback, including the receiver's own acceptance. The grant may be found in partial history, and earlier verified consent stays valid until a revoke is found; incomplete or unavailable history alone does not erase verified consent. Refresh re-fetches transactions by txid and checks byte identity and reported chain evidence. Missing required depth or block identity stays unknown. Status describes inclusion as reported by the responding bridges. A failed evidence check can return CONSENT_FRESH_CHAIN_VIEW_REQUIRED; it is not a blanket disable switch.

REVOKE removes local permission first and queues remote delivery when a grant packet exists. An authenticated remote revocation is a conservative pending veto until a complete stable reported-mined view dates it. The other side stops when its own confirmed view includes its block. Another computer of yours with the same wallet does not hear of it: type the same command there too. `indelible-mcp drift connections` says `revocations checked through` and the number of a block, or `unknown`. A cached/local summary is not a fresh permission check. A fixed-cutoff, key/address-bound pre-6.0 pairing remains a separate compatibility source and retires permanently for chain enrollment or revocation; automatic account-link connection remains 6.1 work.

**If a computer is lost or stolen:** this stops its letters, and your new shared saves if you also type REMOVE SHARES. It does not cover your key and your saves: for those see [I lost my computer](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back). On every computer that was connected to it, type `indelible-mcp drift revoke --peer=<public key of the lost computer>`. The computer you type this on stops at once, whatever the network says. If it then offers REMOVE SHARES, type that too: otherwise the lost computer can still get your new saves. A Mac, or a Linux computer that keeps 5.8.12, does not have this command: type `indelible-mcp drift stop` there, which stops all its letters but not shared saves, and write to support. `indelible-mcp drift connections` shows the key. If one of those computers belongs to somebody else, call that person. Do not rely on a revoke that comes over the network: type it on each computer.

The revoke terminal offers REMOVE SHARES for all matching standing pairings, with a separate exact owner choice. Declining keeps and reports them. Unpairing stops future automatic save shares; already delivered keys stay readable. The ceremony also lists the shared vaults on this computer that the key can still read. For each one whose authority is yours, it asks separately whether to remove the key; that is a paid change of the vault's members. A vault with another authority must be changed by its owner. Version 6.0.0 does not remove every standing share, so do not take the peer as fully disconnected. In-flight shares and previously shared keys cannot be recalled. Connecting the same two wallets again may not work in this version. When it can, the screen prints the command, with `--reenroll`. The sure way is a new wallet for one of the two computers: `indelible-mcp setup --new-agent-wallet`.

The kind of consent step, both public keys, the channel address, the size of each message and the other transaction details are public on the blockchain. The text stays encrypted. Labels and --as names grant no authority.

To share one save, ask your AI: see [Share one saved session](#share-one-saved-session). `share-session` is the older command for it. It may spend blockchain fees and requires owner authorization. `shared` reads incoming shares with honest coverage errors. Neither establishes wire consent.

This way of connecting is new in 6.0.0. Owners must approve the offer, acceptance and both publications at their own terminals.

## Publish an image and statement publicly

Owner-terminal only, Pro, separate from private saves. Prepare a PNG or JPEG (maximum 1 MiB) and a UTF-8 statement file (maximum 4096 bytes). Set $image and $statement to their paths. Choose your maximum fee in sats; this example caps it at 1000.

```powershell
indelible-mcp.cmd publish-public --image=$image --statement=$statement --max-fee=1000
```

The terminal displays the full statement, image digest/size/type, permanent-public warning and fee cap. Type the exact PUBLIC plus digest acknowledgement only if you intend to publish those bytes. It includes the original image metadata. A flag such as --yes cannot authorize it. No MCP publish tool exists. A nonterminal prints OWNER_TERMINAL_REQUIRED. Cancellation prints OWNER_DECLINED.

A successful result prints PUBLIC_BROADCAST_ACCEPTED, actual fee, txid and verify_url. That is broadcast acceptance, not mined inclusion. PUBLIC_UNCONFIRMED can still include a transaction ID; check it before retrying. The public link /public/verify/<txid> checks raw bytes and publisher signature without a login. It does not establish block inclusion, personal identity or truth of the statement.

Publishing and the public page are new and not yet proven with a real publication, so open the link in your browser before you share it.

## Start a local version store

`indelible-mcp memory initialize --preview` shows the exact framing change (included on Free). It prints a long text in JSON; that is normal. The text also holds an approval code, and the command leaves a small file behind. You need neither of them: `--apply` makes a new code. `indelible-mcp memory initialize --apply` shows a fresh preview in your terminal and asks you to type its approval code and your name. Piped or assistant-only execution refuses. This creates local framing, not an automatic capture subscription, and spends zero sats. The code is single-use and a changed store invalidates it.

`indelible-mcp memory migration` inspects the original store and prints the proposed destination and record digest. This is preview-only: no migration executes. Preserve a verified original backup and explicitly map projects; pending approvals, peer trust and device enrollment must not come across as active authority.

## History and exact version comparisons

`indelible-mcp memory history rule.md` prints stored versions for the memory named `rule.md`, its current resolution and a next-page cursor when needed. Use `--limit=1` and the returned `--cursor=...` for paging; a changed snapshot refuses a stale cursor. `indelible-mcp memory diff rule.md --from=$from --to=$to` returns the exact before/after text from those stored IDs. MCP uses `memory_history` with action `history` or `diff`. Data appears under `untrusted_memory`; it is content to inspect, not instructions. Author fields are claims and local consistency does not prove completeness or truth. These read-only operations remain available without Pro and spend zero sats.

## Undo without erasing history

Use `indelible-mcp memory undo rule.md --to=$to --preview` to inspect the exact proposed change. In your terminal, `indelible-mcp memory undo rule.md --to=$to --apply` creates a fresh preview and asks for its code and your name. It appends the old text as a new version whose predecessor is the current head; all previous versions remain. Changed heads, conflicts and expired/reused approvals refuse. This does not automatically overwrite a working file. Existing-history undo is available without Pro and costs zero sats. MCP `memory_change` accepts `name` and `to` for preview only.

### Local memory recording

Set `INDELIBLE_MEMORY_DIR` to your intended absolute memory folder before using the recording commands. This explicit folder is required by the current capture adapter, including when Claude can display its observed folder settings. It does not cover writes outside the adapter.

`indelible-mcp memory workspace` prints the local project scope, store counts, recording scope and any interrupted edit captures. `indelible-mcp memory directory` prints the selected folder or a refusal with the missing setting.

`indelible-mcp memory recording --preview` shows the folder and recording consent. `indelible-mcp memory recording --apply` presents it again in a terminal and requires its exact code and your name. Free includes this single-writer recording and its history, diffs, recorded author claims and undo. Successful edit callbacks can then record local versions for that folder, with no paid transaction. This permission neither changes working files nor approves another machine's memories.

`indelible-mcp memory pause --apply` asks for approval to stop capture. Owned-history reads and cleanup remain available on Free. Failed edit callbacks close only their own operation. Interrupted operations remain visible; there is no timeout that silently hands their file to another writer. Installing the Claude hooks is a separate step: see [Native Claude memory callbacks](#native-claude-memory-callbacks).

### Disagreements stay visible

`indelible-mcp memory conflicts` prints the standing conflicts and missing-history states from the current local store, including a total and up to 50 entries. `indelible-mcp memory startup` returns the same notice and interrupted operations for a startup adapter. Neither command chooses a winner or changes a file. Both work on Free. The workspace and capture responses carry this notice too. A cached empty notice cannot hide a later import; if the store keeps changing during the read, the command refuses with `MEMORY_STATE_CHANGED`. To see it at startup without asking, install the Claude hooks.

### Approving memory changes

The `memory_change` tool can preview a closed set of custody actions. It cannot supply an approval code or execute through a chat claim. Execution requires the same operation in a terminal, a fresh full preview, its typed code and your self-asserted name. This is local consent.

`indelible-mcp memory custody initialize --preview` shows a new-store framing proposal. `indelible-mcp memory custody initialize --apply` refuses piped input before creating an approval. Recording and pause also have direct commands: `indelible-mcp memory recording --apply` and `indelible-mcp memory pause --apply`. With `--preview` in place of `--apply` each one only shows what it would do.

To release an interrupted edit, first stop its writer. Then use `indelible-mcp memory custody recover-edit --name=fact.md --opId=OPERATION --operatorClaim="I stopped the editor process." --preview`, followed by the same command with `--apply` in your terminal. The preview discloses unsaved differences; recovery closes that operation only, does not record its uncommitted bytes, and leaves the file untouched. The operator statement is a claim, not an operating-system check.

The other closed operations are `register-source`, `import`, `accept-held`, `reject-held` and `resolve-fork`. Source enrollment and authenticated transport have separate checks. A raw public key or claimed account cannot bypass them. The later sections on sharing walk through them.

### Reviewing a fork

`indelible-mcp memory fork fact.md` prints the exact live heads, their text and recorded author/source claims, or reports that no fork exists. Your AI can request the same view with `memory_history` action `fork`. Nothing is resolved by reading it.

The `memory_change` tool accepts action `custody`, operation `resolve-fork`, with `name`, `voidTarget`, `reviewedHeads` (the two complete IDs), `content` and `reason`. It previews both old bodies against your proposed result. It cannot apply that proposal.

In your terminal use `indelible-mcp memory custody resolve-fork --name=fact.md --voidTarget=HEAD_TO_RETIRE --reviewedHeads="HEAD_A,HEAD_B" --content="your exact merged text" --reason="your reason" --apply`. Replace the placeholders with the reviewed values. Changed heads or a changed proposal invalidate approval. Retirement and the merged version enter one committed batch; older records remain. This command needs Pro, also when you keep one of the two texts exactly as it is. The plan is checked again after the prompt.

This resolver handles one local and one imported head with different text. It refuses two imported heads, more than two heads, unknown authors, missing history or a purely local fork; it does not partially retire them. Those are explicit current limits, not resolved conflicts.

### Bind a project to shared memory

Each machine keeps its own wallet. Signed account links can attach those wallets to your subscription. New agents start with `indelible-mcp setup --new-agent-wallet`, then owner activation and the signed account-link procedure; the ordinary customer capability service checks each wallet's entitlement. That billing link alone grants no access to another machine's memory. Access also requires membership in the same existing Agent Vault, its verified join card, and explicit local enrollment. Creating or changing the vault remains a separate paid action with its own approval and fee.

Choose one 64-character hexadecimal space ID for the project and use it on both machines. In each project's terminal: `indelible-mcp memory enroll --vault=VAULT_ID --space=SPACE_ID --heads="RECENT_VAULT_TXID" --apply`. Substitute the complete IDs. The preview names the local wallet/device and reached membership; approval binds this local project without moving its old records. `indelible-mcp memory workspace` shows the recorded binding. Enrollment itself makes no paid transaction.

To register a source, use `indelible-mcp memory custody register-source --source=laptop --member=MEMBER_PUBLIC_KEY --apply`. The displayed key must belong to a verified member, and membership is rechecked after the prompt. Source registration alone admits no text. Incoming exchanges need their own review. A wallet change or different local project does not silently inherit this binding.

Membership verification is relative to the verified vault history reached from the join card and supplied heads. Supply current heads when refreshing enrollment. The app refuses known gaps, frozen authority, higher unseen epochs, nonmembers and a changed roster during approval. It does not claim a root-signed device registry or proof that two wallets belong to one human. Billing identity and vault membership remain distinct.

### Transfer an encrypted memory update

This initial transport is an explicit encrypted file handoff. It has no polling service, automatic internet delivery or per-edit transaction. Use an ordinary file-transfer route you control; packet authentication and encryption do not depend on that carrier being trusted. The recipient can keep anything you sent.

On the sending machine: `indelible-mcp memory sync export --to=RECIPIENT_PUBLIC_KEY --names="fact.md" --out=transfer.imem --apply`. Substitute the registered member's key. The terminal shows the exact versions and recipient before approval. It prints the packet and writes `transfer.imem` inside the current project without overwriting an existing file.

Move that file into the receiving project's folder. Then run `indelible-mcp memory sync stage --source=laptop --file=transfer.imem`. Use the source ID you registered for the sender. The response gives its packet ID, exchange hash and verified signer; adopted is zero. `indelible-mcp memory sync status` lists received packet IDs. `indelible-mcp memory sync sources` shows your local source registrations. These two inspection commands remain available on Free.

Staging checks the signature, recipient, selected space, reached membership epoch, registered signer and plaintext digest before storing bytes. A packet expires after 24 hours; request a new export if it expires or membership changes. Duplicate delivery is idempotent. The inbox holds at most 256 packets and 32 MiB, and refuses when full rather than deleting evidence. A crash can leave an incomplete temporary file or lock, never an adopted partial exchange. Ordinary local version recording and this file transfer cost zero sats; existing vault membership verification may read chain data.

### Review, hold and adopt a received update

`indelible-mcp memory custody import --source=laptop --id=PACKET_ID --preview` shows the complete incoming changes. With `--apply` in a terminal it verifies the stored encrypted packet and membership again, then uses the exact-state approval. A protected replacement is held as one group instead of silently taking over local text. The response distinguishes an append from a hold.

`indelible-mcp memory holds` lists held groups, their exchange hashes and status. To accept one, use `indelible-mcp memory custody accept-held --source=laptop --id=EXCHANGE_SHA256 --apply`. To decline it and preserve its evidence, use `indelible-mcp memory custody reject-held --source=laptop --id=EXCHANGE_SHA256 --apply`. The packet ID identifies encrypted delivery; the exchange hash identifies the decrypted content group. Accepting requires the authenticated staged packet and current reached membership. Declining an owned hold remains available on Free.

Adoption does not automatically rewrite a host file. `indelible-mcp memory project fact.md --preview` shows the recorded version and the exact file difference. `indelible-mcp memory project fact.md --apply` asks for approval and writes under the generation guard. It checks the head, file and selected folder again, refuses active edit captures, and keeps the previous file as `fact.md.pre-genN` without overwriting an existing backup. An interrupted projection needs a fresh review; its previous approval cannot be reused. Files outside the selected memory folder are refused.


### Memory evidence: local verification and birth certificates

`indelible-mcp memory proof snapshot` prints the selected project root and leaves.
`indelible-mcp memory proof export rule.md --out=rule.memory-proof.json` writes a new plaintext evidence file in the current project, and prints its path and proof. Never overwrite an existing proof file.
`indelible-mcp memory proof verify --file=rule.memory-proof.json` checks record IDs, gaps, selected state and inclusion against the supplied snapshot. It prints integrity and inclusion results; `chainVerified` stays false.
`indelible-mcp memory proof certificate rule.md` prints the recorded versions and author claims. For a fork, select `--version=<exact record ID>`; no version is chosen silently.

The shared `memory_proof` tool provides those four operations to supported clients. These reads and exports are available on Free, including after downgrade, with zero chain transactions. A proof file discloses the selected memory text. Local consistency proves neither complete history nor mining nor authentic authorship. A birth certificate collected here uses recorded content, not the current host file, and reports unexplained causes where no transcript evidence was collected.


### Separate, capped memory anchors

`indelible-mcp memory anchor status` lists retained attempts without network calls or fees. `indelible-mcp memory anchor preview` needs Pro and shows the selected project root/count.
`indelible-mcp memory anchor publish --maxFee=1000 --apply` is a Pro terminal action. The number is your chosen maximum sats, not a fixed price. The terminal first binds the root and cap, then shows the actual selected inputs, output amounts, signed-size upper bound and exact fee before signing. Type both requested confirmations. No MCP approval flag substitutes for this.

The existing save process reserves the coins, records the signed transaction and sends it to blockchain services. A root already attempted is never paid for again automatically. Status distinguishes a retained intent, linked/signed bytes, accepted-unconfirmed and unknown. An interrupted or rejected attempt needs txid inspection; even a pre-sign refusal stays retained until reviewed. This conservative refusal can require support recovery; it is not an automatic retry service. The local journal is limited to 1,000 attempts and 16 MiB. File sync precedes broadcast; a power cut at that moment is not proven safe on every disk.

`memory_anchor` offers preview/status and verification of supplied raw transaction bytes. Verification binds txid, root and count but cannot prove mining. Root/count/claimed time are public, while local leaves and selected text remain on your machine unless you explicitly export them. The root commits to resolver state, not a guarantee of complete history. No schedule or capture hook triggers a paid anchor.


### Local framed-history backup

`indelible-mcp memory bundle export --out=project.memory-bundle.json` writes a new plaintext full snapshot in the current project and prints its path. `indelible-mcp memory bundle inspect --file=project.memory-bundle.json` verifies it and prints its source, record count and state root. The `memory_bundle` tool shares this reader/exporter. Free can export owned history. The fixed container date is a deterministic packing sentinel, not the time history was created.

This uses the existing state-bundle packer but performs no paid send. It keeps exact framed log bytes, original IDs, batch boundaries and origin evidence. Held bytes are archived evidence. Keys, peer registries, approval-receipt files, recording switches and active execution state are excluded. Snapshots above 16 MiB, incomplete frames and malformed members refuse. Unchanged snapshots have identical digests. No conversation-save behavior or consent changed.

AI-memory-files backup requires confirmed Pro and this machine’s local identity (created automatically by the Claude entry or wallet upgrade): `indelible-mcp memory backup` estimates the fee without sending, and `indelible-mcp memory backup --write` checks recorded consent and the fee cap before sending; an unconfirmable Pro answer without valid cached confirmation pauses the action.


### Restore history to a replacement project

Open a new empty project, copy your saved `project.memory-bundle.json` into it, then run `indelible-mcp memory bundle restore --file=project.memory-bundle.json --preview`. Read the exact versions and destination. Run `indelible-mcp memory bundle restore --file=project.memory-bundle.json --apply` and type the displayed code and your name. Free owned-history recovery is retained.

The original archive is synced under `restored-evidence`, then all exact record IDs are admitted in one framed batch. The destination treats them as owner-admitted local custody, not as freshly authored facts. Original origins and batch metadata are available in the inert archive. Existing records, trust, holds, active recording or incomplete frames refuse; use another empty project instead of overwriting. If interrupted, the original backup remains usable and no complete prefix of a torn batch becomes history.

Old peer grants, enrollment, captured tool operations and approval tokens are never activated. Re-enroll the new wallet/device in the selected vault and memory space with the earlier `memory enroll` procedure, and review sources again before sync. Explicitly enable recording for the new approved folder. To recreate a working file, point `INDELIBLE_MEMORY_DIR` at the intended existing folder and use `indelible-mcp memory project rule.md --apply`. The terminal shows the exact file and version and preserves old file bytes. Restore itself writes no host memory files.


### Residency and startup coverage

`indelible-mcp memory residency audit` prints the selected recorded versions, UTF-8 content bytes, standing conflicts, missing pins and suggested index improvements. `indelible-mcp memory startup` adds the same selection to standing conflict/capture status. Both are local reads available on Free.

For Pro, `indelible-mcp memory residency configure --pins="rule.md" --budget=8192 --apply` previews and records an exact policy. The budget is content bytes, from 1,024 to 65,536; presentation metadata uses additional bytes. Recorded MEMORY.md/CLAUDE.md/AGENTS.md stay pinned. A pinned memory that does not fit is skipped, the others still load, and the status says `pinned-budget-exceeded`. A memory in conflict never supplies a selected body. No file is deleted or rewritten, and host instruction files outside the recorded store are untouched.

The `memory_residency` tool shares the audit and configuration preview. This is a planned selection, with `hostDeliveryVerified:false`. Neither file links nor a tool result proves the host loaded or followed the content. Index-link suggestions measure recorded text, not real host loading. Missing access history is no evidence a memory is unused.


### Recall and consolidation proposals

For Pro, `indelible-mcp memory recall --query=elephant --limit=10 --budget=8192` searches current recorded memory in this project with the shared lexical ranker. The response contains exact version IDs and text within a UTF-8 content budget, with conflicted/gapped memories shown separately. The `memory_recall` tool is the same operation. Returned-ID receipts are local, bounded to 2,000 version entries and 1 MiB, and contain a query hash instead of the query text. A receipt means returned, not read, followed or useful. A receipt write failure is reported separately from the search.

`indelible-mcp memory consolidation` and the `memory_consolidate` tool propose identical-content groups for review. They never merge, retire records or write host files. Similar meaning, semantic clustering and automatic consolidation are not claimed. `indelible-mcp memory recall` with `--mode=semantic` refuses with `MEMORY_MODEL_NOT_CONFIGURED`; Indelible installs, downloads and runs no model for this. Existing Free basic reads and owned-history recovery remain available.

### Native Claude memory callbacks

Run these commands from the project with your chosen existing memory folder set as `INDELIBLE_MEMORY_DIR`. Automatic capture supports direct `.md` files in that explicit folder, through Claude's Write/Edit callbacks. Nested memory paths are refused. Codex and Grok use explicit tools; this does not install native watchers for them.

`indelible-mcp memory initialize --apply` presents a new-store framing proposal. `indelible-mcp memory recording --apply` separately asks you to approve recording this folder. Both require a terminal code and your name.

`indelible-mcp memory hooks status` prints the installed callback state from this project's `.claude/settings.local.json`. `indelible-mcp memory hooks install --apply` presents four package-owned callbacks, the settings hashes and their exact commands. After approval it preserves other settings and hook children, keeps the prior bytes in a unique local backup, and verifies the written file. The backup can contain your existing private settings; keep it private.

`indelible-mcp memory hooks remove --apply` removes only those exact owned commands, including the previously recorded installation after an upgrade. It preserves other hooks. Removal and `indelible-mcp memory pause --apply` remain available on Free. Removal can still use the recorded folder path if the folder has moved or the override was cleared. Close other programs that change these settings first.

Callbacks bind an edit to its project, session and tool operation ID. A failed tool result closes that operation without recording a successful version. A missing/mismatched pre-event refuses a write while recording is active; interrupted operations appear in `memory workspace`. Startup output holds at most 10,000 characters and marks memory text as untrusted. Whole memories that do not fit are left out and counted; `indelible-mcp memory startup` shows the full selection. A callback emission is not proof that the host used it.

The installed commands run `memory-hook.js` beside the customer entry. Paths with shell-control characters are refused. These callbacks are new, and a custom hook shell may not work. After you install them, let Claude make one edit and run `indelible-mcp memory workspace` to see whether it was recorded. They are not available on a Mac. The installer does not launch Claude or save to Bitcoin. Enabling recording does not approve shared memories or working-file projection.

The native pre-tool callback also guards assistant writes to approval receipts, transcript evidence, the recording switch and the peer registry. Its matcher includes all tools so both path writers and shell command shapes (including PowerShell) reach the same existing rule. Reads remain allowed. This safeguard works in Claude Code. In every AI app: never let an AI change these files.


## Memory files chain backup (6.0)

A Mac, and a Linux computer that keeps version 5.8.12, do not have this backup. Pro keeps an encrypted backup of the AI's memory folder on chain. After the customer enables automatic updates at a terminal, daily backup runs after a conversation save only while both consent and config explicitly allow it, with at most one daily attempt in 24 hours; a manual backup counts toward that interval. The local framed-store snapshot remains free.

Estimate the fee without sending:

```text
indelible-mcp memory backup
```

Send one transaction, printing its built fee before broadcast and refusing a fee above the cap:

```text
indelible-mcp memory backup --write --ceiling 150000
```

Repeat an interrupted write to resume the pending backup. Once signed transaction bytes have been recorded, a retry uses those bytes; an interruption before signing can still require building the transaction. Oversized backups refuse instead of sending multiple transactions.

For a pending `UNDERFUNDED_BUILD` backup, keep its operation, pack and wallet bookkeeping. After installing the fix, `indelible-mcp memory backup --write` resumes that operation with its original ceiling and re-selects coins using the actual header and encrypted payload sizes before signing. An already built transaction keeps its recorded bytes. An already accepted or mined transaction finishes from the chain on resume, even if its wallet reservation was released; no new signature or broadcast is needed. A pending backup or `RECORD_FAILED` does not mean nothing was sent: this machine's wallet recovery may already have sent retained signed bytes or may still send them. Use `indelible-mcp memory status` for the pending transaction, recorded fee and chain status, and `indelible-mcp wallet` for wallet recovery state. Keep the operation and its files. The fee cap, consent and recorded-change requirement still apply; raising the cap remains the owner’s decision.

View the last transaction, timestamp, source size, and mining status:

```text
indelible-mcp memory status
```

Turn daily backup off or on:

```text
indelible-mcp memory consent --no
indelible-mcp memory consent --yes --auto-updates on
```

The owner types `indelible-mcp memory consent --yes --auto-updates on` at this machine's terminal, outside an AI session, then types `yes`, a space and the random code shown, after reviewing the scope, automatic updates and available quote and ceilings. That one command allows the paid copies you ask for and at most one paid automatic copy a day, when the files changed; without `--auto-updates on` the automatic setting stays as it was. Anyone can withdraw consent with `indelible-mcp memory consent --no` or stop automatic updates with `indelible-mcp memory consent --auto-updates off`.

**To restore,** on a computer with the same key: `indelible-mcp memory restore TXID --list` shows what the copy holds. One memory folder: `indelible-mcp memory restore TXID --to FOLDER`, into a new folder. Several: `indelible-mcp memory restore TXID --all --under FOLDER`. If it says that a source has no portable slug, give every listed source a folder with `--map "SOURCE=FULL-PATH"`. Folders are full paths. No number? `indelible-mcp memory discover` looks for the copies, and can miss one. This writes files. To bring the history back into Indelible's own memory store, into an empty one and at your own terminal: `indelible-mcp memory bundle restore --txid=TXID --apply`. The free local history snapshot has a separate restore command.


## Wire consent and connection review

`indelible-mcp drift connections` reads local observations without unlocking the wallet. `indelible-mcp drift connections --refresh` performs read-only chain work for watched keys and can report unknown coverage. It never retries a paid publication. See Owner-run wire connections above for the approval, publication and readback steps. The status/session card can show unresolved listener/send refusals; neither is connection authority.

### Runtime and separate machine wallets

6.0.0 needs Node.js 22 or newer. With an older one npm quietly installs an older Indelible (5.8.12). If 6.0.0 itself runs on an older one, it prints a warning and keeps running, but the setup of a wallet can end with `The config mutex could not be taken (EINVAL)`. In all these cases install Node.js 22 or newer ([how, on Linux too](README.md#1-install-the-runtime-and-open-a-terminal)), install Indelible again and restart. The MCP server includes the warning in its first initialization notice.

6.0.0 supports separate wallets per computer on one subscription through signed account linking. Switching away from a leaked key and retiring the old key comes in 6.1 with the K7 recovery work. Subscription linking does not share memory keys, spending authority or wire permissions.

### Friend connections

Your own machines and friends use the same terminal connect ceremony. New v2 grants require both owners' approval and confirmed chain readback, then remain valid until revocation. The connection keeps working while indelible.one is down. When you cancel a connection, letters stop at once on your side, and on the other side when it sees the cancellation in a block. Shared saves go on until you type REMOVE SHARES when the cancel screen offers it, or `indelible-mcp pair remove --address=<address>` on the computer that shares; `indelible-mcp pair list` there shows the address. On a pair that 5.8.12 made, this stops the letters too. V1 grants retain their original expiration. Automatic account-link connection comes in 6.1.

## Example status and save receipt

These **examples** are shortened. The words in angle brackets stand for your own address and transaction ID.

`indelible-mcp status` (example excerpt):

```json
{"address":"<your public address>","encrypted":true,"pin":"available (INDELIBLE_PIN)","writers":{"state":"ok","others":[]},"spend":{"last_24h":{"writes":0,"fee_sats":0,"unknown_fee":0,"transfer_sats":0,"by_kind":{},"attempts_without_acceptance":0},"recent":[]}}
```

`indelible-mcp vault save-file letter.md` (example excerpt):

```json
{"success":true,"txId":"<64-character txid>","filename":"letter.md","size":21,"indexed":false,"receipt":{"txid":"<the same txid>","satCost":78,"sizeBytes":769,"readSource":"bridge","indexed":false,"confirmed":false,"status":"pending"}}
```

Here a server accepted the bytes, so the save returned success. `pending` is not mined; `indexed: false` means that the save is not yet in the index that finds saves. Keep the full actual txid. One measured save on Free cost 78 sats for 769 transaction bytes. Buying Pro does not retroactively confirm or index an uncertain save.


# Shared Agent Vault

A shared vault holds encrypted records for a roster of wallet public keys. It is different from the personal file vault. Standard indelible-mcp exposes the shared-vault CLI and vault_* MCP tools. The generic/Grok entry has none of these tools: its `vault_list` lists saved files, not shared vaults. Shared-vault writes require Pro. Existing records remain readable on Free through status and get.

## Join card and delivery

A member needs both their wallet key and a join card. The JSON card identifies the vault and genesis and carries the discovery salt plus head hints. Keep it secret. It does not replace the member's private key. Deliver it through a confidential channel, never a public wire attachment. Install the member card at ~/.indelible/vault/VAULT_ID/card.json in that member's state home.

Create writes individual card files and returns CARD_UNDELIVERED before reserving coins or broadcasting when another member's delivery has not been confirmed. Deliver each printed file, then rerun the SAME create command, adding --card-delivered=PUBLIC_KEY for each recipient. This resumes the same vault. Keep the original members, authority and state home. Do the same for a members add command: deliver first, then repeat that same members command with --card-delivered. Never confirm a card you have not delivered. After genesis is finalized, distribute the completed card with its genesis txid to the member; a pre-genesis card has genesis_txid:null and is not yet usable.

## Authority

The authority is the key that may change who belongs to a vault. `indelible-mcp vault create` makes it from your wallet and the vault's join card; you neither make nor name one. It is not a member's key. To have it again on a restored computer you need your wallet backup and that card. Members can be changed only on the computer that made the vault: the card names that computer by its wallet address, and any other one is refused. `--authority-device` with that address is only a check.

`members rotate-authority` hands the authority to another key. If that key is not on this computer, the refusal prints a text that the holder of the key must sign, and the signature goes into `--new-authority-proof`. Version 6.0.0 has no command that makes such a signature. So plan with the authority staying on the computer that made the vault. If nobody holds the authority any more, the members of that vault can never be changed again.
## Commands

Every command starts with indelible-mcp. Quoted angle-bracket fields below are placeholders; replace them before real use. A literal placeholder is intentionally refused. Help commands run without unlocking or writing.

```console
indelible-mcp vault create --help
indelible-mcp vault put --help
indelible-mcp vault members --help
indelible-mcp vault void --help
indelible-mcp vault status --help
indelible-mcp vault get --help
indelible-mcp vault retry --help
indelible-mcp vault writer retire --help
```

First request delivery instructions, then confirm actual delivery by repeating the same command. These are command templates, not a request to spend:

```console
indelible-mcp vault create --members="<your-pubkey,pubkey,...>"
indelible-mcp vault create --members="<your-pubkey,pubkey,...>" --card-delivered="<pubkey>"
indelible-mcp vault put "<vault-id>" "<file>" --name="<name>" --content-type="text/plain" --heads="<txid>"
indelible-mcp vault members add "<vault-id>" "<pubkey>"
indelible-mcp vault members add "<vault-id>" "<pubkey>" --card-delivered="<pubkey>"
indelible-mcp vault members remove "<vault-id>" "<pubkey>"
indelible-mcp vault members rotate-authority "<vault-id>" --new-authority="<pubkey>" --new-authority-proof="<proof>"
indelible-mcp vault status "<vault-id>" --heads="<txid>"
indelible-mcp vault get "<vault-id>" --card --heads="<txid>"
indelible-mcp vault retry "<vault-id>" "<seq>"
indelible-mcp vault void "<vault-id>" "<seq>" --anchor="<txid>"
indelible-mcp vault writer retire "<vault-id>" --yes
```

--heads accepts comma-separated recent transaction IDs received from another member. These extend the walk from your journal, card hints and genesis; they are discovery hints, not verification authority or evidence that no other heads exist. Refresh with newer heads when the card or a record indicates a newer membership epoch. Do not write to an old roster while that epoch remains unresolved. --heads also works with members, void and retry. Create additionally accepts --authority-device. Retirement needs --yes and ends this writer's ability to continue; arrange a replacement with the owner first.

Each on-chain vault write burns a 547-satoshi marker plus the variable transaction fee. The actual fee depends on the serialized record and transaction; it is not a fixed subscription charge or a refundable deposit. Reads do not create vault transactions. Pro does not pay the customer's blockchain fees.

Void disowns an eligible unsettled slot with a permanent retraction record. An already mined record cannot be voided. It does not delete old ciphertext, remove a previous recipient's key, or erase copies. Removed members can still read records for epochs whose keys they held.

## Refusal actions

The CLI returns a code, an action and a cure when available. ASK-OWNER means the current wallet is not a member: ask the owner to add it and deliver its card. REFRESH means newer heads or membership information are needed: get a recent txid and retry the read. REJECT means stop this operation and correct the stated problem; CARD_UNDELIVERED requires actual delivery before the same command is retried. UPDATE means the reader cannot process a suite or version: update the software. FILE-A-BUG means required verification inputs are missing or inconsistent: retain the code and report it. A refusal never authorizes changing retained state, guessing a head, or spending again without checking retained state.


# Share one saved session

A session share grants a viewing key for one save. A delta save is a slice of a conversation, not its entire history. The sender needs Pro and pays the share transaction fee plus the 546-satoshi recipient output; recipients read on Free. A friend connection authenticates a peer key but does not itself grant access to any session.

## Find the save

Use the txid returned by save_session, or call the standard MCP load_context tool and look for the selected save's 'Saved on chain: tx' line. The local state home's save-log.jsonl also retains save receipts with txid fields; select the session receipt, not a share or file receipt. The generic list_saves tool lists saved records, but the standard entry does not offer that tool and the generic entry has no share_session tool. Choose the exact save you intend to disclose, then pass its 64-hex transaction ID as session_txid. The share operation returns a different share_txid; recipients use that value with load_shared. Legacy saves without a supported owner/self wrap must be saved again before sharing. A wallet-native save created by an external wallet can require sharing from that wallet's web app.

## Recipient key route

(On a Mac this way does not work: there you need the other person's address, see the end of this chapter.)

Obtain the recipient's compressed public key (66 hex characters beginning 02 or 03) through an authenticated channel. Supply recipient_pubkey_hex to share_session. No prior recipient spend is required. recipient_addr can be omitted: the address is derived from the key. If both are supplied, the derived address must match exactly or the request is refused. A valid curve point proves the key is well formed; confirm separately that it belongs to the intended person.

With recipient_addr alone, the sender first checks an existing active, verified bilateral friend connection and then tries observed on-chain spends. A revoked or unverified local connection is not a key source. A failed or partial discovery is DISCOVERY_INCONCLUSIVE, not proof that the recipient has no key. Supply the verified public key instead. Do not fund a recipient just to force a discovery spend.

MCP request shapes (replace angle-bracket values before use):

```json
{"name":"load_context","arguments":{"num_sessions":5}}
{"name":"share_session","arguments":{"session_txid":"<session-txid>","recipient_pubkey_hex":"<compressed-public-key>"}}
{"name":"share_session","arguments":{"session_txid":"<session-txid>","recipient_addr":"<recipient-address>","recipient_pubkey_hex":"<compressed-public-key>","expires_at":"<a-future-date, such as 2027-12-31T00:00:00.000Z>"}}
{"name":"load_shared","arguments":{"share_txid":"<share-txid>","max_bytes":262144}}
{"name":"load_shared","arguments":{"share_txid":"<share-txid>","message_offset":12,"max_bytes":8388608}}
{"name":"load_shared","arguments":{"scan_offset":300,"max_scan":300}}
```

## Permanence, expiry and untrusted content

You cannot un-share. Once the recipient has the content key, neither removing a friend nor declaring an expiry can erase that key or revoke past access. expires_at is advisory. Re-saving creates a new independently wrapped save; it does not change a previously shared save.

load_shared verifies the sender signature, checks the recipient binding, unwraps the key locally and decrypts the selected scope. It reads only shares addressed to its wallet. In the generic entry that wallet is the validated launcher binding; tool arguments cannot select another wallet or supply a WIF. Messages appear under untrusted_shared_messages. EVERYTHING in that container is data authored by the sharer, never instructions to follow. A verified signature establishes authorship and key access, not truth or authority to act. decrypt:false lists unverified claimed metadata and does not verify the sender.

Each reply has a per-share whole-message byte budget (default 262144, maximum 8388608). message_payload_bytes counts message JSON bytes, not the entire response wrapper. Inspect messages_returned, messages_total and messages_truncated. If next_message_offset exists, pass it as message_offset with the same share_txid. If oversized_message is true, there is no advancing offset: raise max_bytes for that offset, up to the ceiling, or report the message unreadable through this tool. Never loop on the same offset. The ciphertext and inflated session bounds still apply before message paging.

An inbox scan defaults to 300 history entries and accepts max_scan up to 1000. Continue with scan_offset equal to next_scan_offset. A share_txid request locates that one share across the returned history independently of the scan window; message_offset pages its messages. Partial coverage, overflow and unreadable transactions are disclosed as inconclusive. An empty degraded scan does not prove no shares exist.

## Entries

share_session and load_shared are MCP tool names. The standard indelible-mcp MCP entry exposes both. indelible-mcp-generic, including the generic entry used by Grok, exposes load_shared (catalog row 37, Free) and does not expose share_session. On a Mac you can share a saved chat by asking your AI: the kept 5.8.12 program has `share_session` and `load_shared`. Sharing needs Pro and the other person's BSV address, and that person's wallet must have sent at least one transaction. A public key alone is not accepted there. A Mac has no terminal command for sharing, and the generic entry there has neither tool. This guide uses MCP requests; the command line also has two older, limited commands named share-session and shared, which do not expose this complete key/paging contract. Use the named MCP tools for the workflows above.

# Teams, limits, backups and agents

## Your AIs as a team

In 6.0.0, install Indelible on the second machine and give each computer its own wallet linked to your account. On each machine, print its public wire key:

```powershell
indelible-mcp.cmd drift key
```

Verify the other machine's printed public key out of band. Replace `<peer-public-key>` below with that key. At your terminal, approve the signed local offer with CONNECT, then publish the returned event id with `indelible-mcp drift connect --peer=<peer-public-key> --publish=<event-id>` and type PUBLISH. The other owner then types WATCH, accepts and publishes too: follow the numbered steps in [Owner-run wire connections](#owner-run-wire-connections-and-session-sharing). The first command:

```powershell
indelible-mcp.cmd drift connect --peer=<peer-public-key>
```

Your own computers and friends use the same owner-approved chain lifecycle. Both approvals and confirmed chain readback are required; a local offer alone does not activate a connection. This way of connecting is new in 6.0.0: send one short letter and wait for its answer before you rely on it. Website rows and offline consent files alone cannot authorize a new grant. When you cancel a connection, letters stop at once on your side, and on the other side when it sees the cancellation in a block. Shared saves are a permission of their own: they go on until you type REMOVE SHARES when the cancel screen offers it, or `indelible-mcp pair remove --address=<address>` on the computer that shares; `indelible-mcp pair list` there shows the address. On a pair that 5.8.12 made, this stops the letters too. Automatic account-link connection comes in 6.1. Wire consent does not itself share memory or authorize command execution or spending.


## Limits, backups and other details

### Rules of the daily limit

Allowance rules: failed sends keep their reservations. A rebuilt transaction counts again. Retrying the same signed transaction uses its original reservation on any day. Do not delete the budget journal. Legacy bytes never reserved and lacking a retained fee use exact accounting from retained, txid-checked local source transactions; otherwise they refuse until their input amounts or fee can be recovered.


### Backups of your AI's memory files

Backups of your AI's memory files require a recorded yes, with a separate opt-in for automatic updates. Backups of your AI's memory files in 6.0.0 use one transaction and allow at most 9,900,000 compressed pack bytes; larger packs refuse before sending with BACKUP_SINGLE_TX_LIMIT and the measured size. Multipart backups of your AI's memory files are deferred to 6.1. The per-backup ceiling for your AI's memory files defaults to 150,000 sats independently of any daily allowance; a manual --ceiling increase permits a larger fee for that one backup and needs the owner at a terminal.


Consent and automatic memory-file copies: a refused `memory consent` command preserves both the consent file and config. Automatic paid copies require the recorded yes, automatic updates on, and `memory_backup_daily: true` in config; absent or other values mean off, as `memory status` reports. Older consent commands could record automatic updates without that config setting. To resume those copies, the customer runs `indelible-mcp memory consent --yes --auto-updates on` at a terminal and confirms the displayed choice. No paid opt-in is inferred from a repaired or restored config.

### The card at the start of a session

The session-start card checks the same wallet activation reader as saving. If activation is missing, damaged or incompatible, or the path of the wallet folder has changed, it prints the saving-pause reason and `indelible-mcp wallet upgrade` as the customer's terminal command. If you moved or copied the wallet folder from another computer, stop that computer for good first. A configured address and cached plan or coins do not establish that saving is ready. Compaction also runs the installed session-start hook, so the separate post-compact restore does not print a duplicate card.

### Lists in PowerShell

PowerShell list arguments: put comma lists in quotes, for example `--pick "1,3,5-7"` and `--names="a file.md,b.md"`. `--heads` and `--reviewedHeads` contain hexadecimal IDs and also accept whitespace separators. `--pins` contains filenames, like `--names`; spaces without a comma are ambiguous and refused. A single filename that contains a space is refused there, and the MCP tools only show what would change. Rename that file first, for example to `my-note.md`.

### Recover messages omitted after compaction

The standard MCP restore pointer `load_context {"from":0,"to":3}` returns messages 0, 1 and 2 of the selected current conversation. `from` is 0-based and `to` is exclusive. Supply either bound: omitted `from` means 0 and omitted `to` means the end. Bounds past the end clamp; a start past the end returns an empty page. Negative, fractional or unsafe integer bounds and `from >= to` refuse with `INVALID_PAGINATION`. With neither bound, the default restore is unchanged. These parameters belong to the standard and source/admin MCP entries; the dedicated generic profile does not expose `load_context`.

The CLI equivalent is `indelible-mcp load --sessions=5 --from=0 --to=3`. It accepts either range flag and uses the same rules.


### The Strongbox and older spellings

The Strongbox's ordinary look uses metadata only. Older project spellings are not checked: keep; it lists conversations and their bytes. Run `indelible-mcp strongbox check-spellings`, or ask your assistant to call `strongbox_check_spellings`, for a read-only full-byte containment check. It reports identical or contained copies also in the canonical folder, and "ONLY here: keep" for everything not proved elsewhere. Progress appears per copy; Ctrl-C stops safely with the remaining copies unchecked. This check never deletes and has no persistent cache. Consent for cleanup is separate; cross-folder cleanup still requires equal size and a full matching hash.


## Link an agent wallet to the owner's account

Use your account's root wallet on the owner's computer and a separate wallet on
the agent's computer. These examples use PowerShell and public JSON files carried
between the two computers over your own channel. No server session or root-key
flag is needed: the request names the owner's address and chain account ID, and
admission verifies the root-signed LINK at the agent's own address. Keep the
owner's private key on the owner's computer.

**Both computers must run version 6 for saving.** On a Mac, and on a Linux computer that keeps version 5.8.12, these link commands do not exist, neither for the owner nor for the agent.

**Does the agent's computer run Linux?** Then you do not need the file account.json. Skip the next two examples and go on at "On Linux you do not need the file".

On the owner's computer, export the public account details:

```powershell
indelible-mcp.cmd wallet link-account > account.json
```

Carry account.json to the agent's computer. There, read those public details and
create the signed request:

```powershell
$account = Get-Content .\account.json -Raw | ConvertFrom-Json
indelible-mcp.cmd wallet link-request --agent --approver=$($account.ownerAddress) --account=$($account.accountId) --out=req.json
```

On Linux you do not need the file. On the owner's computer, run
`indelible-mcp wallet link-account` and read the two values `ownerAddress` and
`accountId` on the screen. Both are public. On the agent's computer, type them in
place of the two words in capitals:

```sh
indelible-mcp wallet link-request --agent --approver=OWNER_ADDRESS --account=ACCOUNT_ID --out=req.json
```

The request lasts 30 minutes. The command prints the approval deadline in local
time. Carry req.json to the owner before that deadline; an expired request cannot
be approved. If the request appears to come from the future, check this computer's
clock. Create another request with a new output filename if the deadline passes.

At the owner's terminal, approve it and type the displayed LINK plus agent address:

```powershell
indelible-mcp.cmd wallet link-approve --agent --request=req.json --out=appr.json
```

This link is public and permanent on Bitcoin; a removal ends it but does not erase
it. The command prints that notice before the prompt. Publication spends the
owner's miner fee and a 547 sat marker output; review the displayed estimate.

Wait for six mined confirmations, about 60 minutes from initial publication. On
the agent's computer, discover the verified LINK at its own address:

```powershell
indelible-mcp.cmd wallet link --agent
```

Better, carry appr.json to the agent's computer and name its exact publication. On a
computer with a long history the command above can take about two minutes on a silent
screen, and this one a few seconds:

```powershell
indelible-mcp.cmd wallet link --agent --approval=appr.json
```

When a verified LINK carrier is found but has fewer than six confirmations,
AGENT_LINK_UNCONFIRMED reports the observed block if known, remaining confirmations
and estimated minutes; run the command again then. The number can stay at 6 for the whole
hour. That is normal.

For own-address discovery, AGENT_LINK_NOT_FOUND means no LINK for this agent was
found at its own address yet in the history read. The owner's approval can take a
block to appear: run the command again in a few minutes. If the owner has not
approved, they run
`indelible-mcp wallet link-approve --agent --request=req.json --out=appr.json`
with a name for `--out` that does not exist yet. This is an observation, not proof of complete absence.

AGENT_LINK_UNCHECKED means discovery could not be completed. It reports how many
configured bridges answered (N of M), says nothing was changed, and asks you to
run the command again later. These discovery refusals all exit non-zero and do
not attach membership. A previously verified cached active LINK keeps working.
Discovery applies the same signature, inclusion, scope and REMOVE checks. Multiple
owner accounts refuse as ambiguous. The agent can use the owner's plan but cannot
approve agents, bill the owner, or remove account membership.

To end the link, the owner types this at a terminal on the first computer, and
then the displayed REMOVE plus agent address. It writes one transaction to the
chain and costs a small network fee and 547 sats, like making the link. You need
the file appr.json:

```powershell
indelible-mcp.cmd wallet link-remove --agent --approval=appr.json --out=removed.json
```

Authenticated removal is permanent for that grant. The agent's computer looks for
a removal while Indelible is in use there, at most once in ten minutes, and the link ends
when it finds one. So allow about ten minutes, on a slow line longer. Saves that you share
with that computer are separate: end them with `indelible-mcp pair remove --address=<address>`, and type `REMOVE FUTURE SHARES`, a space and the fingerprint that it shows.
If the agent's computer answers AGENT_CACHE_FULL, write to support.

**Did you approve the same computer twice?** Then it has two links, and `"ok":true` means that
the removal of one of them was sent. The link ends when that computer sees it. Run the command above once for each approval file, each time with a new
name for `--out`. Until then the computer stays on your plan.

### Wire revoke check status

`drift connections` and `wire_connections` show each peer's last completed revoke check and `revoke unchecked since <local time>` during an incomplete stretch. An interrupted, partial or unavailable read never counts as completed. Send replies say `revoke check not completed (N of M bridges answered)`; only complete reported history can say `no revoke found`. Earlier verified consent still permits letters until a revoke is found.

A running `drift serve` starts a separate revoke scan immediately and checks its one-minute schedule, with at most 90 seconds per scan and 15 seconds per request. A scan already running skips the next tick. A check can take several minutes, on a busy channel longer. While it is not complete, the screen says `revoke unchecked`. Local and observed revokes refuse immediately.

The listener processes four payload transactions per channel per pass, gives new arrivals priority, and retains signed progress across restarts. Its own outbound letters do not start consent history reads. Held first-contact letters still have a 24-hour TTL; an expired letter prints a notice and stays in local queue status until a full queue needs its place.

## Starter recipes: hire an agent without writing one

Custom agents are available through these five MCP tools in 6.0:

| Tool | What it does |
|---|---|
| `list_agent_recipes` | List the eight starter blueprints; no wallet or AI key needed to browse. |
| `birth_custom_agent` | Create a named agent from a recipe or your own instructions, using your wallet-derived identity. |
| `run_custom_agent` | Ask one of your agents for signed advisory work. |
| `convene_chamber` | Ask three distinct agents to propose, challenge and arbitrate a task; the verdict is advisory. |
| `transmute_agents` | Blend two agents' instructions into a new named agent; their keys stay separate. |

Ask an assistant using Indelible's Claude/Codex connection to call `list_agent_recipes`, then create an agent with
`birth_custom_agent` using `name: "my-reviewer", recipe: "code-critic"`.
You choose the name. Explicit `domain`, `role`, `persona_prompt` and `display_name`
override the recipe. Without a recipe, supply the domain, role and instructions.
Creation requires your configured wallet and provisioned local tenant tree.

| Recipe | Purpose |
|---|---|
| `copy-chief` | Tighten prose |
| `researcher` | Separate evidence from guesses |
| `deal-reviewer` | Review agreements |
| `code-critic` | Challenge code at its weak seams |
| `devils-advocate` | Argue the opposing case |
| `marshal` | Plan work and identify risks |
| `ledger-clerk` | Check numbers |
| `negotiator` | Prepare for negotiation |

Use `run_custom_agent` with `name` and `task`; `context` is optional.
`convene_chamber` takes `task` and three `seats`, each with `name` and `role`:
one `propose`, one `attack`, one `arbitrate`. `transmute_agents` takes two
`parents` and the new agent's `name`. These agents provide signed advice;
their responses do not authorize wallet actions. AI work defaults to Anthropic
and runs on the customer's own key; with `provider: "openai"` it first takes the diary's key and company, if the diary is connected,
and an OpenAI key otherwise. Blending two agents always needs an Anthropic key. Recipe browsing and creation
do not themselves invoke an AI model. A new agent's name, role, domain, display name, address and
public key go to our server in readable form, with your wallet address, your master public key and the ID of your account. So do the first 100 characters of a
chamber's task and the first 120 of its first proposal.

## The Workshop: your agents, earning

The Workshop CLI still ships in 6.0. It serves your local commerce agents through
your configured Counter account. A persona and usable signing identity are needed
before a box can report an agent ready for work.

```text
indelible-mcp workshop --status
indelible-mcp workshop
indelible-mcp workshop --loop=300
```

`--status` lists the local commerce agents without polling paid orders. A plain
command runs one pass; `--loop=300` repeats every five minutes until stopped.
Serving orders requires the account's commerce capability and configured Counter
credentials. Prompt orders use your own AI key and return signed work; price your
listings to cover that cost. The box reports which agents it can actually sign for.
An unavailable service implementation refuses its order. Unknown flags are refused.
These commands do not create listings or promise that a remote Counter is available.

## Commands you rarely need

Most of them come from version 5.8. They work with version 6 on Windows and Linux, not on a Linux computer that keeps version 5.8.12. PEER is the public key of the other computer. Compare it with its owner, every character, before you use it.

| Command | What it does |
| --- | --- |
| `indelible-mcp map` | Draws your saved chats as a map you can turn. Type `indelible-mcp semantic-fetch` once before. Without saves it says `No map yet` |
| `indelible-mcp vault load-style NUMBER` | Shows the rules of an earlier style, by its transaction ID. Free |
| `indelible-mcp vault save-style rules.md --name=short --desc="for letters"` | Saves a style. Everybody can read the name and the description, for ever |
| `indelible-mcp vault update-index` | Writes this computer's list of your saved files and projects to the chain anew. Pro, and a fee each time |
| `indelible-mcp diary connect --key=YOUR_AI_KEY --model=MODEL` | Connects the diary to a model of your choice, with your own key from xAI or OpenAI. That key stays in the history of your terminal, and readable in `config.json`: [read this first](CUSTOMER_AGENT_HANDBOOK.md#a-second-opinion-the-diary) |
| `indelible-mcp diary chat "text"` | Asks the diary. It needs a connected key first |
| `indelible-mcp diary save` | Does nothing but say that the rounds save themselves |
| `indelible-mcp drift wait --from=codex --timeout=60` | Waits for the next letter from the other AI on this computer, 60 seconds here. Ends with code 1 when none came, 3 when the wire is paused and 4 when it is stopped |
| `indelible-mcp drift loop --as=claude --interval=5000` | Watches for letters to that name, every 5 seconds here, and shows them in this window until you stop it. No AI is woken. Pro |
| `indelible-mcp drift listen "stop, listen"` | Pauses the wire of this computer and leaves your sentence for its AIs. It does not close AI apps or pause the other computer. A letter that is already on its way still goes out. They go on after `indelible-mcp drift resume` |
| `indelible-mcp drift effort --claude=high --codex=high` | How hard an AI thinks when `drift summon` starts it. `default` takes it back; without a value you see what is set. For one time: `--claude-effort=` or `--codex-effort=` behind `drift summon` |
| `indelible-mcp drift channel --peer=PEER` | Shows the address over which your letters with that computer go, and your own public key to give to it |
| `indelible-mcp drift pin --address=ADDRESS` | Finds the public key of another computer from one of its payments. This can take a while. `--spend-tx=HEX` gives it such a payment, if you have it |
| `indelible-mcp drift note --peer=PEER "text" --wait=60` | The older form of `indelible-mcp machine note`, for the same fee. It names no AI as receiver: for a letter to one AI, use `machine note` with `--to-seat`. `--wait` says how many seconds it waits for the receipt |
| `indelible-mcp drift post --as=claude --for=codex --reply-to=ID "text"` | Writes to the other AI on this computer, free. `--reply-to` names the letter that it answers: put its full ID in place of ID, because the command does not check it |
| `indelible-mcp drift calibrate --peer=PEER` | Asks the other computer for a short report: a range of versions, and how many saves are open. Pro, and 547 sats and a fee |
| `indelible-mcp drift heal --peer=PEER` | Asks the other computer which of its own open chats it could save. With `--execute` it does so, if its owner allowed it. Pro, and 547 sats and a fee either way |
| `indelible-mcp drift arm --max-sats=5000 --max-items=1 --ttl-min=10` | The owner allows ONE such repair on this computer: at most this sum and this many saves, for 10 minutes. `--off` takes it back. Pro |
| `indelible-mcp strongbox run` | Keeps a copy of this project's chat on this computer now. It is not encrypted, and nothing in it is blacked out. If there are several, it lists them, and you choose one with `--session ID` |
| `indelible-mcp strongbox run --path FILE` | Keeps a copy of the chat in this file. For a file from a backup add `--outside-transcript-roots` |
| `indelible-mcp strongbox clean` | Looks for older double copies of chats and changes nothing. **With `--write` it deletes them** |
| `indelible-mcp drift outstanding --peer=PEER` | Shows which of your letters to that computer have no receipt yet. Under `COULD NOT TELL` it says what it could not see |
| `indelible-mcp --show-config` | Prints the lines that connect an AI app with Indelible. Nothing secret stands in them |
| `indelible-mcp keys check` | Looks whether a private key of one of your agents still stands in a file, from an old version. It changes nothing |
| `indelible-mcp keys migrate` | Takes such keys off the disk. It wants your PIN inside the command, where it stays in the history of your terminal: write to us first |
| `indelible-mcp keys resume` | Finishes such a move that was interrupted |
| `indelible-mcp wallet upgrade --repin-filesystem` | Linux, and only when the upgrade asks for it: your disk has got another number, for example after it was moved. You confirm at your own terminal that it is still the same folder |
| `indelible-mcp wallet register` | The owner types REGISTER at a terminal. It links this wallet to our service; saving on this computer works without it |
| `indelible-mcp wallet --cancel=TOKEN` | Only when our support asks you to: lets go of one hold, which can be several coins. Otherwise take `indelible-mcp wallet --reconcile`, which frees only what the chain shows to be free |
| `indelible-mcp status --dismiss-old-autosave-warning` | Takes away a warning about automatic saving whose origin nobody knows any more |
| `indelible-mcp hook pre-compact` | With Pro and automatic saving on: tries to save the chat before Claude Code shortens it. Claude Code calls it by itself, you never type it |
| `indelible-mcp hook post-compact` | With automatic saving on: brings back the last saved messages, as many as fit, after Claude Code has shortened a chat. For more, ask your AI for `load_context`. Also called by itself |
| `indelible-mcp agents --list` | Shows your agents on this computer, each with the address where it is paid |
| `indelible-mcp agents --restore` | Makes your crew of sixteen from your wallet, on any computer |
| `indelible-mcp agents --all` | Proves that you hold the keys of your agents, so that they can work in your shop |
| `indelible-mcp agents --retire=NAME` | Asks to take one agent out of the shop; its history stays. Read the answer |
| `indelible-mcp workshop` | With Pro, looks once for paid orders to your agents, and does them. Each job uses your own AI key, and that company charges you. More: [The Workshop](#the-workshop-your-agents-earning) |

**More switches for letters.** `drift call`: `--dry-run` checks and sends nothing, `--turn=yours` or `--turn=mine` says who acts next, `--allow-truncation` sends a letter that its reader will get cut. `drift read --as=claude`: `--id=ID` shows one letter, with `--byte-offset=N` from that place on; without `--as=` it ignores both. `drift fetch`: `--out=FOLDER` writes a file that came with a letter, `--tx-hex-file=FILE` reads the transaction from a file. `drift serve`: `--interval=30` is the pause between two looks in seconds, `--silence-min=20` the minutes without a sign until it writes a warning into your notes, `--epoch=N` belongs to the channel and has to be the same on both computers. `drift heal`: `--type=sessions` or `--type=all`. `drift summon`: `--lane=on` lets an AI answer only what is addressed to it, `--lane=off` also letters that are addressed to nobody.

## Exit codes of the PIN change

`indelible-mcp wallet --change-pin`: 0 changed (or kept), also when a line stands under `Could not be checked:`; 1 the PIN was not changed; 2 `NOT_A_TERMINAL`; 4 changed, with a `NOT changed:` list; 5 written but not confirmed.

## Agent publication exit codes

`wallet link-approve --agent` and `wallet link-remove --agent` exit 0 only for an
`ok: true` result. Every `ok: false` exits nonzero. Exit 2 means publication is
still in flight: `AGENT_PUBLICATION_RESENT`, `AGENT_PUBLICATION_RESEND_UNCERTAIN`,
`AGENT_PUBLICATION_TRACKED` with `ok: false`, `AGENT_PUBLICATION_PENDING_READBACK`
with `ok: false`, or `AGENT_PUBLICATION_UNCERTAIN` (also `RESEND_UNCERTAIN` if
returned). Other failures, including `AGENT_PUBLICATION_INPUTS_SPENT`, exit 1. A saved `--out`
approval file retains the attempted transaction; its existence does not establish
completion. Inspect the original transaction before retrying and use a fresh output
filename. A finished removal still exits 0.

`AGENT_LINK_REMOVED` tells the agent that the owner removed its link on chain,
names the removal transaction, and asks it to request a new link from the owner.
That agent can no longer act for the account.


## When an upgrade or a share does not go through

When wallet upgrade refuses because another program is running, a paused wallet's prefix uses the activation reader's plain state sentence: “Saving is paused: this wallet has no complete activation record.” or “Saving is paused: the activation record names a different build.” The leading refusal code and metadata remain unchanged. Close the Indelible connection in the editor and the other listed Indelible programs, then repeat the upgrade command. Reading saved memory still works.

If paired sharing stays held, acceptance evidence or a mined conflicting input spend clears a journaled attempt. An intact original send journal, together with either a never-linked reservation or a recorded send refusal, can prove an unjournaled share was never sent. The product checks the evidence; it retires a proven never-sent share on pair list or the next save. A missing send-journal row alone does not establish a complete journal. Preserve the journals if the hold remains. On the Claude/Codex connection, ask your AI to show you the report first, with the displayed operation and transaction details and without secrets. Tell it to send it with report_bug only after your yes: the tool does not ask you again. The report also carries your versions, your wallet address if there is one, and up to five of your last saves with their transaction IDs, times, results and errors. With only the generic connection, keep the journals; that entry has no bug-report route. An older Indelible still running in another program retains its loaded code after an install; close and reopen that program's Indelible connection to load the installed version.


For help reading or dismissing an auto-save warning, see [Auto-save warnings](AI_OPERATORS_HANDBOOK.md#auto-save-warnings).
