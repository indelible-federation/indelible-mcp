# Changelog

**On Windows:** in PowerShell type `indelible-mcp.cmd` wherever this page says `indelible-mcp`, because PowerShell can block the short form.

## 6.0.0: what works differently for your saves

**On a Mac, and on a Linux computer that keeps 5.8.12:**

- **On a replacement Mac or a Linux computer that keeps 5.8.12,** use `load` with your original wallet key to read recent conversations from the chain before your first save there. After that, use `recall_context` for older conversations.
- **On those computers,** you can save a long conversation of plain text again, even if it takes several saves.
- **On both,** asking for help runs no command. On a Mac, `wallet upgrade` and `setup --new-agent-wallet` say they are unavailable.
- What you type while the AI works is saved with the conversation.
- After compaction, the AI gets this conversation’s last messages. Use `load_context` for more.
- Loading, editing and saving a style keeps your rules. Saving just the built-in rules costs nothing and leaves your style unchanged.
- Restoring a project leaves existing files alone and names them. Choose an empty folder to get every file.
- A partial save says how far it got and whether to save again.
- Large files use smaller parts. A project too large for one transaction stops before you pay.
- `vault save-project .` uses the folder’s name. Older projects named `.` come back in `project`.
- Saving an unchanged file or project again after an hour is a new save and is paid again.
- `save --session PATH` saves the conversation you name, and a project save says once which files your `.gitignore` names in a form that it does not apply.
- **On a Mac or a Linux disk that keeps the 5.8.12 way of saving,** Indelible now shows the version you installed when it checks for updates.

**On Windows, and on Linux with an ext4 or xfs disk:**

- **Saving the same file or project again** finds the earlier save and costs nothing, as long as nothing has changed. The receipt then says `0 sats`, and the day of the first save when it is known. It does not matter how you type the path of a file. In a project, a file with a new name or in another folder counts as a change. What an older Indelible saved can be paid for once more, the first time you save it again: older versions kept their copy for one day only.
- **Going back to an earlier version** of a file or project and saving it makes a new save, so that the newest save is what you have now. While the earlier save still waits for its block, it answers instead.
- **Saving a project says what it left out:** how many files and folders, the first of them by name with the reason, and the command that saves one file by itself. What is left out has not changed: files over 500 KB, pictures, PDFs, archives, sound and video, and folders such as `node_modules` and `build`.
- **Saved projects now appear in the website's list.** For that, each project save sends our server the project's name, the number of its files, its size and its transaction ID in readable form, as a file save already does for the file. The content stays encrypted.
- **A file or project save that the network refused, or whose answer was lost,** is not built and paid for a second time while the first one can still be mined. If your wallet has only one coin, your next save first sends the earlier one again. When the network takes it, both go through. Until it does, the next save has to wait.
- **A file too large for one transaction** is saved in several, each small enough for a standard Bitcoin node. Before, a full part was a little too large, and such a save could fail. Indelible first says how many parts there are, and about what they will cost. If such a save is cut off, saving the same file again goes on where it stopped. A large save that was cut off before the update starts from the beginning, and Indelible says so before it sends anything.
- **A project, a backup or a letter too large for one transaction** is refused before anything is paid. The answer gives the size, the limit and another way. A long conversation is saved in parts, as before.
- **A wallet of many small coins:** one save can use at most 24 coins. When that is not enough, the answer names the one payment that ends it.
- **Some saved files that did not load before load now.** Nothing has to be saved again.
- **A wallet folder whose path has changed,** because it was moved, copied or restored, says so and pauses saving. `indelible-mcp wallet upgrade` turns saving on again. Stop the old computer for good first.
- **A coin that waits says why.** `indelible-mcp wallet` and `indelible-mcp wallet --reconcile` give the reason in a sentence.
- **`indelible-mcp drift sweep`** keeps its signed transaction before it sends it, and finishes an earlier sweep before it makes another.
- **`indelible-mcp status`** says `stopped: your Pro plan is not active` when automatic saving has stopped for that reason.
- **`recall_context` and `diary_recall`** now say `could_not_fetch`, with a `code` and a `detail`, when a save could not be fetched. They said `not_on_chain` before. It does not mean that the save is missing.
- The website's switch for automatic saving does not reach version 6, so check with `indelible-mcp autosave status` and change it here with `indelible-mcp autosave on` or `indelible-mcp autosave off`. `off` also stops the save before Claude Code shortens a chat, and what it brings back afterwards.
- **Setup asks for a new PIN twice.** If the two differ, no key is saved.
- **A long list of saved conversations** no longer slows every command.
- **The answer of a conversation save can name an earlier transaction.** In rare cases a saved conversation was already in a block, and the network later shows it as lost. Indelible can then build that save again as a new transaction, while its answer still names the first one.
- **On Windows, an ordinary account that you only reach through ssh** cannot run `indelible-mcp wallet upgrade`: Windows gives it no list of the running programs. Run it once in that account's own desktop session.

