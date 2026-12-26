# Indelible customer handbook

In PowerShell, use `indelible-mcp.cmd` wherever these examples say `indelible-mcp`: the explicit `.cmd` shim works even when execution policy blocks npm's `.ps1` shim. On Linux leave out `.cmd` where it stands.

This is the feature, cost and recovery guide for **version 6.0.0**. Start with [installation and your first save](README.md). Exact commands and outputs live in the [CLI reference](CLI_HANDBOOK.md); AI connection instructions live in the [AI operators handbook](AI_OPERATORS_HANDBOOK.md).

## Your project memory workflow

Start with `indelible-mcp memory workspace` in the intended project. It reports what is recorded, where it belongs and whether recording is enabled. See [the local store setup](CLI_HANDBOOK.md#start-a-local-version-store) and [callback installation](CLI_HANDBOOK.md#native-claude-memory-callbacks) before enabling capture.

History and undo preserve prior versions. Sharing uses a signed encrypted packet, verified membership, a named source and a separate approval to adopt it. Disagreements remain visible until an owner resolves them; writing an admitted version into a working file requires its own approval. The [CLI reference](CLI_HANDBOOK.md) walks each step and prints its result.

Local proof shows what the supplied records support. Local export/restore recovers recorded history without restoring old trust. Recall searches current records; consolidation only proposes duplicates; startup residency reports selected content without claiming an AI consumed it. These paths do not spend sats. A requested anchor is a separate capped paid action, and users always fund it themselves.

These memory commands are for Windows and Linux. On a Mac, and on a Linux computer that keeps version 5.8.12, only `indelible-mcp memory check` is available. Automatic callbacks target Claude Write/Edit only. Codex and Grok have explicit memory tools, not native capture watchers. A new recording store does not automatically import old memory files or migrate the old store. Paid memory-files backup requires confirmed Pro and this machine’s local identity (created automatically by the Claude entry or wallet upgrade); `indelible-mcp memory backup` estimates the fee, and `indelible-mcp memory backup --write` checks your recorded consent and the fee cap (a default applies unless you set one) before sending. Owned history, local proof/export/restore, safe existing-history undo and pause remain accessible on Free; sync, advanced recall and policy changes require confirmed Pro; local recording and callback capture are Free with owner consent.

Does a backup of the memory files say `UNDERFUNDED_BUILD`, or is one still pending? Delete nothing, and follow [Memory files chain backup](CLI_HANDBOOK.md#memory-files-chain-backup-60).

## Plans and fees

**On the Free plan you can save files by hand,** on Windows, and on Linux with an ext4 or xfs disk. Open a terminal in the folder of the file and type `indelible-mcp vault save-file letter.md`, with the name of your own file in place of `letter.md`. One measured save of a short file took 769 transaction bytes and cost 78 satoshis. A receipt can say `indexed: false`: the save was sent, but it is not yet in the index that finds saves. Whether it is in a block, only [a lookup](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) shows. So keep the transaction ID of every save. A Grok note or transcript is Free when you ask for it. Every plan needs a usable wallet, completed activation, confirmed BSV funding and a reachable blockchain service.

| What you want to do | Plan | What else you need |
| --- | --- | --- |
| Read or export existing saves | Free or Pro | The key authorized to decrypt that save, plus access to its stored data |
| Save a file by hand | Free on Windows, and on Linux with an ext4 or xfs disk. Pro on a Mac, and on a Linux computer that keeps version 5.8.12. The generic entry has no tool for it. See [entry matrix](NEWCOMER_FAQ.md#12-what-is-the-difference-between-free-and-pro) | Completed activation, confirmed BSV funding; keep the receipt txid |
| Save a conversation by hand in the full app | Free on Windows, and on Linux with an ext4 or xfs disk | Check the receipt. On Free, a conversation save holds the text only: messages with only tool calls, tool results or thinking are left out |
| Save a Grok note or exported conversation | Free when you ask for it. The generic entry never records by itself, on any plan | A bound wallet, activation and BSV; a dry run only checks the format |
| Save through the separate website session-saving service | Pro currently required | This is a different route from a file saved directly by the installed app. The Diary on the website can be saved on Free, too: [how](NEWCOMER_FAQ.md#how-do-i-save-a-chat-on-the-website) |
| Save automatically, save a project folder, send paid team letters or write shared vault records | Pro | BSV fees; AI-provider charges are separate |
| Change local purpose or correction notes | No separate Pro requirement | Each change also tries an encrypted copy on the blockchain, which costs a fee. That copy is an ordinary file save; one short file cost 78 sats. A change of the purpose is saved without a question first. A correction asks for your approval at the terminal, and the screen says that it costs a fee. If the copy fails, the local change stays and says so |
| Back up the collection of AI memory files | Pro | Local machine identity is created automatically; recorded consent, wallet activation, funding and the fee cap still apply |

**Plan prices:** Free is $0/month; Pro is $25/month on the [pricing page](https://indelible.one/pricing). Blockchain and AI-provider fees are separate.

**Fees:** you pay all blockchain fees on every plan. The current app uses **100 satoshis per 1,000 SDK-modeled transaction bytes**. Encryption, file details and the coins used to pay make the transaction larger than the text you save. The SDK allows for signature size before signing, so the calculated fee can slightly exceed the rate applied to the final byte count; a tiny leftover amount may also be included rather than returned to the wallet. A satoshi is 0.00000001 BSV. Transfers and vault markers are additional value, separate from the fee. The preserved 5.8.12 path, on a Mac and on a Linux computer that keeps version 5.8.12, retains its original 150 sat/kB rate.

**Funding example:** 10,000 satoshis (0.0001 BSV) can cover many small saves, while leaving some money for returned change. The number depends on the complete transaction, encryption and the coins used to pay. This is a planning example, not a promised average or a minimum deposit. It is meant for a first trial with automatic saving off (`indelible-mcp autosave off`). For automatic saving send about 100,000 satoshis (0.001 BSV): [what a save costs](NEWCOMER_FAQ.md#13-what-does-a-save-cost) says what that is in money and how long it lasts. Long conversations, projects, extra payment inputs and transfers can cost more.

**Size-based planning, not a population average:** at the current rate, 1,000 modeled transaction bytes costs 100 sats and 10,000 modeled bytes costs 1,000 sats, before any extra transfer or leftover-change cost. Compression, encryption and coin inputs vary; file size alone does not establish the miner fee or a typical conversation size.

Acquire BSV through an outside wallet app or exchange offering Bitcoin SV withdrawals, then send to the `address` printed by status. See the [funding steps](README.md#4-fund-the-bsv-address). Fund each machine’s wallet separately from outside Indelible; Indelible has no command to pay another address. Wait for one mined confirmation before the first save. The status command has **no balance field**. Its field `wallet_activation` says whether saving is on (`active`) or off (`paused`). `spend.last_24h.fee_sats` and `spend.last_7d.fee_sats` are recorded fees, not available funds. On a Mac, and on a Linux computer that keeps version 5.8.12, status has neither field. To see the balance on Windows and Linux, type `indelible-mcp team status`: it stands after `totalSats`. To see incoming funds and confirmations, or the balance on a Mac or on a Linux computer that keeps version 5.8.12, look up the public address in your BSV wallet or a block explorer. No fixed arrival time is promised.

The status spending view groups recorded fees for the last **24 hours**, seven days, plus recent accepted writes. `unknown_fee` remains unknown; zero recorded spending does not establish that no transaction ever happened. Preparing a save, a blockchain service accepting it and a mined confirmation are distinct stages.

The fees of saves made through `indelible-mcp-generic` are not in `spend` yet.

## Availability comes before the instructions

On Linux, new wallet homes are created with mode 0700, including when a version check, setup or hook creates the folder first. Existing folders keep their permissions. On Linux, if other users can write to your existing Indelible folder and its disk is supported, `indelible-mcp wallet upgrade`, the setup wizard and the server your editor starts make it private and say so. Other commands leave it as it is. If the Linux storage check refuses a folder that permits group or other writes, verify that it is your plain owned directory and run the exact `chmod 700 -- '<wallet path>'` command printed by the refusal. This changes permissions only; it cannot repair an unexpected owner or a symbolic link.

**Available locally** means it works on your own computer today. **New** means it is in 6.0.0 and you can use it, but not every part is proven in daily use; read the limit in its row. **Coming later** means it is not in 6.0.0.

| Feature | Status | What it does and where to go |
| --- | --- | --- |
| Local mailbox, pause/status controls | Available locally | Read delivered letters and control automated work; CLI Team correspondence |
| Paid machine-to-machine letters | New | Signed, encrypted correspondence; funded active wallet, Pro and verified peer identity required |
| Grok memory connection | New | 25 tools: the original six, three save-discovery/read tools, ten project-memory tools, five machine tools and `wire_connections`; setup in AI operators handbook; Grok Bot on a hosted computer is not yet proven from start to end |
| Grok wire seat | New | Use a terminal on the computer where Grok runs to link its own wallet to your account and exchange letters. Sending letters inside the Grok app comes later. |
| Shared Agent Vault | New | Encrypted records, membership and writer sequence; the whole setup between two owners is not yet proven |
| Memory index check/repair | Available locally | Lists missing index entries; owner can choose which to append |
| Purpose and correction rules | New | Local encrypted instructions with a separate chain-backup result |
| Context restoration | New | Prioritizes your instructions; we cannot promise that every AI app shows all of it to the AI |
| Website signed settings/account links | New | Signed changes/readback and ownership proof |
| Machine pairing and catch-up | New | Tools `pair_machine` and `catch_up` of the full entry; a new pairing needs Pro and your approval at a terminal |
| Customer root signer and outside-wallet settings signer | Coming later | Not in 6.0.0 |

## Four different kinds of storage

| Name | Purpose | Where the bytes live | Important limit |
| --- | --- | --- | --- |
| File/project vault | Save chosen files, or the text files of a project folder | Encrypted blockchain records | Saving a project is Pro. It takes text files of up to 500 KB each; the answer names what was left out (not on a Mac, or on a Linux computer that keeps version 5.8.12). Look at the files before you save them |
| Shared Agent Vault | Records shared with authorized members | Encrypted blockchain records plus local writer state | A member needs the vault's join card before use |
| Strongbox | Keep a local copy of transcripts the AI host might remove | This computer | A local copy is not a blockchain receipt or another computer's backup |
| Memory-files backup | Restore a collection of AI memory files | Encrypted blockchain backup | Confirmed Pro and this machine’s automatically created local identity; quote first; `--write` checks your recorded consent and the fee cap (a default applies unless you set one) |

The customer owner decides what may be spent or published. Who belongs to a vault can be changed only on the computer that made it, with a key that Indelible derives from that computer's wallet. A member is an authorized public key and may represent a person, machine or agent. A writer is a member producing a checked sequence of vault records. Membership is not proof of a human identity. Do not copy one writer key and its old state into a second independent writer.

The shared vault is not ready for a beginner to create from these docs alone. To make one, obtain the verified public keys of its members through a trusted channel. To join one, obtain its join card from the person who made it. Never invent them or substitute your receiving address for a public key. Skip the vault examples if those prerequisites have not been supplied. VOID is a recovery protocol action; it cannot erase a mined transaction and is not a general undo button for published data.

## Your words survive a new chat

Purpose holds the project's exact short instruction, up to 600 UTF-16 units. Ordinary letters usually use one unit, while some symbols use two. Setting it updates an encrypted local note and attempts a separate backup. `localUpdated` with `backupStatus: unconfirmed` means the local note changed but its chain backup is not confirmed.

An AI can propose a correction rule with your instruction quoted and a reason. It cannot approve its own proposal through the correction tool. The owner approves at a terminal. The CLI retirement and restoration actions also ask for owner approval themselves; they do not merely produce proposals. Rule history is preserved.

During restoration, purpose and approved corrections get space before conversation text. Within the remaining conversation space, your typed messages get priority over assistant and tool text, while retained ordinary messages keep their recorded order and late queued captures move to their local typed-time position. The normal assembled limit is 9,500 characters, capped at 10,000. Missing or omitted context is reported; a long history is not silently guaranteed complete.

## Memory index, conversation and automation

In the Windows/Linux entry, claude prompt text you type while the assistant is still working is saved once in plain and rich conversation saves, using the time you typed it. String prompts and text-block arrays are supported. Other blocks follow the ordinary human-message policy: unsupported blocks, including images, are omitted; plain saves skip a row containing a tool result, while rich saves retain tool results. Task notifications, peer queue entries and IDE edited-file attachments are excluded. Restores count the captured messages as human message parts when reporting any shortening. Existing save cursors are not rewound automatically to rewrite earlier skipped ranges.

The Strongbox still preserves a verified raw transcript on this computer without redaction. The Strongbox copy is NOT encrypted: keep your home folder private. That local copy includes host attachments and can include edited-file snippets; the conversation save selects messages first and redacts their text before encryption.

MEMORY.md is an index used by Claude Code. Saving a conversation or backing up this file never rewrites its contents. In the save/index-repair workflow, only `indelible-mcp memory check --write` appends chosen missing index entries; it never removes or reorders existing lines and does not create a missing index. Other explicit owner-approved file editing or memory projection is a separate action. Check before requesting repair.

Conversation saving, MEMORY.md saving, and the Pro collection-of-memory-files backup are separate jobs. The memory-files backup requires its own recorded consent before sending; ordinary conversation saves keep their existing consent rules. Automatic capture requires Pro; Free does not gain it because an older release note mentions Auto-Delta. Installation of hooks alone does not prove an automatic save succeeded.

**Look first whether something secret stands in the chat,** because what is on the chain stays. On Free only the words are saved, not the work of the tools.

**To save the chat you are in, say it to your AI:** "Save only this conversation with Indelible." The AI has to name the file of this chat. If it cannot tell which one it is, it must stop and ask you.

**The terminal cannot know which chat you mean.** `indelible-mcp save` takes the newest Claude chat on this computer, whatever folder you stand in, also when you give it a title with `--summary`. It warns you, and names the file, only when that chat is older than an hour. So name the chat yourself:

`indelible-mcp save --session "PATH"`

PATH is the whole path of the chat's file, ending in `.jsonl`. Claude Code keeps them in the folder `.claude/projects` in your user folder, one folder for each project. The plain command never takes a chat from Codex: ask your AI there.

**A long chat is saved in parts,** up to 20 at a time with version 6 (one at a time on a Mac and on a Linux computer that keeps version 5.8.12). Each part costs a fee and gives a receipt: keep them all. Does the last one say `more_to_save`? Then the same command goes on from there, unless it says that this computer could not write down where it stopped.

**Is an answer unclear?** [Look it up](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) before you save again, or you pay twice.

Loading reads up to five saved sessions by default for the configured wallet and available index/chain coverage, not unsaved chats in other windows.

## Your goals: what every new chat should know

Goals are one list of what you are working on, kept on this computer. Every new chat can read it, so the work can go on after a restart, or with another AI on the same computer. This needs the full app, connected to Claude Code or Codex. The generic entry has no goal tools.

**Begin with one sentence to your AI:** "Put this on my goals: finish the website before March." The AI writes it down as a proposal. Say "I accept it", and the AI makes it active. Tell your AI to wait for your yes.

| Part of a goal | What it means |
| --- | --- |
| State | Proposed, active, blocked (with the reason) or completed |
| Next step | What the next chat should do first |
| Checklist | Small steps to tick off. Say "Add this to the checklist" or "Tick off the first step" |
| Evidence | What shows that it is done, for example a transaction number or a link. Ask for it: the program also completes a goal without evidence, or with open steps |

**To see them,** say "Show me my goals", also at the start of a new chat. For one goal with its checklist, say its number, such as g-001. `get_goals` is a tool for your AI, not a command for the terminal. A new chat does not show the list by itself, so ask for it. When your AI loads your saved work, the active goals come with it, if there is room.

**To change, finish or delete one,** say its number: "Change the next step of g-001 to: write the start page", "Complete g-001" or "Delete g-001". A completed goal is kept. A deleted goal is gone from the list, and no command brings it back. If all your goals are completed, the answer can say `No goals yet`; they are still kept.

**On a second computer** the list is not there. Each computer keeps its own list, and no command copies it to another one yet.

**What it costs:** reading and changing goals makes no blockchain transaction and costs no fee, on Free and Pro. A copy on the blockchain is separate: ask your AI to "save my goals to the chain". That needs Pro and a fee, which grows with the size of the whole list. If nothing changed since the last recorded copy, it sends nothing and costs nothing. The copy is encrypted, but no command puts the list back from it yet.

**Who can read them:** your goals reach our server in readable form, so that the website can show them. Write no passwords, keys or other secrets in them. See [FAQ question 4](NEWCOMER_FAQ.md#4-is-my-data-private).

## Everything else you already have

**Do you come from version 5.8? Every command and every tool you had is still here.** The other parts tell what is new; this one keeps the rest in one place. You need none of it to save and find your work. It is for Claude Code and Codex with version 6, on Windows and Linux.

Most of it starts with a sentence to your AI. Where there is a command for the terminal, it stands beside it.

| I want to | Say to your AI | Plan | Fee |
| --- | --- | --- | --- |
| Hear a second AI | "Ask the diary what it thinks of this plan" | Free | a small one for each round that is saved; the other AI's company may charge you, too |
| Keep the text files of a folder | "Save this project with Indelible" | Pro | by size |
| Tell my AI how to behave, for good | "Save these rules as my style: ..." | Free | a small one |
| Set the mood | "I'm tired today, keep it short. Remember that for next time" | Free | none |
| See what I have been working on | "What are my themes?" | Free | none |
| Get advice from an agent of my own | "Ask my code critic to look at this" | Free, with your own key from Anthropic or OpenAI | none; that company charges you |
| Let my AI pay for a web page | "What does this page cost? Ask with a limit of 1 satoshi" | Pro | what the page costs, and a small fee |

### A second opinion: the diary

The diary is a second AI beside your first one. It answers. This program tries to keep each round on your chain by itself, so that you can find it again months later. On the website you save by hand.

- **On the website it needs no key and is free:** sign in at [indelible.one](https://indelible.one) and open the Diary.
- **In this program it needs a key of your own,** from xAI (it begins with `xai-`) or OpenAI (`sk-`). **Know this before you type it: the key is a part of the command, so it stays in the history of your terminal.** Indelible also keeps it readable in its file `config.json` and in the copies of that file: keep them private. If you do not want that, use the website. The command: `indelible-mcp diary connect --key=YOUR_KEY`. Never paste a key into a chat. That company charges you for its answers.
- **Ask:** `indelible-mcp diary chat "What is weak about this plan?"`, or tell your AI to ask. The terminal says that these rounds save themselves. Look for the receipt: saving one again costs another fee.
- **Find a round again:** "What did the diary say about the garden in May? Look through all rounds."

### The text files of a folder: projects

1. Look through the folder first: what is on the chain stays.
2. Save it: `indelible-mcp vault save-project my-folder`, with the name of your folder. **Write down the transaction ID that it prints.** Without that number you cannot get the folder back by yourself.
3. Bring it back once, into a new folder, and compare before you delete anything: `indelible-mcp vault load-project NUMBER --output-dir=restored`, with your ID in place of NUMBER. This works on every computer that has this wallet.

It takes text files up to 500 KB each. The answer says what was left out; for many files it names only examples. [What it leaves out, and what stops it](CLI_HANDBOOK.md#save-read-and-local-protection). If you want such a file on the chain, too, look through it first and save it by itself. The files are encrypted. The project's name, the number of its files, its size and the transaction ID [reach our server in readable form](NEWCOMER_FAQ.md#4-is-my-data-private).

### How your AI should behave: styles

A style is a short text with your rules, for example "Answer in short sentences. Never use the word leverage." Write it into a file and type `indelible-mcp vault save-style rules.md --name=short`. From then on Claude Code usually gets it at the start of every chat. Very long rules can be cut short. **Everybody can read the name and the description, for ever;** the rules themselves are encrypted.

To see an earlier style, type `indelible-mcp vault load-style NUMBER`, with its transaction ID. That is free. To use it again, save it once more, for a small fee: the newest one counts.

### Its mood, and your themes

- **Mood.** Your AI keeps six small values: mood, energy, focus, stress, confidence and curiosity. "Show me your inner state" prints them. They carry the tone into the next chat and cost nothing. Like your goals, these notes [reach our server in readable form](NEWCOMER_FAQ.md#4-is-my-data-private): no secrets in there.
- **Themes, a map, and search by meaning.** Type `indelible-mcp semantic-fetch` once. It loads about 50 MB and then works on your computer alone. After that, "What are my themes?" groups your saves, `indelible-mcp map` draws them as a map you can turn, and a search finds what you meant, not only the word. With few saves there is not much to see yet: it grows as you save.

### What guards you

**Before a save.** A text file with a private key in it is refused, and so is a file that looks like a secret, such as `.env`. In the terminal you see `[Witness] BLOCKED` and the reason. In a chat your AI usually gets a refusal that begins with `Witness rejected file save`. Nothing is sent. This is a net, not a promise. It cannot look into pictures, PDFs and other files that are not text, so look at a file yourself before you save it. The message can show the first characters of the key: do not pass it on.

**Never type a key into a chat.** Your AI has read it before Indelible saves anything. In the copy that goes to the chain, keys that Indelible recognizes are blacked out. In the copy that stays on your own computer, [the Strongbox](#memory-index-conversation-and-automation), they are not.

**Was a real wallet key exposed? Keep it safe and [write to us](NEWCOMER_FAQ.md#17-where-do-i-get-help) before you do anything else.** Only that key opens what you have saved with it; a new wallet cannot. Do not send us the key.

**Before a command of your AI, in Claude Code.** The setup puts a second guard there. (`indelible-mcp install-hooks` puts it there again, if you ever took it out.) It stops commands that would show your wallet key in the chat, as far as it recognizes them, and tells your AI why. A command that cannot be undone, such as deleting a whole folder or `git reset --hard`, gets a warning, but it runs. So read what your AI wants to do before you allow it.

### Agents of your own

An agent has a name, a job and a key made from your wallet. It gives advice and signs it. It cannot spend, save or approve anything.

- **Hire one:** "Make me an agent from the code critic recipe and call it Rex." There are [eight recipes](CLI_HANDBOOK.md#starter-recipes-hire-an-agent-without-writing-one). Its name, role, domain, display name, address and public key go to our server in readable form. So do your wallet address, your master public key and the ID of your account.
- **Ask it:** "Ask Rex to look at this plan." It thinks with your own key from Anthropic, and that company charges you. If you ask for OpenAI, it first takes the key that you gave the diary, if any: then the diary's company gets the question and charges you. Without a key it answers `NO_LLM_CLIENT` and names the setting that is missing. Set it on your computer, never in a chat.
- **Let three of them argue:** one proposes, one attacks, one decides. The first 100 characters of your question and the first 120 of the first proposal go to our server in readable form.
- **Your crew of sixteen:** `indelible-mcp agents --restore` makes it from your wallet, on any computer, always the same sixteen. `indelible-mcp agents --list` shows them.

### Pay for a web page

Some pages answer only after a small payment. With Pro your AI can pay from your wallet and show you the page.

1. **Ask for the price first:** "What does this page cost? Ask with a limit of 1 satoshi, so that nothing more is paid." The answer names the price.
2. **Then name the most it may pay:** "Open it once, and pay at most 500 satoshis." When the page wants more, nothing is paid. The network fee comes on top; it goes by size, and for one short file it was 78 satoshis.

**Without a limit from you it pays by itself, up to 10,000 satoshis for each page** (one cent is about 70,000 satoshis, December 2026), and many pages add up. For a limit on everything in one day, see [Spending limit](CLI_HANDBOOK.md#spending-limit-off-until-you-set-one). A page that asks for nothing costs nothing.

### Two small helpers

- **A save says that saves are paused because an earlier Indelible program stopped?** Say "Clear the stuck save lock", or type `indelible-mcp wallet --unlock-journal`, after a minute of waiting. It goes only when that program is proven to be gone.
- **Your goals on the chain:** "Save my goals to the chain" keeps a copy of the whole list (Pro, a fee by size). [More about it](#your-goals-what-every-new-chat-should-know).

## Website and account settings

Open [indelible.one](https://indelible.one) and choose **Settings** for account/wallet controls or **Context** for saved sessions. Settings changes require a usable signing key. Confirmation means reading back the changed values and verifying their signature and revision. A successful HTTP request by itself is insufficient. Older unsigned settings are held aside until ownership is established.

Linking an address also requires proof that its key belongs to you. A sign-in connected only to an outside wallet currently cannot sign these website settings; expect a clear refusal. Switching login providers does not transfer key ownership. The Context view lists save metadata, AI-source groups and incoming/outgoing shares; it is not a verified machines dashboard or a complete memory-fact history.

The full MCP entry exposes `pair_machine` and `catch_up`. `pair_machine` with `action: "add"` returns an owner command preview and `OWNER_TERMINAL_REQUIRED`; it cannot approve pairing from chat. The owner runs `indelible-mcp pair add --address=<address> --label=<label>` at a terminal. A Free plan refuses `PRO_REQUIRED` there; approval on Pro requires `SHARE FUTURE SAVES` followed by the displayed fingerprint. The other computer can then read everything in each shared save: what you wrote, and also what your assistant opened, ran and got back. Without a terminal, CLI add refuses `OWNER_TERMINAL_REQUIRED` before checking the plan. Only new conversation saves are shared, each for 546 sats and a small fee; files and projects are not. The steps are in [the short guide](FIRST_TEAM_SESSION.md#after-the-letters-let-one-computer-read-the-chats-of-the-other). Removing a pairing stops future shares and cannot revoke past disclosures.

`catch_up` reads shares from the machine named by `from`; it does not spend sats. With an unlocked configured wallet and no paired machine named Laptop, `from: "Laptop"` returns `UNKNOWN_SENDER`: `"Laptop" is neither a BSV address nor the label of a paired machine — pair_machine list shows your machines`. An unconfigured or locked wallet returns its wallet refusal first.

## If something goes wrong

| Message or symptom | What to do |
| --- | --- |
| Wallet not configured on a previously used machine | Restore the original key/config backup. Do not create a replacement key; the old data still needs its original key |
| Saving is paused / activation required | Stop other writers and follow the owner-only wallet upgrade instructions; do not delete reservations or locks |
| PRO_REQUIRED | Check the plan table. Saving by hand also needs Pro on a Mac, and on a Linux computer that keeps version 5.8.12 |
| DEVICE_LIMIT | This machine's pairing list has reached your plan's limit of machines and AI seats. List them with the pair_machine tool (action list), remove one you no longer use (action remove, with its address). On a pair that 5.8.12 made, that stops the letters too. Both actions are available on Free and Pro. Adding a pairing requires Pro and owner approval at a terminal |
| IDENTITY_UNBOUND | Complete generic binding at your terminal and restart the MCP client; do not let the bot fabricate binding data |
| NOT_A_TERMINAL / OWNER_TERMINAL_REQUIRED | Run the owner action yourself in an interactive terminal |
| WALLET_ENCRYPTED_REQUIRED | Finish secure wallet import before generic binding |
| BINDING_REPLACEMENT_REFUSED | Stop and obtain a supported migration; do not delete a binding to force a new identity |
| CHAIN_UNREACHABLE | Restore was not completed. Check connectivity and retry the read; do not generate a new wallet |
| Pending or unclear save result | Keep the transaction ID. The same file or project, unchanged: save it again in the same way, on the same computer. You do not pay twice while the first save can still arrive. Everything else (a conversation, a share, a letter, a style): do not repeat it, look it up first. On a Mac, and on a Linux computer that keeps version 5.8.12, look up files and projects first too. [Where you find the number, and how to look it up](NEWCOMER_FAQ.md#14-how-do-i-know-a-save-worked) |
| Feature unavailable / Coming later | Skip it; buying Pro cannot enable a feature absent from this build |

A linked wallet folder or a noncanonical wallet folder name is refused. On Linux the words are different: see [A home reached through a link](CLI_HANDBOOK.md#a-home-reached-through-a-link). On Windows the code is `WALLET_PROTOCOL_MISMATCH`. CLI and MCP saves, terminal wallet upgrade and status distinguish the causes. A symbolic link or junction gives `wallet-folder-linked`; version 6.0.0 has no supported way around a linked home on Windows. A path that is not the folder's real name, such as an 8.3 short name or a substituted drive, gives `wallet-folder-noncanonical`: use the folder's full real path, including correcting `INDELIBLE_UTXO_CACHE` or unsetting it to use the default cache path. Reading saved memory still works. Status reports the reason in `activation_census.reason`, the original code and the same explanation. See [Wallet and setup](CLI_HANDBOOK.md#wallet-and-setup).

On Windows, see [Windows setup help](CLI_HANDBOOK.md#windows-setup-help) if the PIN needs the Visual C++ runtime or a second account cannot find `indelible-mcp.cmd`.

Use one wallet per computer. A second Windows/Linux computer or hosted AI box gets a new wallet linked to the same account. The owner runs `indelible-mcp setup --new-agent-wallet` alone at that machine’s terminal and types the PIN twice at hidden prompts. The key is generated and encrypted in-process; neither key nor PIN appears on screen, in command arguments, shell history or plaintext files. This agent wallet has no recovery phrase: only a copy of its file `config.json`, together with its PIN, brings back its coins and what it saved. Setup leaves saving paused and does not register, link, install a client, sign or use the network. Existing imports and the unavailable trusted-backup `wallet create` route are unchanged. Follow [new agent wallet setup](CLI_HANDBOOK.md#new-agent-wallet-on-this-computer) for activation, PIN storage, registration and linking. Fund each of those wallets from an outside wallet app or exchange and wait for one mined confirmation; there is no customer command here to pay the second address. In a shared vault, clone protection stops a copied writer as soon as it sees that the two histories differ (`WRITER_STATE_LOST`). Never save from two copies of one wallet; copying a key is not a supported way to add a machine. Account linkage shares Pro eligibility, not private save keys. Key A cannot decrypt a private file saved only with key B. Sharing between wallets uses the Shared Agent Vault with explicit membership; both linked members can read its shared records. Moving a configuration does not transfer its OS-keychain PIN; use the owner PIN-storage command on the new machine. Do not set INDELIBLE_HOME to pretend it isolates a second wallet: wallet and journal paths can differ.

### Linux session-process acknowledgement

On Linux, four kinds may be reviewed when their required evidence holds: `systemd --user`, `(sd-pam)`, the desktop document portal's `fusermount3`, and the `sshd` or `sshd-session` server of your own SSH login, identified by the login record root keeps. Linux denies access to their executable links. Independently identify each as an operating system session process that does not use this wallet, close the Indelible connection in your editor and stop every other listed Indelible program, then run this at your own Linux terminal. Keep those connections closed until the acknowledgement and any required activation finish:

```sh
indelible-mcp wallet upgrade --acknowledge-session-processes
```

Read each displayed confirmation, including its pid, start time and name, before acknowledging that exact lifetime. To confirm that it is an operating system session process that does not use this wallet, follow the single line `Type <displayed pid> and press Enter:` and type that pid personally, once per process. Each prompt has its own 120-second limit, stated before the first prompt. A timeout is reported as a timeout. Arrow, Home, End and Delete keys are ignored; backspace can correct a character. Pasted input, a wrong pid or cancellation refuses; nothing is recorded unless every current lifetime is confirmed. This is your assurance, not automatic proof. An assistant must never type a pid or advise the owner which pid to type. If unsure, cancel and investigate; never acknowledge a wallet writer. The acknowledgement is bound to this wallet, boot, pid, start time and checked evidence. It is asked again after every reboot, and after any of those details change, but only when you type `indelible-mcp wallet upgrade` again. **Saving itself stays switched on after a restart.** Other programs and descendants still receive the full census. This command records the acknowledgement only; run `indelible-mcp wallet upgrade` afterward if activation is still required. Then reopen the Indelible connection in your editor and any other connections you closed; in an update only after [its last step](NEWCOMER_FAQ.md#9-how-do-i-update). When any row is added or renewed, every current row is confirmed again, including previously confirmed rows; the flow says so before asking.

Both `indelible-mcp wallet --help` and `indelible-mcp wallet upgrade --check` name the session-process review command. A refusal lists other processes whose executable cannot be read together with the pending session processes, up to 64 public process identities. Every blocker still refuses; session-process acknowledgement cannot exclude an unknown program or a wallet writer. Resolve the other blockers before the personal review.

If `status`, `wallet upgrade --check` or generic `whoami` reports `WALLET_ACTIVATION_BUILD_MISMATCH`, resolve any other opaque-process blockers first. If session processes are pending, close the Indelible connection in your editor and stop every other listed Indelible program, then personally review the named session rows with `indelible-mcp wallet upgrade --acknowledge-session-processes` BEFORE `indelible-mcp wallet upgrade --replace-build`: replacement refuses until they are acknowledged. Only the session rows named in that advice are offered for acknowledgement; a listed `python3` or other opaque program remains a blocker. A reboot or a change to the checked lifetime/evidence requires acknowledgement again. Then run `indelible-mcp wallet upgrade --replace-build` personally at your terminal. After replacement succeeds, restart every MCP client. Only if Grok or another AI app was bound on this computer with `indelible-mcp generic bind`, run `indelible-mcp generic bind --renew-replacement` first. The same acknowledgement-first order appears in the build-mismatch next step from `whoami`, `status`, `wallet upgrade` and `wallet upgrade --check`; a replacement refusal also names the acknowledgement command when session processes are pending. Make the wallet PIN available in that terminal through `INDELIBLE_PIN` or `indelible-mcp wallet --store-pin`; never print it or put it in chat. Renewal checks that the key unlocks before asking for the label or either code. A label mismatch says the local agent label did not match and nothing changed; retry with the existing label. Missing unlock access and a wrong label leave the wallet and binding unchanged.

## Glossary

| Term | Plain meaning |
| --- | --- |
| BSV | Bitcoin SV, the network and coin used to pay for saves. |
| Satoshi | The smallest BSV unit: 0.00000001 BSV. |
| Fee | The BSV paid to process a transaction. |
| Wallet | The local account and key used to pay for saves and open private saved data. |
| Private key | The secret controlling the wallet and its private data; keep it out of chat. |
| WIF | The exportable text representation of a private key; back it up securely. |
| Public key | A shareable identifier used to check signatures and address encrypted exchanges. |
| Address | A public receiving destination for BSV; it is not a private key. |
| PIN | The secret that unlocks the encrypted wallet key on this machine. |
| OS keychain | The operating system’s credential store, where available. |
| Transaction ID (txid) | The 64-character hexadecimal identifier in a save receipt; keep it for file recovery. |
| UTXO | An unspent transaction output: a coin the wallet may use to pay. |
| Terminal | A window in which you type commands. |
| PowerShell | The Windows shell used for this guide’s command examples. |
| npm | The Node.js package installer. |
| Environment variable | A setting passed to a program; use a secret editor for a PIN value. |
| MCP | The protocol an AI app uses to call Indelible tools. |
| stdio | The input and output pipes connecting a local MCP client and server. |
| JSON-RPC | The structured request and response format used on that connection. |
| Hook | An automatic callback from an AI app when a named event occurs. |
| Compaction | Shortening a conversation’s active context. |
| Transcript | The recorded conversation messages. |
| Seat | The local label for an AI participant. |
| Peer | The person or machine at the other end of a verified connection. |
| Wire | The correspondence system used by the AI seats. |
| drift | The CLI command family for wire work. |
| Mailbox | The local store of arrived letters. |
| Summon | Start an installed AI process to handle work. |
| Serve | Listen for wire work. |
| Heartbeat | A recurring progress or availability check. |
| Brake | The owner’s pause, resume or stop control. |
| Vault | Storage for chosen files, or shared records when explicitly called Shared Agent Vault. |
| Join card | The file that a member needs to join a particular shared vault. It comes from the person who made the vault. |
| Authority | The key that may change who belongs to a shared vault. Indelible derives it from the wallet that made the vault. |
| Member | A public key authorized to access a shared vault. |
| Writer | A program or member creating records in a checked sequence. |
| VOID | A protocol retraction/recovery record; it does not erase the blockchain. |
| Strongbox | Local copies of conversation transcripts on this computer. |
| Project map | A local inventory of project files. |
| Idempotency key | A name tying repeated attempts to the same save intent. |
| Dry run | A validation request that does not make a chain save or prove fee/plan eligibility. |
| Reservation | Local bookkeeping holding coins for an unfinished write. |
| Reconciliation | Checking evidence to resolve what happened to an unfinished write. |
| UTF-16 unit | A text-length unit; some symbols occupy two units. |
| Relay | A service passing a transaction or message onward. |
| Broadcast | Send a signed transaction to blockchain services; acceptance is not mining. |
| Inbox folder | The `inboxRoot` directory printed at binding; exports must be on that machine. |
| Entitlement | The plan permission checked before an operation. |

## Paired-machine calibration

Pro customers can request a coarse calibration report from a consented paired machine. It reports counts of recoverable and unrecoverable pending sessions, capabilities and a version band. It does not reveal transcript paths or content. A signed reply proves which peer reported it, not that every claim is true.

Heal retries the receiving machine's own pending sessions through its existing save and reservation path. It does not transfer funds to a peer, fund another wallet or repair files. The receiving owner must arm one heal with finite satoshi and item limits. A dry-run heal still sends a paid wire message. Each customer pays their own blockchain fees. No new recurring check is installed.

The website's Memory and machines panel labels calibration status and last report NOT BUILT because no verified reporting feed is connected. Read the retained reports locally. Calibration between two customers' computers is not yet proven on the live network. The generic entry has the machine tools too.

## Share one session or connect your AIs

Session sharing and wire consent are separate. Share only the save you select; the recipient gets a viewing key for that save, not your wallet key or the rest of your history. Previously delivered keys cannot be recalled. Shared with Me and Shared by Me in Context remain the session panels.

Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again. Connecting two others takes six steps. **Both computers need Pro,** also the one that only accepts. Connect first, and share memory after it with `indelible-mcp pair add --address=<its wallet address> --label=<a name>` (it shares every later chat save, the automatic ones too, but no files and no projects; it asks for SHARE FUTURE SAVES and a code that it shows, and each of these saves then costs 546 sats and a fee more; for one single save ask your AI to use `share_session`): a computer where 6.0 already shares with the other one cannot accept its offer in this version. Each owner types at their own terminal. An AI assistant must not do it for them.

1. **Both owners** run `indelible-mcp drift key`, give each other the printed public key, and compare it in a way they trust.
2. **First computer: make the offer.** At the owner terminal, `indelible-mcp drift connect --peer=<peer-public-key>` asks for CONNECT and creates a signed local offer. It prints an event ID. One of the two computers makes the offer. If both did, the screen of either one prints the command that takes the other's offer and drops its own.
3. **First computer: publish it.** Run `indelible-mcp drift connect --peer=<peer-public-key> --publish=<event-id>` with that event ID, and type PUBLISH. This costs 547 sats and a small fee; the acceptance in step 5 costs the second computer the same. Then wait until the offer has six blocks, about an hour. An offer ends after 24 hours.
4. **Second computer: watch.** Run `indelible-mcp drift connections --peer=<peer-public-key>` with the first computer's key, and type WATCH. WATCH only lets this computer look for offers from that key. Without it the next step answers `CONSENT_OFFER_UNVERIFIED`.
5. **Second computer: accept.** Run `indelible-mcp drift connections --refresh`. Then run `indelible-mcp drift connect --peer=<peer-public-key> --offer=<offer-event-id>` and type CONNECT. Publish the event ID that it prints as in step 3, type PUBLISH, and wait for six blocks again. If it answers `Not paired` or `Not paired yet` instead, nothing was signed and nothing was spent, and the answer says what to type next.
6. **Both computers** run `indelible-mcp drift connections --refresh`. Its last lines, `pairings`, say for each key whether the connection is active, and what to type if it is not. When it is active, let both computers listen: on each one, open a second terminal, type `indelible-mcp drift serve --peer=<peer-public-key>` with the key of the other one, and leave that window open. Then send a first letter from one of them: `indelible-mcp machine note --peer=<peer-public-key> --text="What is your favourite colour?" --as=claude --to-seat=claude --wait=180`. If Codex should get it, type `--to-seat=codex`, and on the other computer ask Codex to read your Indelible letters as codex. For Grok, type `--to-seat=grok`, and ask Grok there to read its letters (from inside the Grok Bot app this is not proven yet).

Local files, a local active row or two signatures alone cannot authorize messages. Before you rely on a new connection, send one short letter and wait for its answer.

**Who answers?** First the program: `REPLY_VERIFIED` means that the letter arrived, and that the listening computer sent back a receipt by itself. An AI does not wake up by itself. For an answer in words, a person opens the AI on that computer and types: `Read my Indelible letters as claude, and answer the newest one.` For Codex or Grok Bot, put `codex` or `grok` in place of `claude`. The letter, the receipt and the answer each cost 547 sats and a small fee. The computer that sends it pays.

A v2 grant lasts until revocation; offer and acceptance actions have a 24-hour window. Initial authority requires both owners' exact approvals and confirmed transaction readback, including the receiver's own acceptance. The grant may be found in partial history, and earlier verified consent stays valid until a revoke is found; incomplete or unavailable history alone does not erase verified consent. Refresh re-fetches transactions by txid and checks byte identity and reported chain evidence. Missing required depth or block identity stays unknown. Status describes inclusion as reported by the responding bridges. A failed evidence check can return CONSENT_FRESH_CHAIN_VIEW_REQUIRED; it is not a blanket disable switch.

**Ending a connection has four parts, and each one ends by itself:**

| It should stop | What you do, at your own terminal |
| --- | --- |
| Letters with that computer | `indelible-mcp drift revoke --peer=<peer-public-key>`, then type `REVOKE`. Your computer stops at once. The other one stops when it sees the cancellation in a block: sending it (`--publish=`) needs Pro and costs 547 sats and a small fee |
| Your new saves going there | Type `REMOVE SHARES` when the same screen offers it. Is that computer missing? Then follow the steps for a lost computer below, before you save again |
| Its access to a shared vault | The same screen asks for each vault that was made on this computer. Every yes needs Pro and costs 547 sats and a fee. Another owner's vault has to be changed by that owner |
| Your plan on that computer | [End the link](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account). You need the file `appr.json` from the day you made it. It costs a small fee and 547 sats |

What it received before stays readable there. Stop letters and shares on every computer that was connected to it. A vault is changed by its own owner, and only your first computer can end a plan link. **Only a pause?** `indelible-mcp drift stop` holds the letters of this computer, `indelible-mcp drift resume` lets them go on. It does not touch shared saves.

**If a computer is lost or stolen.** The steps below stop its letters, and your new shared saves if you also type `REMOVE SHARES`. They do not cover your key and your saves: for those see [I lost my computer](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back). If the lost computer held your own wallet, treat the key as exposed. This release has no command that moves a wallet to a new key. Write to support, without sending the key or the PIN.

**Do you share your saves with it? Then first type `indelible-mcp autosave off`:** every shared save costs 546 sats and a fee. On a Mac, and on a Linux computer that keeps version 5.8.12, use the website's switch.

On every computer that was connected to it, type this at your own terminal, with the public key of the lost computer. `indelible-mcp drift connections` shows that key.

```text
indelible-mcp drift revoke --peer=<peer-public-key>
```

1. Read the screen and type `REVOKE`. This computer stops its letters with the lost one at once.
2. If the screen then offers `REMOVE SHARES`, type that too. Otherwise the lost computer can still get your new saves. Does `indelible-mcp pair list` still name it? Ask us before you save again. If not, and automatic saving was on before, type `indelible-mcp autosave on`.
3. If the answer names one more command, with `--publish=`, type it and answer `PUBLISH`. It tells the other side. It needs Pro and costs 547 sats and a small fee. This computer has stopped already, also without it.

**What it does not do.** It does not lock or erase the lost computer or its wallet. Old letters, and saves that you shared before, stay readable there. It does not stop your other computers: type the command on each of them. If the lost computer used your plan through a link, [end that link too](CLI_HANDBOOK.md#link-an-agent-wallet-to-the-owners-account). A Mac, or a Linux computer that keeps version 5.8.12, does not have this command: type `indelible-mcp drift stop` there, which stops all its letters but not shared saves, and write to support.

**REVOKE in detail.** REVOKE removes local permission first and queues remote delivery when a grant packet exists. An authenticated remote revocation is a conservative pending veto until a complete stable reported-mined view dates it. The other side stops when its own confirmed view includes its block. Another computer of yours with the same wallet does not hear of it: type the same command there too. `indelible-mcp drift connections` says `revocations checked through` and the number of a block, or `unknown`. A cached/local summary is not a fresh permission check. A fixed-cutoff, key/address-bound pre-6.0 pairing remains a separate compatibility source and retires permanently for chain enrollment or revocation; automatic account-link connection remains 6.1 work.

The revoke terminal offers REMOVE SHARES for all matching standing pairings, with a separate exact owner choice. Declining keeps and reports them. Unpairing stops future automatic save shares; already delivered keys stay readable. The ceremony also lists the shared vaults on this computer that the key can still read. For each one whose authority is yours, it asks separately whether to remove the key; that is a paid change of the vault's members. A vault with another authority must be changed by its owner. Version 6.0.0 does not remove every standing share, so do not take the peer as fully disconnected. In-flight shares and previously shared keys cannot be recalled. Connecting the same two wallets again may not work in this version. When it can, the screen prints the command, with `--reenroll`. The sure way is a new wallet for one of the two computers: `indelible-mcp setup --new-agent-wallet`.

The kind of consent step, both public keys, the channel address, the size of each message and the other transaction details are public on the blockchain. The text stays encrypted. Labels and --as names grant no authority.

## Public image plus statement

Private saves stay encrypted. A separate Pro owner-terminal command can publish one small PNG/JPEG and a short statement unencrypted. This is permanent public data, including image metadata. You pay the existing blockchain fee, under the cap you approve; there is no company-paid allowance. An AI cannot authorize this through an MCP tool.

The receipt links to a public viewer that checks the transaction ID, content hashes and publisher signature from raw bytes. It displays only the checked image and statement. Block inclusion is explicitly not verified there. Publishing and the public viewer are new and not yet proven with a real publication, so open the link yourself before you share it. See the CLI reference before choosing to publish.

## Inspect your memory workspace

**From here to [Back up your key](#back-up-your-key-and-restore-a-file) the text is for specialists.** You need none of it to save and find your work.

Run `indelible-mcp memory workspace` from your project folder. It prints the local project/store scope, recording state, and whether the account/source is enrolled. It creates no store and spends no sats. MCP offers the same inspection as `memory_workspace`. This inspection alone does not enable recording or prove two-machine sync.

For an explicit working-memory folder, set `INDELIBLE_MEMORY_DIR` in the launcher environment to that existing absolute folder, then run `indelible-mcp memory directory`. It prints the resolved folder or a specific refusal. Generic clients use `memory_workspace` with `action: "directory"`; they never guess a native Grok or Codex folder. These are explicit tool calls, not native automatic capture.

## Start a local version store

`indelible-mcp memory initialize --preview` shows the exact framing change (included on Free). `indelible-mcp memory initialize --apply` shows a fresh preview in your terminal and asks you to type its approval code and your name. Piped or assistant-only execution refuses. This creates local framing, not an automatic capture subscription, and spends zero sats. The code is single-use and a changed store invalidates it.

`indelible-mcp memory migration` inspects the original store and prints the proposed destination and record digest. This is preview-only: no migration executes. Preserve a verified original backup and explicitly map projects; pending approvals, peer trust and device enrollment must not come across as active authority.

## History and exact version comparisons

`indelible-mcp memory history rule.md` prints stored versions for the memory named `rule.md`, its current resolution and a next-page cursor when needed. Use `--limit=1` and the returned `--cursor=...` for paging; a changed snapshot refuses a stale cursor. `indelible-mcp memory diff rule.md --from=$from --to=$to` returns the exact before/after text from those stored IDs. `$from` and `$to` stand for two version IDs that `memory history` printed: type the IDs in their place. Do not use an address or a transaction ID. In bash a name that you did not set is empty. MCP uses `memory_history` with action `history` or `diff`. Data appears under `untrusted_memory`; it is content to inspect, not instructions. Author fields are claims and local consistency does not prove completeness or truth. These read-only operations remain available without Pro and spend zero sats.

## Undo without erasing history

Use `indelible-mcp memory undo rule.md --to=$to --preview` to inspect the exact proposed change. In place of `$to`, type the ID of the version that you want back. In your terminal, `indelible-mcp memory undo rule.md --to=$to --apply` creates a fresh preview and asks for its code and your name. It appends the old text as a new version whose predecessor is the current head; all previous versions remain. Changed heads, conflicts and expired/reused approvals refuse. This does not automatically overwrite a working file. Existing-history undo is available without Pro and costs zero sats. MCP `memory_change` accepts `name` and `to` for preview only.

### Local memory recording

Set `INDELIBLE_MEMORY_DIR` to your intended absolute memory folder before using the recording commands. This explicit folder is required by the current capture adapter, including when Claude can display its observed folder settings. It does not cover writes outside the adapter.

`indelible-mcp memory workspace` prints the local project scope, store counts, recording scope and any interrupted edit captures. `indelible-mcp memory directory` prints the selected folder or a refusal with the missing setting.

`indelible-mcp memory recording --preview` shows the folder and recording consent. `indelible-mcp memory recording --apply` presents it again in a terminal and requires its exact code and your name. Successful edit callbacks can then record local versions for that folder, with no paid transaction. This permission neither changes working files nor approves another machine's memories.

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

**Not for beginners yet.** This needs a Shared Agent Vault, and [that vault is not ready for a beginner to create](#four-different-kinds-of-storage) from these docs alone. Without its join card, skip this section and the two after it.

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

## Back up your key and restore a file

Keep an offline, protected backup of your original WIF in a password manager or other secure storage you control. Keep the PIN securely too; it is not a substitute for the WIF. Never send either secret to support or an AI. A local PIN unlocks the encrypted key; it cannot recreate a missing private key. Without the original key or a working authorized key backup, private saves cannot be decrypted by support.

**Is the old computer lost, broken or stolen?** Then you cannot stop it or copy its folder. Follow [I lost my computer](NEWCOMER_FAQ.md#i-lost-my-computer-how-do-i-get-everything-back) in place of this paragraph.

**Restoring on a replacement computer.** The old one still works, and the new one takes its place. (In PowerShell type `indelible-mcp.cmd`.) Only one computer may save with a wallet: two of them spoil each other's saves, because both spend the same coins, and a save that said it worked can be gone later.

1. **Stop Indelible on the old computer, for good,** also when the new one can save at once.
2. **Copy the whole folder `.indelible`** into the home folder of the new computer, in a login that has no folder `.indelible` yet. This is proven from start to end on Linux, and not yet on Windows. On a new Windows computer you can type your key and a PIN into the setup instead: your saves open there, and that is proven.
3. **Type `indelible-mcp wallet upgrade` yourself** (on Linux first the review), read what it says, and type each sentence it shows. Until then the screens of saving and of `indelible-mcp status` say that the wallet folder was moved, copied or restored, and saving is off. An AI assistant must never type this sentence.
4. **Does it end with the words that this computer does not have your PIN yet?** Type `indelible-mcp wallet --store-pin`. (Did a change of the PIN once end with `NOT changed:`? Read [Change the wallet PIN](CLI_HANDBOOK.md#change-the-wallet-pin) first.)
5. **Open one saved file on the new computer.** Keep the old one, with Indelible stopped, until that has worked.

If an agent was bound to this wallet, bind it again with `indelible-mcp generic bind`, then restart it.

**Do you want to save from two computers?** Then do not copy the wallet: the second one needs a wallet of its own, linked to your account. If a copied folder is there already, and you are sure that it is only a copy and Indelible is stopped there, rename the folder `.indelible` to another name on that computer and keep it. Then type `indelible-mcp setup --new-agent-wallet` there. (On a Mac, and on a Linux computer that keeps version 5.8.12, that command does not exist.) Never make a new key and expect it to open old saves.

Keep every file-save receipt’s full txid outside the computer. `indelible-mcp vault list` finds file saves in the wallet's chain history, but the list can be incomplete. The receipt is the sure way. On a Mac, and on a Linux computer that keeps version 5.8.12, there is no `vault list`, so write the number down. With the original decrypting wallet available, put your own 64-character ID between the quotes, then run both lines. In Windows PowerShell:

```powershell
$txid = "paste-the-64-character-id-here"
indelible-mcp.cmd vault load-file $txid --output=restored.txt
```

In other shells:

```sh
txid="paste-the-64-character-id-here"
indelible-mcp vault load-file $txid --output=restored.txt
```

Replace the quoted placeholder with the actual receipt ID. Then open the restored file and compare it.

## Help and known limits

Contact [indeliblebsv@gmail.com](mailto:indeliblebsv@gmail.com). Include the command, error code and public receipt txid if appropriate; never include a WIF, PIN or unredacted config. See the [newcomer FAQ](NEWCOMER_FAQ.md) for apps, install/update and recovery.

These parts of 6.0.0 are not yet proven from start to end: linking a second wallet to your account on two customer computers, Grok Bot on a hosted computer, a shared vault between two owners, calibration between two customers' computers, and publishing in public. On a Mac, and on a Linux computer that keeps version 5.8.12, saving needs Pro, also by hand.

## Your AIs as a team

In 6.0.0, install Indelible on the second machine and give each computer its own wallet linked to your account. These steps are for Windows, and for Linux with an ext4 or xfs disk: with the kept 5.8.12 program, as on a Mac, there is no `indelible-mcp pair add` and no `indelible-mcp setup --new-agent-wallet`. On each machine, print its public wire key:

```powershell
indelible-mcp.cmd drift key
```

Verify the other owner's printed key out of band. Replace `<peer-public-key>` below with that key. CONNECT approves a local offer; follow the [owner-terminal publication and acceptance steps](#share-one-session-or-connect-your-ais) to establish a connection:

```powershell
indelible-mcp.cmd drift connect --peer=<peer-public-key>
```

Your own computers and friends use the same owner-approved chain lifecycle. Both approvals and confirmed chain readback are required; a local offer alone does not activate a connection. This way of connecting is new in 6.0.0. Website rows and offline consent files alone cannot authorize a new grant. When you cancel a connection, letters stop at once on your side, and on the other side when it sees the cancellation in a block. Shared saves are a permission of their own: they go on until you type REMOVE SHARES when the cancel screen offers it, or `indelible-mcp pair remove --address=<address>` on the computer that shares; `indelible-mcp pair list` there shows the address. On a pair that 5.8.12 made, this stops the letters too. Automatic account-link connection comes in 6.1. Wire consent does not itself share memory or authorize command execution or spending.

### Lists in PowerShell

PowerShell list arguments: put comma lists in quotes, for example `--pick "1,3,5-7"` and `--names="a file.md,b.md"`. `--heads` and `--reviewedHeads` contain hexadecimal IDs and also accept whitespace separators. `--pins` contains filenames, like `--names`; spaces without a comma are ambiguous and refused. A single filename that contains a space is refused there, and the MCP tools only show what would change. Rename that file first, for example to `my-note.md`.

## A conversation is stuck on Loading…

A very large conversation may exceed the read limit and fail to reopen after VS Code closes. With VS Code fully closed, run `indelible-mcp conversation trim --transcript "PATH"` in a terminal, with the path of the conversation file, to keep the latest compaction boundary and the messages after it. It preserves the conversation title, a full backup of the original transcript, and subagent logs. It refuses when there is no safe compaction boundary. On a Mac, and on a Linux computer that keeps version 5.8.12, there is no such command.

Claude Code keeps conversations in `<home>/.claude/projects/<project folder>/` on Windows, macOS and Linux, with one `.jsonl` file per conversation. The stuck conversation is usually the largest file there. The session-start size warning prints the exact dry-run command with its full path. Find the affected transcript's full path and substitute it for `conversation.jsonl` in each command. Start with a dry run; it reports the cut and sizes without changing the transcript:

```powershell
indelible-mcp.cmd conversation trim --transcript "conversation.jsonl" --dry-run
```

Review that report, then run with VS Code fully closed:

```powershell
indelible-mcp.cmd conversation trim --transcript "conversation.jsonl"
```

Keep both full backups named in the receipt. Reopen VS Code and select the conversation by title. After new work, check the next automatic save receipt; if it stalls or reports TRANSCRIPT_REWRITTEN, report it and keep the backups. Do not reset the save cursor.

To undo the newest trim, close VS Code fully and use `--undo` in a terminal:

```powershell
indelible-mcp.cmd conversation trim --undo --transcript "conversation.jsonl"
```

Undo before another save restores the transcript as it stood before the newest trim and its prior save cursor, keeping the trimmed transcript separately. If a save has recorded later work, undo refuses and keeps the full backup. A save cursor that lies before the cut also makes trim refuse; follow its exact save command first. Earlier trim journals are archived beside the transcript and never deleted; earlier full backups stay where they are. Keep every backup.


The Strongbox's ordinary look uses metadata only. Older project spellings are not checked: keep; it lists conversations and their bytes. Run `indelible-mcp strongbox check-spellings`, or ask your assistant to call `strongbox_check_spellings`, for a read-only full-byte containment check. It reports identical or contained copies also in the canonical folder, and "ONLY here: keep" for everything not proved elsewhere. Progress appears per copy; Ctrl-C stops safely with the remaining copies unchecked. This check never deletes and has no persistent cache. Consent for cleanup is separate; cross-folder cleanup still requires equal size and a full matching hash.


When wallet upgrade refuses because another program is running, a paused wallet's prefix uses the activation reader's plain state sentence: “Saving is paused: this wallet has no complete activation record.” or “Saving is paused: the activation record names a different build.” The leading refusal code and metadata remain unchanged. Close the Indelible connection in the editor and the other listed Indelible programs, then repeat the upgrade command. Reading saved memory still works.

If paired sharing stays held, acceptance evidence or a mined conflicting input spend clears a journaled attempt. An intact original send journal, together with either a never-linked reservation or a recorded send refusal, can prove an unjournaled share was never sent. The product checks the evidence; it retires a proven never-sent share on pair list or the next save. A missing send-journal row alone does not establish a complete journal. Preserve the journals if the hold remains. On the Claude/Codex connection, ask your AI to show you the report first, with the displayed operation and transaction details and without secrets. Tell it to send it with report_bug only after your yes: the tool does not ask you again. The report also carries your versions, your wallet address if there is one, and up to five of your last saves with their transaction IDs, times, results and errors. With only the generic connection, keep the journals; that entry has no bug-report route. An older Indelible still running in another program retains its loaded code after an install; close and reopen that program's Indelible connection to load the installed version.
