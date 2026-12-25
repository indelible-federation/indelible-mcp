# Newcomer FAQ

These answers describe version 6.0.0. Start with [the README](README.md); its version check identifies what is installed. Feature status and plan limits are in the [customer handbook](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees).

### 1. What is Indelible?

Indelible saves AI conversations, notes and chosen files outside one chat window. Private saves are encrypted for your wallet and stored on Bitcoin SV (BSV). Your AI can request saved context later. This does not prove that every AI app automatically receives or follows restored context.

### 2. Does it cost money?

Free is $0/month and Pro is $25/month on the [pricing page](https://indelible.one/pricing). Every plan pays blockchain fees. AI-provider charges are separate. Question 12 says what each plan includes.

### 3. What is BSV, and how do I get it?

BSV is Bitcoin SV, the coin used to pay blockchain fees. First complete the owner setup and written key backup in Q8; do not fund a wallet you cannot recover. The public receiving address is derived from the imported private key and first appears in setup's result; `indelible-mcp status` repeats it as `address`. Compare the full address with your own wallet/export record, not a number supplied in chat. Never send coins to a WIF.

For an initial short-file trial, **10,000 satoshis (0.0001 BSV)** is a modest budget, not a required deposit or a promise of a save count. It is meant for a first trial with automatic saving off. With Pro, automatic saving is on until you type `indelible-mcp autosave off` (on a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch). For automatic saving send about 100,000 sats (0.001 BSV): [question 13](#13-what-does-a-save-cost) says what that is in money and how long it lasts. Use an outside wallet or exchange with Bitcoin SV withdrawals; check its minimum before proceeding. **Do not send more than you need: Indelible has no command to send coins back out.** If you hold the key, your own wallet software can move the coins; these guides have no steps for that. BTC and BCH are different networks. Wait for one mined confirmation of the funding transaction before the first save; use Q14's lookup with that transaction ID.

On Windows and Linux, this command shows the coins our bridges see in your wallet. It changes nothing:

```powershell
indelible-mcp team status
```

Expected shape: `wallet.totalSats` is the observed remaining amount in sats (for example 10000), with `wallet.state`, `answered`, `attempted`, `disagreement` and `degraded`. `state: "low"` is normal for this small trial budget. An unknown result or missing `totalSats` is not a zero balance; conflicting/degraded answers need investigation. This is a conservative bridge view, not a guarantee that every coin is confirmed or spendable. The preserved macOS entry does not provide this balance command; inspect the public address in your external BSV wallet/explorer instead. `status.spend` is past spending, not balance. Hosted Grok-only readers without a terminal on that computer must stop before PIN entry or funding (Q7).

### 4. Is my data private?

Ordinary private file saves encrypt content for the saving wallet’s key. A different wallet cannot decrypt those files merely because it shares your subscription. Explicit sharing grants selected decryption access to authorized recipients. Blockchain transactions and their public metadata remain visible; encryption does not hide network traffic or delete a transaction. When you save a file, its name, folder, size and a fingerprint (hash) of its content reach our server in readable form, so that the website can list it. When you save a project, its name, the number of its files and its size do. The content itself stays encrypted. Your goals, and the notes your AI keeps about its mood and its current work, also reach our server in readable form, so that the website can show them. For each saved conversation our servers get the time, the number of messages and the name of the AI app. That list is not private. On the blockchain, the name and description of a style and the size and fingerprint of each saved file stay readable for everybody, for ever. Public publication is a separate owner-approved feature. See [storage and sharing](CUSTOMER_AGENT_HANDBOOK.md#four-different-kinds-of-storage).

### 5. Can I delete something once saved?

A confirmed blockchain transaction cannot be erased. VOID is a protocol retraction/recovery action, and revoking a connection does not recall an old delivered decryption key. Local copies are separate from chain records. These docs do not promise a one-click deletion action for every local copy or website view.

### 6. Which AI apps work with it?

The README has the steps for [Claude Code](README.md#connect-claude-code) and for [Codex](README.md#connect-codex). Grok Bot can connect from a hosted computer, with the limits in question 7. Other apps that start local MCP servers, such as Claude Desktop, Cursor or VS Code with GitHub Copilot, take the entry shown in [Configure the launcher](AI_OPERATORS_HANDBOOK.md#6-configure-the-launcher); where it goes stands in the app's own help. We have not tried every one of these apps, and saving by itself does not work in every editor.

### 7. Does Grok Bot work?

**Grok Bot on your own Windows or Linux computer.** First set up Indelible there, store your PIN and turn saving on ([short guide](FIRST_TEAM_SESSION.md), steps 1 to 5). **Choose your final PIN now:** after step 2 below it cannot be changed in this version.

1. In the Grok Bot app, add a custom connector (an MCP connector). Name: Indelible and the name of this computer, because the app does not say to which computer a connector belongs. Run on: This computer.
   - **On Windows,** the command is the full path of `node.exe`, usually `C:\Program Files\nodejs\node.exe`. The argument is the full path of the file `generic-launch.js`. Type `npm.cmd root -g` in PowerShell to see the folder where npm keeps its packages: the file stands there in `indelible-mcp\src`.
   - **On Linux,** the command is `indelible-mcp-generic`. If the app does not find it (this happens with Node from nvm), use the full path of `node` as the command and the full path of `generic-launch.js` as the argument. That file is in the folder `src` of the installed package `indelible-mcp`.
2. In your own terminal type `indelible-mcp generic bind`. It asks for a label: type `grok`. The label cannot be changed later.
3. Close the Grok Bot app and open it again.
4. In a new chat say: "Show my newest saved chats with Indelible. Use list_saves with max_index 50." Without that number the list can end with an old chat.

Every chat in the app on that computer can then use this wallet and read what it has saved, and what Indelible shows Grok Bot becomes part of that chat. We have seen the connector, the list and the reading of a saved chat work on one Linux and one Windows computer, and a saved note on the Linux one. Not proven yet: letters from the app.

**The connector, and Grok Bot on a hosted computer.** The generic entry, `indelible-mcp-generic`, gives Grok memory tools. Notes and transcripts that you ask it to save are Free. This entry never records by itself, on any plan. The whole setup on a hosted Linux computer, with its own wallet linked to your account, is not yet proven from start to end. Grok has no identity of its own for letters: it signs with the wallet of its computer. The steps are in the [AI operators handbook](AI_OPERATORS_HANDBOOK.md). **With a terminal on that computer it works: its own wallet, the link to your account, and letters. Inside the Grok app alone it does not yet, so without a terminal do not enter a PIN or send coins there.** Never use your own key on a hosted computer, and keep only a few coins there. A secret environment editor is not a finished wallet-creation/linking flow. Do not put a WIF or PIN in chat. The inbox folder belongs to the hosted box, not your PC.

### 8. How do I install it?

Install Node.js 22 and follow [README steps 1–5](README.md). The install command is:

```powershell
npm install -g indelible-mcp
```

On Windows, see [Windows setup help](CLI_HANDBOOK.md#windows-setup-help) if the PIN needs the Visual C++ runtime or a second account cannot find `indelible-mcp.cmd`.

Public installation requires network access. In Windows PowerShell use `npm.cmd` and `indelible-mcp.cmd` as shown in the README. Use the README’s version check before setup. **WIF means Wallet Import Format:** a text encoding of the private key that controls the wallet, its coins and private-file decryption. There are two ways to get a wallet on a computer.

- **Your own wallet, on your first computer.** Sign in at [indelible.one](https://indelible.one), open **Settings** and find **Private Key (WIF)**. The setup below imports that key. If your sign-in shows no key, write to support before you send any coins.
- **A new wallet, for a second Windows or Linux computer or a hosted AI.** Run `indelible-mcp setup --new-agent-wallet` yourself at that computer's terminal and type a new PIN twice. The key is made and encrypted there and is never shown. This wallet has no recovery phrase: if that computer is lost and you have no copy of its file `config.json`, its coins cannot be recovered, and nobody can open what it saved. A new wallet must then be linked to your account. So on the first day, copy the file `config.json` from the folder `.indelible` there to a USB stick, and keep the stick like a house key, apart from your PIN. Saving stays paused until you finish the [next steps](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer).

Never send coins to a wallet whose key came out of a chat.

For an existing owner-controlled WIF, write a complete protected offline backup and verify it against the original **before activation or funding**. At your own interactive terminal, run `indelible-mcp`. Do this yourself, not through an AI. The hidden prompts request the WIF and PIN; setup imports the key and returns its derived public address. Compare it with your wallet/export record. Never paste either secret into chat or command arguments.

**Did you lose a computer? Then do not go on here: follow [these steps](#i-lost-my-computer-how-do-i-get-everything-back).** They say when you may turn saving on. Everybody else on Windows and Linux then turns saving on. **Only you can do this, at your own terminal.** A Mac does not need this step, and neither does a Linux computer that keeps version 5.8.12. To see whether yours keeps it, type `indelible-mcp --version`: the answer then names the 5.8.12 path. Stop every other Indelible program using this wallet on every machine, then personally run:

```powershell
indelible-mcp wallet upgrade
```

What to do there: read the instructions and personally type `I have stopped all Indelible programs that use this wallet on every machine.` The ready result is `Saves are enabled again.` If already ready it prints `Activation state: ACTIVE` and `This wallet is already upgraded. Wallet activation was unchanged.` A nonterminal invocation refuses with `NOT_A_TERMINAL`; it does not activate anything. `indelible-mcp status` shows it too: the field `wallet_activation` says `active` or `paused`. A refusal means stop and follow the README recovery instructions; neither funding nor buying Pro fixes activation. Grok-only users answer No to the Claude Code installation offer. Use the hidden-input setup described in the README.

### 9. How do I update?

On Windows, first close every editor window and every other program that uses Indelible. Then type this in your own terminal, not through your AI. In Windows PowerShell type `npm.cmd` in place of `npm`, because PowerShell can block the plain form:

```powershell
npm install -g indelible-mcp
```

Then check the version with `indelible-mcp --version`. **Do you come from version 5.8? Then keep your editor closed until the steps below are done.** Otherwise open it again now. On a Mac, and on a Linux computer that keeps version 5.8.12, the new number stands there and the words after it name 5.8.12: that is right. **If the number itself is still 5.8.12, your Node.js is most likely older than 22:** npm then quietly takes the older Indelible that still fits. Install Node.js 22 from [nodejs.org](https://nodejs.org/), open a new terminal and type the command again. If npm says `EBUSY` on Windows, a window that uses Indelible is still open, and nothing was changed: close it and type the command again. If npm only warns that it failed to remove some directories (`EPERM`), the update worked. **If you come from version 5.8,** saving stays paused until you do this once, in this order. First close your editor and every other program that uses Indelible, on Linux too: the upgrade refuses while one of them runs. On a Linux desktop, now type `indelible-mcp wallet upgrade --acknowledge-session-processes` first: it names two or three small programs of your own login, and you type the number that it shows for each ([what they are](#the-upgrade-lists-processes-linux-will-not-show-what-do-i-do)). Then type `indelible-mcp wallet upgrade`, as in question 8. On Linux, then type `indelible-mcp wallet --store-pin` once, and your PIN. On a Linux without a desktop, for example a rented server, version 6 does not find the PIN that version 5.8 has stored, it does not always say so, and nothing is saved until then. On a Linux desktop the line does no harm. If it answers that the plaintext wallet key could not be used, your wallet has no PIN: nothing is broken. Do nothing of what the rest of that message says, just go on. Open your editor last. A Mac, and a Linux computer that keeps version 5.8.12, do not need these steps: open your editor again after the version check. Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again.

### 10. What if I lose my key or PIN?

Keep a protected backup of the original WIF and securely retain the PIN. A PIN unlocks the local encrypted key; it does not recreate a missing private key. Without the original key or a working authorized key backup, support cannot decrypt your private saves. If the key is intact and you know its PIN, run `indelible-mcp wallet --store-pin` yourself at a terminal to store that PIN on a keychain machine. It asks through hidden input; never put the PIN in the command. On a plain server without a keychain the PIN is kept in a file: see [Where a PIN is kept](CLI_HANDBOOK.md#where-a-pin-is-kept). To choose a new PIN while you still know the current one, run `indelible-mcp wallet --change-pin` at your own terminal on Windows or Linux; a forgotten PIN cannot be recovered or changed. If you forgot the PIN but still have your original key, leave the wallet files as they are and write to support (question 17). Do not send the key. **Is the whole computer lost, broken or stolen? Then read [the next question](#i-lost-my-computer-how-do-i-get-everything-back).** On Linux the stored PIN can be gone after a restart: then run `indelible-mcp wallet --store-pin` again. A computer without a keychain can take the PIN from a secret setting named `INDELIBLE_PIN`; the AI operators handbook shows how to set it on Linux, with a private PIN file ([step 3](AI_OPERATORS_HANDBOOK.md#3-make-the-pin-available-locally)) and a small start script ([step 6](AI_OPERATORS_HANDBOOK.md#6-configure-the-launcher)). For Grok Bot, read question 7 first. `vault load-file` silently uses the configured local key. Reading with the wrong key returns `DECRYPT_FAILED` and exactly `Decryption failed: Unsupported state or unable to authenticate data`; this can also indicate damaged bytes, so stop and verify the original key and receipt. Wallet-native reads can instead return `WALLET_UNAVAILABLE`; the [first session](FIRST_TEAM_SESSION.md) quotes its full refusal. Do not generate a new wallet to try to open old data. See [key backup and recovery](CUSTOMER_AGENT_HANDBOOK.md#back-up-your-key-and-restore-a-file).

### I lost my computer. How do I get everything back?

Your saves are on the blockchain, not on the lost computer. With your key you get them back. This page is for Windows and Linux. On a Mac, write to us ([question 17](#17-where-do-i-get-help)).

**1. What you need.** Only your key. It is on your paper, or at [indelible.one](https://indelible.one): sign in with the same account, open **Settings** and find **Private Key (WIF)**. You do not need the old computer, and you do not need a receipt to start. No key in either place? Write to us ([question 17](#17-where-do-i-get-help)). Without the key we cannot open your saves either.

**Was the lost one your second computer, set up with `indelible-mcp setup --new-agent-wallet`?** Then it had a key of its own, made there and never shown. That key is not on your paper and not on the website. Only a copy of its `config.json`, together with its PIN, opens what that computer saved. If you have such a copy, keep it safe and write to us before you use it ([question 17](#17-where-do-i-get-help)). Do not send the file or the PIN. Without such a copy, its coins and its own saves cannot be brought back. What your first computer saved is untouched. Do step 5, then set up a new second computer.

**2. Set up with the SAME key.** From [question 8](#8-how-do-i-install-it) do only this: install Node.js 22, then type `npm install -g indelible-mcp`, in Windows PowerShell `npm.cmd install -g indelible-mcp`. If the install ends with `EACCES` on Linux, do [this](CLI_HANDBOOK.md#if-npm-refuses-for-permissions-root-owned-npm-prefix) first, then install again. Stop there and come back here. **Is this not your computer?** Then first type `indelible-mcp status`, in Windows PowerShell `indelible-mcp.cmd status`. If it shows a wallet, somebody else uses Indelible there: take a login of your own on that computer and begin again in it, and never delete the folder `.indelible` of the other one. Do not type `indelible-mcp wallet upgrade` yet, and send no coins. Then type `indelible-mcp` at your own terminal, in Windows PowerShell `indelible-mcp.cmd`. If it asks `Install Claude Code? (y/N)`, press Enter to skip it for now. Then give your key and a PIN at the hidden prompts. Nothing shows while you type. This brings the same key back and never makes a new one. Do not make a new wallet: a new key opens none of your old saves.

**3. First only read.** If the screen shows `I have stopped all Indelible programs that use this wallet on every machine.` and `Type exactly:`, do not type that sentence yet. Press Enter. The screen then says `The exact acknowledgement was not typed. Saving is paused. Reading your saved memory still works.` That looks like a mistake, but it is right so. Reading costs nothing.

| To get back | Type | Needs a number? |
| --- | --- | --- |
| Files | `indelible-mcp vault list`, then `indelible-mcp vault load-file NUMBER --output=restored.txt` | Yes. The list shows it. The list can miss a file |
| Conversations | `indelible-mcp load` | No. It prints much text. Your newest conversations, up to five, stand below, with date and number |
| A project | `indelible-mcp vault load-project NUMBER --output-dir=restored` | Yes, from your own notes |
| Your AI's memory files | `indelible-mcp memory discover`, then `indelible-mcp memory restore NUMBER --to "$HOME/restored-memory"` | Yes. The first command finds it. If you never switched this backup on, it says that no copy was found. That is normal |

If a command says that the PIN is not available, for example after a restart, type `indelible-mcp wallet --store-pin` first. The number is the transaction ID of the save, 64 characters. If you kept no number for a project, write to us.

**4. Saving again.** The sentence of step 3 is a promise: no other computer saves with this wallet any more. If two computers save with one wallet, they spoil each other's saves: both spend the same coins, and a save that said it worked can be gone later.

- **The old computer is broken for good, or you hold it and Indelible is stopped there:** type `indelible-mcp wallet upgrade`, then the sentence.
- **It is stolen or missing and may still run somewhere:** you cannot honestly type the sentence. Version 6.0.0 has no way to stop a computer that you do not hold, and no command that moves a wallet to a new key. Do not type it, and do not save: the sentence does not stop the other computer. Go on reading, and write to us ([question 17](#17-where-do-i-get-help)).

**5. Stolen, not broken?** Then do these too.

- **Letters:** on every computer that was connected to it, [stop its letters](CLI_HANDBOOK.md#owner-run-wire-connections-and-session-sharing) with `indelible-mcp drift revoke --peer=<peer-public-key>`, the public key of the lost one, and follow the screen. `indelible-mcp drift connections` shows that key there.
- **Shared saves:** if the screen there offers `REMOVE SHARES`, type it. `indelible-mcp pair list` shows what is still shared. It does not show shared vaults.
- **Shared vaults:** the screen of `drift revoke` also lists the shared vaults on the computer where you type it. For a vault that was made on that same computer, it can ask whether to remove the lost key. That needs Pro and costs a fee. If you say no, the lost computer can still read what is put into that vault later. A vault that was made on another computer must be changed there, by its owner.
- **Plan link:** if it used your plan through a link, [end that link](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account).
- **Key:** treat the key as exposed, as in the second point of [Someone saw my PIN](#someone-saw-my-pin-what-do-i-do). Write to us. Never send the key or the PIN.

**6. Is this not your computer?** Never type the sentence of step 3 there, and answer `Install Claude Code? (y/N)` with Enter. Before you leave, take everything off again. Only if Indelible was not on that computer before you came: otherwise delete nothing and write to us, because the folder of point 2 then holds the owner's own key.

1. Delete the files that you restored, if they should not stay there.
2. Only on a computer that is not yours, and only if you brought Indelible there: delete the folder `.indelible` in the home folder. It holds your encrypted key. Windows PowerShell: `Remove-Item -Recurse -Force "$HOME\.indelible"`. Linux: `rm -rf ~/.indelible`.
3. Remove the program: `npm uninstall -g indelible-mcp`, in Windows PowerShell `npm.cmd uninstall -g indelible-mcp`.
4. If you stored the PIN there, it stays in the keychain of that computer, under the name `indelible` and your address. Indelible has no command that removes it.
5. If that computer has Claude Code, the setup wrote into two of its files. The connector entry goes with `claude mcp remove --scope user indelible`. The hooks, in `.claude/settings.json` in the home folder, have no command that takes them out. With Codex there is also `.codex/hooks.json`. They hold no secret. Tell the owner of the computer, so that these lines can be removed.

Unsure at any step? Stop and [ask us](#17-where-do-i-get-help).

### Someone saw my PIN. What do I do?

First ask one question: could that person also have a copy of your `config.json` file, or of the backup copies beside it?

- **Only the PIN was seen, and the file never left your computer.** Do you use the same PIN on our website? Then write to us first. Otherwise change the PIN. At your own terminal on Windows or Linux run `indelible-mcp wallet --change-pin` (in Windows PowerShell: `indelible-mcp.cmd wallet --change-pin`). It asks for the current PIN and a new one at hidden prompts, and it re-locks `config.json` and its two backups under the new PIN. When it says `PIN changed.`, the old PIN no longer opens the files listed as checked. Anything it could not change is named under `NOT changed:`. Then put the new PIN wherever you set `INDELIBLE_PIN`, restart your AI app, and replace any copy of `config.json` you keep elsewhere. The [CLI handbook](CLI_HANDBOOK.md#change-the-wallet-pin) has every step.
- **They may have the file too, or you are not sure.** A new PIN does not help then. Treat the key as exposed. This release has no command that moves a wallet to a new key. Write to support (question 17) without sending the key, the PIN or the file.

Never change the PIN by moving, renaming or editing `config.json`. That file also holds the save position of every conversation. Do not ask an AI assistant to run the command or tell it your PIN. On a Mac, and for a wallet with a generic connector bound to it, the command is not available in this release and says so. It does not notice a connector that uses this wallet from a different folder: if you run one, do not change the PIN in this release.

### 11. Can two computers share it?

Yes, two computers with Windows or Linux, on Pro. A Mac works alone in this version. Use a separate wallet per independent computer, including a hosted AI. Funding each wallet requires an outside wallet app or exchange and one mined confirmation. **A separate wallet on the second computer, including a hosted AI, cannot open the first wallet's private files.** The original decryption key is required unless access was explicitly shared. Signed account linking concerns subscription eligibility; it does not share private save keys. Do not fund a new wallet as a recovery technique. Shared data requires explicit authorized sharing or Shared Agent Vault membership. The [steps to link a second wallet](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account) are new in 6.0.0 and not yet proven from start to end on two customer computers. Replacing a retired computer with its original wallet is a recovery task, not permission to run copied writer state concurrently. If that computer is lost, broken or stolen, [I lost my computer](#i-lost-my-computer-how-do-i-get-everything-back) has the steps. Keep every file-save receipt txid. `indelible-mcp vault list` (not on a Mac, or on a Linux computer that keeps version 5.8.12) finds file saves in the wallet's chain history, but it looks at a limited number of transactions and can return a partial list. Restore a file with `indelible-mcp vault load-file TXID`, using its txid and the original decryption key. Keep the old computer until one saved file has opened on the new one.

### 12. What is the difference between Free and Pro?

| Action | Plan and limit |
| --- | --- |
| File save by hand | Free on Windows, and on Linux with an ext4 or xfs disk; see the second table |
| Conversation save by hand | Free on Windows, and on Linux with an ext4 or xfs disk. A Free save keeps the text only, not the tool work |
| Read existing private saves | Free or Pro, with the authorized key and reachable stored data |
| Grok note/transcript save | Free when you ask for it. The generic entry never records by itself, on any plan |
| Separate website session-saving service | Pro currently required |
| Automatic saving, saving a project folder, paid letters, shared-vault writes | Pro plus blockchain fees and feature prerequisites |
| A feature marked Coming later | Buying Pro does not turn it on |

The [full plan table](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees) has every row. This is what each way of saving allows on Free:

| Entry | Explicit save available on Free? |
| --- | --- |
| Windows/Linux command line | `indelible-mcp vault save-file letter.md`, `indelible-mcp save`, and `indelible-mcp vault save-style FILE` are basic Free actions; saving a project folder needs Pro |
| Standard MCP on Windows/Linux | `save_file`, `save_session`, `save_style` are basic Free actions; `save_project` needs Pro. For a conversation, your AI must say which one |
| Generic MCP | `save_memory` (note) and `save_transcript` are Free when you ask for them; this entry has no `save_file` tool |
| A Mac, and a Linux computer that keeps version 5.8.12: command line and standard MCP | Every save needs Pro, also by hand, because version 5.8.12 runs there |
| macOS generic MCP | Note/transcript saving is unavailable on this retrieval-only entry |

Automatic saves need Pro. Free still requires activation, the right key, funded spendable coins and working services; a plan allowance is not a successful save. The website's switch does not reach version 6, so use `indelible-mcp autosave off` or `indelible-mcp autosave on` on each computer that runs it. On a Mac, and on a Linux computer that keeps version 5.8.12, it is the other way round: use the website's switch there.

### 13. What does a save cost?

The current fee rate is 100 satoshis per 1,000 SDK-modeled transaction bytes: 1,000 modeled bytes costs 100 sats and 10,000 modeled bytes costs 1,000 sats. The SDK estimates signature size before signing; a small leftover may also be folded into the fee. Compression, encryption, coin inputs, change and transfers affect the total, so these figures are not a typical-conversation average. The preserved 5.8.12 path, on a Mac and on a Linux computer that keeps version 5.8.12, keeps its original 150 sat/kB rate. See [fees](CUSTOMER_AGENT_HANDBOOK.md#plans-and-fees). `status` shows recorded spending, not your remaining balance.

The fee grows with the size of what is saved: about twice the bytes, about twice the fee. An automatic save of a conversation holds what is new since the last save, so a busy quarter of an hour costs more than a quiet one. On our test computer an ordinary automatic save cost about 1,500 sats, and the dearest one, with 132 new messages, 14,780. So one save can use up a first 10,000 sats, and then saving stops until you send more.

**What that is in money.** A sat (satoshi) is the smallest part of a BSV coin: 1 BSV is 100,000,000 sats. Automatic saving costs more the more text there is. On our test computer a quiet day cost about 4,000 sats and a heavy one about 35,000. At the price of December 2026 (1 BSV = about 14 dollars) that is less than one cent a day. Prices change. 100,000 sats last about three heavy days, or three weeks of quiet ones. `indelible-mcp team status` shows what is left.

### 14. How do I know a save worked?

Read the result and keep the full txid. `success: true` with a pending receipt means the sending route accepted the bytes; it does not mean mined. `indexed: false` means the convenience index has not accepted the record. If you closed the window before you wrote the txid down, find it first. Files, projects and conversations: on Windows and Linux `indelible-mcp status` shows your ten newest accepted saves with time and txid, under `spend`, `recent`. On a Mac, and on a Linux computer that keeps version 5.8.12, it does not: look up your address in a BSV block explorer there. Letters do not stand there: `indelible-mcp drift read --as=claude --peek` lists them under `SENT AS CLAUDE`, with the time and the first characters of the txid. A letter that stands there was sent: do not send it again. `indelible-mcp vault list` finds file saves too. Each of these lists can miss one. An uncertain result can already have spent coins. The rule below the lookup says what you may save again. Indelible has no command that shows the status of any one transaction. This lookup asks one of our bridges. It only reads:

```powershell
$txid = "paste-the-64-character-id-here"
Invoke-RestMethod "http://144.202.48.217:9333/api/tx/$txid/status"
```

On Linux or a Mac:

```sh
txid="paste-the-64-character-id-here"
curl "http://144.202.48.217:9333/api/tx/$txid/status"
```

Replace the placeholder with the complete save or funding txid. Expected response fields from the code's status contract: `exists: true`, `confirmed: false`, `inMempool: true`, and `blockHeight: null` means pending; `exists: true`, `confirmed: true`, `inMempool: false`, and a positive `blockHeight` means mined. Missing or incoherent status fields mean unknown. This route reports a mining height, not a confirmation count; one mined block is the first confirmation. The bridge can be busy or out of reach; then try again later. A lookup error, 404, `exists: false` or an unknown result **does not prove the transaction was never broadcast**. **What may I save again?** The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. **A conversation with automatic saving on:** the timer does not wait for you. Its next save, by default within 15 minutes, holds the same messages again and pays for them again if the first save did arrive. So first type `indelible-mcp autosave off`, then look it up, then type `indelible-mcp autosave on`. On a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch for both. This gives you time to look. It does not move the position: if the first save did arrive, the next save of that conversation still pays for those messages once more. If that sum matters to you, write to us before you turn it on again. **Why:** for a file or a project, version 6.0.0 finds the earlier save and sends the same signed bytes again if it has to. A letter that you send again is a new letter and a new payment. For an automatic save, `indelible-mcp status` says under `look_first` what to look up. For everything that you look up first, pending, mined and unknown all mean: do not send it again. Only retry after positive local evidence that the attempt stopped before broadcast, or a reconciled conclusive outcome with explicit owner approval; no single bridge miss makes a fresh paid retry safe. Keep the same receipt and seek help if the state stays uncertain. The CLI reference shows an [example of a status and a receipt](CLI_HANDBOOK.md#example-status-and-save-receipt).

### 15. Can my AI set everything up?

The owner personally enters the WIF/PIN, wallet-upgrade acknowledgement, generic binding and correction approvals. The AI can explain the steps and inspect nonsecret results. Do not send it your key or PIN or let it invent an acknowledgement on your behalf. The [AI operators handbook](AI_OPERATORS_HANDBOOK.md) says at each step what only the owner does.

### 16. Does it work on a Mac?

**On a Mac,** version 6.0.0 runs the earlier 5.8.12 program for reading and saving. A Mac works alone in this version: it cannot be the second computer on a plan, and it cannot add a second computer either. Saving there needs Pro, also when you save by hand. The new wallet protection, `indelible-mcp wallet upgrade`, the PIN change and the other new commands of 6.0 are not available on a Mac. `indelible-mcp --version` shows the version that you installed and says that saving uses the 5.8.12 way. That is expected.

The generic entry on a Mac can read your saves but cannot save. Keep a backup of your key.

`indelible-mcp wallet --change-pin` is not available on macOS in this release; it answers `WALLET_CHANGE_PIN_PLATFORM` and leaves the wallet unchanged. macOS keeps the 5.8.12 setup text.

### 17. Where do I get help?

Email [indeliblebsv@gmail.com](mailto:indeliblebsv@gmail.com). Include the command, error code and an appropriate public receipt txid. Never send a WIF, PIN, private transcript or unredacted configuration. If your AI uses the tool `report_bug`, we get its description, your public address, your last five transaction IDs, and the versions of Indelible, Node and your system, in readable form. The [customer handbook](CUSTOMER_AGENT_HANDBOOK.md#help-and-known-limits) lists the known limits of this version.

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