**On every computer:**

- **If `~/.claude` or a project folder is a link,** saving in the chat picks up where the automatic save or the terminal left off, even after you move the conversation and point the link to its new folder.
- **A limit that stays until 6.0.1:** a wallet with more than 50,000 transactions lists only its newest 50,000 until 6.0.1.
- **A second limit that stays:** if Indelible is stopped just after it sent a part of a conversation, or cannot write down how far that save got, the next save of that conversation pays for that part once more.
- **A conversation can be paid for twice after a lost send.** If a save was signed and the network never got it, the next save sends it again, and then saves the whole conversation once more instead of only what is new. Files do not have this. Version 5.8.12 does the same. The cure is planned for 6.0.1. A conversation that version 5.8.12 sent just before the update can also be paid for once more, when its copy on this computer is gone.
- **A third limit that stays:** a file above about 9.9 million characters, once encrypted, is saved in parts, and the website opens only files that lie in one transaction. Open the others with the program: `indelible-mcp vault load-file`, or the `load_file` tool.
- **A fourth limit that stays:** when you revoke a connection, your own computer stops at once, and the other one stops when it sees the revoke. If a computer is lost or stolen, type the revoke yourself on every computer that was connected to it. A Mac, or a Linux computer that keeps 5.8.12, does not have that command: type `indelible-mcp drift stop` there and write to support.

## 6.0.0: what you can save on which plan

**On the Free plan you can save files by hand,** on Windows, and on Linux with an ext4 or xfs disk. On a Mac, and on a Linux computer that keeps version 5.8.12, saving by hand needs Pro. One measured save of a short file took 769 transaction bytes and cost 78 satoshis. On Windows, and on Linux with version 6, a Grok note or transcript is Free when you ask for it; you pay the fee. Every plan needs a usable wallet, completed activation, confirmed BSV funding and a reachable blockchain service.

## 6.0.0: Linux disks that 6.0 does not save on yet

- On a Linux computer whose Indelible folder is on a disk that 6.0 does not save on yet (btrfs, tmpfs, a container's overlay, NFS, ZFS and others), or in a home folder that the system reaches through a link, and passes the checks for an existing 5.8.12 wallet, `indelible-mcp` runs the preserved 5.8.12 program for reading and saving. `--version` and `--help` say so.
- `indelible-mcp-generic` now makes its disk check in the installed package. Before, the check's file was missing from the package.

## 6.0.0: Writer registration

- Indelible now checks the folder of its writer records, and the folders above it, before it writes there. If a check fails, it stops.

- A process that never published a writer record in its registry folder, while that folder is refused, now stays silent about its writer identity: its tool results no longer say the identity could not be registered, its save receipts no longer carry `writer_registration`, and people in another home on the same OS account are no longer paused with `WRITER_IDENTITY_UNVERIFIED` because of it. When the folder is refused, nothing is removed, so a record published before the folder was refused stays in place, and what follows from that record is still said.

- Saving now requires this process's own public writer record. Before a coin is reserved, the claim checks that the record this process published is still in place, unchanged, in a writer-public folder that passed these checks, where the reader other homes use can find it. If it cannot be verified, nothing is reserved and no coin is touched, and the save says: "Saving is paused: this Indelible process could not verify its public writer record. Check the .indelible folder in your account's home folder and its writer-public folder, then retry. Nothing was spent by this attempt."

## 6.0.0: Change-PIN result lines

- If Change-PIN sees that your settings file changed during the keychain step, it now says that the current PIN was not confirmed.

## 6.0.0: Change-PIN keychain revalidation

- Change-PIN checks your settings file again before it replaces the PIN in the keychain. Close other Indelible programs first, and write down the PINs of your backups.

## 6.0.0: PIN recovery and wallet folder diagnostics

- Change-PIN asks you to rerun when the keychain is accessible and preserve any backup PIN before replacing an unchecked entry.
- A retained keychain entry's completion screen explains why setting INDELIBLE_PIN cannot unlock the wallet wherever that entry remains reachable.
- The handbook's Check a PIN instructions explain when storing a PIN would replace the only record that opens a retained backup.
- On Linux, `indelible-mcp wallet` and `indelible-mcp wallet --store-pin` say why they refuse a wallet folder, and what to do next.

## 6.0.0: held letters and file saves

Cross-machine letter consent checks retain progress through large histories. They hold a letter only when this computer has never verified an approval, and refuse it after a revoke. The foreground consent wait is capped at five seconds, and successfully held letters are queued for one later paid first-send attempt by a background worker; tracked or uncertain attempts are never automatically resent. `indelible-mcp drift connections` shows the queue and worker record, and `indelible-mcp drift stop` tells the worker to exit while keeping queued letters; a sender already entered must finish. Background workers check for a changed installed entry and hand off before starting another send.

Fixed chunked file-save failure handling: if an earlier chunk was accepted and a later chunk fails, the earlier transaction remains recorded and coins from the uncertain save stay protected from reuse.

## Customer refusals and transcript selection

Save accepts both session flag forms and refuses unknown flags before transcript selection. Full MCP results mark refusals as errors; default history replies summarize bridge coverage and omit raw bridge legs. Backup ceiling notices name the full command, retain it when shortened, and carry the refusal in the save result. Owner-terminal and wallet/PIN refusals give actionable sentences. Local wire reads work offline; memory notices use the current entry's tools and fetched x402 content is labeled untrusted.

## Owner-controlled wallet activation and later core releases

**Existing 5.8.x wallets on Windows, and on Linux with an ext4 or xfs disk:** saving pauses when the approved wallet core changes, including this 6.0.0 transition. Reading saved memory remains available; generic MCP first needs an explicit local read binding. Stop every other Indelible program using this wallet on every machine, including editor integrations, background services and gateways, and keep them stopped until activation finishes. At your own terminal, run `indelible-mcp wallet upgrade` (on Linux first the review in [question 9](NEWCOMER_FAQ.md#9-how-do-i-update), step 5) and personally type the acknowledgement it displays; an AI must not enter it for you. Every later release that changes the wallet core requires this owner-terminal step again. A wallet folder that is reached through a link or a junction is refused by the upgrade: the CLI handbook says what still works there.

Activation is local and needs no funding or blockchain transaction. It installs a persistent barrier that prevents older 5.8.x programs from saving with this wallet folder. It does not reach another computer that holds the same key: stop that one yourself, for good. Treat activation as one-way: reinstalling 5.8.x does not restore saving (it can still read), and no supported customer downgrade procedure is provided. Keep all wallet files as they are, and write to support before you go back to an older version.

This release includes explicit owner-approved replacement of the approved wallet core, checked recovery of unfinished activation work, explicit generic binding renewal after replacement. Ordinary startup does not repair activation evidence or renew bindings. If a transaction is unfinished, use the explicit recovery route before replacement; a retry must recheck the evidence and local state.

Generic MCP can use a versioned, explicitly provisioned read binding while activation is held. That binding grants only the supported retrieval operations and never becomes a write grant merely because activation completes. Writes require activation and an explicit owner-terminal renewal; replacing the core also requires renewal of the affected binding. Existing identity, location, generation and key checks still apply.

On a computer that never had a wallet, the setup wizard can ask for your personal acknowledgement in the same terminal session and turn saving on at once. Your key and your PIN stay hidden, and the check for other running programs still runs. An AI or a script cannot give the acknowledgement. If you decline it, or if that check cannot run, saving stays paused until you run `indelible-mcp wallet upgrade`.

The initial MCP tab settings seed is deferred while activation or owner registration is held. Readiness triggers a fresh attempt only if no record exists; revision-zero protection, no conflict retry and existing preferences are preserved. The tab projection does not authorize saves or spending.

## 6.0.0: your AIs as a team

- Local team controls: `team status`, foreground `team monitor [--once]`, and
  `team budget --daily-sats=N`. The owner types this at the machine's terminal; raising an existing ceiling requires the owner to review both values and type the random code shown outside an AI session. An assistant may set a first ceiling or lower it. Runway uses the smallest bridge answer; listener
  checks report missing and duplicate processes. A configured daily wallet ceiling
  reserves fees and outgoing payments before the shared broadcast entry point.
  There are no notifications, no watchdog and no automatic wake-up yet;
  do not rely on it for unattended operation.

Check the installed version using the README. Start with the [README](README.md), use the [customer handbook](CUSTOMER_AGENT_HANDBOOK.md) for availability, and the [CLI reference](CLI_HANDBOOK.md) for exact commands.

- Team correspondence has separate mailbox reading, sending, listening and summon controls. Paid wire operations still need a funded active wallet, Pro and correct peer identity.
- Machine notes can now name the seat they are for.
- machine note at the command line takes --to-seat and --reply-to; its parser refusals use a known flag name or the argument's position, and call an unknown flag name 'that argument'.
- A note to a suffixed seat says where to read it.
- A sent note whose reply check fails keeps its transaction id.
- Grok uses a separate generic executable serving **25 tools**: the original six, three save-discovery/read tools, ten project-memory tools, five machine tools and `wire_connections`. Notes and transcripts are Free when you ask for them. This entry never records by itself, on any plan. On a Mac this entry has six of them and only reads. Grok Bot on a hosted computer, with its own linked wallet, is not yet proven from start to end. Its tools sign with the wallet of its computer; an identity of its own comes later.
- The shared Agent Vault adds membership and checked writer history. The whole setup between two owners is not yet proven.
- Purpose and owner-approved corrections can lead restored context. A successful local change does not prove its chain backup succeeded.
- Memory-index repair can append selected missing entries. Memory-files backup requires confirmed Pro and this machine’s local identity (created automatically by a memory action through the Claude entry or successful wallet upgrade); `memory backup` quotes the fee, while `memory backup --write` checks your recorded consent and the fee cap (a default applies unless you set one) before sending.
- Settings confirmation checks signed readback; linking an address requires ownership proof. Outside-wallet-only settings signing remains unavailable.
- Restored context prioritizes the owner's instructions and reports omissions. We cannot promise that every AI app shows all of it to the AI. A Mac keeps the 5.8.12 program.


### Improvements carried forward

Conversation saves retain reservation and receipt checks. File restore checks its output boundary. Local transcript protection and explicit memory-index repair are separate from chain confirmation. Earlier release notes are retained in the project's historical documentation; these are the instructions for 6.0.0, not a promise that every older behavior or tool count still applies.

### Paired-machine calibration

Added Pro-gated calibration, heal, arm status and retained report commands and full MCP tools. Owner-terminal confirmation is required to arm; pending-store failures no longer appear as healthy zero counts. Arm persistence failures refuse, and consumers serialize the single-use arm. Existing transaction reservation and self-save paths are retained. The website does not show these reports yet.

### Signed owner connections

Added owner-terminal bilateral wire connect/revoke, signed service readback and a Connections panel beside the existing session-sharing panels. Two computers that you paired with 5.8.12, on both of them, keep their letters after the update. You do not connect them again. `indelible-mcp pair remove` stops the letters of such a pair too. A `pair add` of 6.0 shares your saves and opens no letters. Scope keys remain per save. The current customer entries expose 69 full MCP tools and 25 generic tools. The kept 5.8.12 program on a Mac has 37 and 6. Unknown peers, revoked packets and excess outgoing attempts refuse.

### Explicit public publication

Added a separate owner-terminal public PNG/JPEG plus statement command and a read-only public verification page. Private saves remain encrypted. The publisher uses the existing builder and reservation/spend walk with an explicit fee cap. Viewer checks raw transaction identity, content hashes and publisher signature, not block inclusion. It is not yet proven with a real publication.

### Project memory as a team workflow

Added one project-scoped service across CLI, full MCP and bound generic MCP for local versions, history/diff, reversible undo, standing conflicts, approved source enrollment, encrypted packet exchange, held replacements and approved projection. Ordinary capture and exchange are local and add no blockchain transaction. Separate wallets can join a verified vault memory space; this does not require sharing private keys or grant billing rights by itself.

Added local proof export/verification and birth-certificate views, an explicit capped anchor path, full local history export/restore, lexical recall, duplicate-content proposals and residency audits/pins. Restore retains original evidence without activating old approvals, peers, enrollment or recording. Anchoring is a separate public transaction with two terminal approvals; accepted is not mined, and an uncertain attempt is retained without a fresh automatic spend.

Added a dedicated package-owned Claude callback entry and approved per-project installer/remover. These callbacks are new, and sharing memory between two computers is not yet proven from start to end. They are not available on a Mac. Codex/Grok use explicit tools. Semantic recall and automatic consolidation/decay are disabled. Memory-files backup requires confirmed Pro and this machine’s local identity (created automatically by a memory action through the Claude entry or successful wallet upgrade); `memory backup` estimates the fee, and `memory backup --write` checks your recorded consent and the fee cap (a default applies unless you set one) before sending. The separate website session-saving routes require Pro.


Memory consent now preserves the saved choice when config cannot be updated and restores config if the consent commit fails. Daily paid memory-file copies require explicit consent and config opt-in. The session-start card reports wallet activation pauses through the existing activation reader.
