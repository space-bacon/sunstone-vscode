# Changelog

## 0.1.13

The listing now carries a result from the second edition of the Agent Memory Leaderboard, published 2026-11-19. Sunstone
Memory, a hosted service we entered there, tied for 3rd of 11 commercial products on two coding measures and placed 4th
of 11 on the coding board overall. The service used the same encoder as Sunstone. The result is the service's and not a
test of this extension.

Nothing in the extension's behaviour changed. `semver`, which only the build tools use, moved to 7.8.6
(GHSA-rfgr-cjwv-66j6).

## 0.1.12

A weave page that dies no longer reads as an empty weave. On 2026-12-22 a store of 571,063 passages ran the hidden
page out of memory while it was loading, and Chromium ended the page's process without a word to Sunstone. Every call
then timed out, the panel said "memory up" with 0 passages in every folder, and searches had nothing to search. The
saved weave was intact. Sunstone now asks the page for a sign of life every 30 seconds, restarts it when two in a row
go unanswered, and says so in the panel. After two restarts in half an hour it stops and shows the error.

A restore that fails now leaves the memory down instead of ready. Before, a page that came up part-filled could be
saved, and a save drops the rows of sources the page does not hold.

Rows of files that `sunstone.weave.exclude` covers now, or that are gone, are no longer loaded at start only to be
dropped by the first re-weave. Excluding a large folder therefore helps a weave too big to load.

The acceptance test ends the page with a real out-of-memory crash, refuses a restore, and excludes a woven file.

## 0.1.11

The weave page no longer tries to keep a second copy of the weave in browser storage. It treated the whole index as
an open chat and wrote it to IndexedDB about 2.5 seconds after indexing. On a weave of 396,000 passages that write ran
out of memory and logged `DataCloneError: Failed to execute 'put' on 'IDBObjectStore'`. The saved weave was not
affected, because Sunstone keeps it in its own files. The hidden page shares browser storage with the Black Window
chat panel, so it could also overwrite the chat last open there: in the acceptance test a one-turn chat was replaced
by 1,251 weave passages. The page now keeps no chats, and a browser-storage write that throws is caught and logged.
Both checks failed on 0.1.10 and pass here. Copies that earlier versions wrote stay in browser storage.

## 0.1.10

Sunstone ships a custom agent, **Weave**, in the package. It had existed only as a file in a user's own prompts
folder, which VS Code keeps per profile and does not pass on to a local agent host such as a Copilot CLI session, so
it was missing from the picker wherever that file was not. The package now carries `agents/weave.agent.md` and
declares it under `contributes.chatAgents`, which VS Code 1.106 and later register for as long as the extension is
enabled; earlier editors ignore the declaration and the extension runs as before. The agent is the 1,944 bytes the
file held (sha256 `749343bd`), so its instructions are unchanged. If you kept a copy in your own prompts folder,
delete it, or it appears beside this one.

`npm run installed` now checks the declaration, the packaged file and VS Code's own registration of it. In one
clean-profile run on VS Code 1.140.0 against each package, the one built from this tree registered one agent for
the extension and the published 0.1.9 package registered none. On VS Code 1.104.0, the engine floor, the new
package passed every other check in the same run, and its registration check was skipped because that build has no
command that lists contributions. `scripts/check-vsix.sh` fails a package that does not declare
`agents/weave.agent.md`, that declares a file it lacks, or that carries an `agents/` file it was not told about. The
assessment harness reads the packaged agent instead of a copy in the prompts folder.

## 0.1.9

`#lookup` with `where: web` works. Until 2026-10-01 blackwindow.xyz sent no CORS header, and Sunstone's page runs on a
loopback origin, so the browser refused the page every web search and every read through the site's reader; only
Wikipedia and the news desk answered. The site now answers CORS to loopback origins, which fixed the search for every
installed package. The reader, which fetches a page whose own site refuses a cross-origin read, now goes to the site as
well (engine blackwidow `dda37fd`); 0.1.8 sent it to its own loopback origin, which answers 404. The acceptance test
runs both: "Santa Justa lift opening hours" returned 4 web passages and read the top page in 1.81 s, and with every
other site made to refuse the page, the top result for "Ponte 25 de Abril bridge length" came through the reader.

## 0.1.8

Agents outside VS Code can search a window's weave. **Sunstone: Serve the Weave to MCP Clients** serves three of
the tools, `blackwindow_weave_search`, `blackwindow_lookup` and `blackwindow_remember`, to MCP clients such as
Claude Code and Cursor, and copies their configuration. A client launches a small bridge that Sunstone writes to
its storage, and the bridge joins the client to the window over a Unix socket in a directory only this user can
open, so there is no port and no key. The tools are the ones VS Code's chat calls, run through the editor's own
tool API. In the acceptance test, the reference MCP SDK's client (1.31.0) listed the three tools through the
bridge, and its search for "where is a pairing line parsed into url, key and name" put `src/places.ts` first in
0.016 s. Not available on Windows.

## 0.1.7

Sunstone opens Hugging Face model links: `vscode://sunstonenorth.sunstone/hf?model=<repo>&file=<file.gguf>` asks
first, then has the llama-server on this machine fetch that GGUF from the Hub and puts it in the chat model picker. The
server now starts with no model on disk when a link asks it to. From a machine with no GGUF, the test fetched
`ggml-org/gemma-3-270m-it-GGUF:Q8_0` (288 MB) in 8.8 s, answered a chat turn through it and found it in the picker; the
same link a second time fetched nothing.

## 0.1.6

The weave tool's search no longer adds a lexical bonus to its candidates; it sorts the head of the list on the raw
cosine alone. Replayed on SWE-bench Verified with Motherlode, the file an issue needs comes first for 272 of 500 issues
against 255 with the bonus, and for 221 of the 411 its contamination check leaves against 207, better on 28 and worse
on 14 (sign p 0.044). With bge-small the same replay reads 236 against 197. On 76 questions over six woven folders the
bonus moved no answer into or out of the top 8. The engine is blackwidow `a3738ff`.

The listing is named "Sunstone: Codebase Search for Copilot" and its keywords now include the words people search the
Marketplace with: copilot, codebase search, code search, semantic search, context, agent, embeddings, rag and memory.
Its five keywords were llama.cpp, local llm, self-hosted, retrieval and offline, and on 2026-09-28 the listing had had
104 page views and 1 install from VS Code.

The README's file-finding row gave the published run's 229 of 500 as what the extension does. That run used an
earlier engine and bge-small; every release has shipped a later engine, on which bge-small reads 197 of 500, replayed.
The row now gives the published run as a run, beside what Motherlode does on the engine as each release ships.

## 0.1.5

With `sunstone.memoryReader` set to `bge-small`, the memory embeds at float32 on WebGPU, and there the engine's
runtime returned the last passage of a batch as not-a-number: 5 of 200 test passages in batches of 32, and 1 row of
the 602 in a woven test document on each of three runs. The page embedded such a passage again, so the store stayed
sound, but each one cost a second pass. Each batch now carries one throwaway passage that takes the fault, and every
other passage's vector is unchanged. The default reader runs at half precision and never hit it.

## 0.1.4

The memory's reader is now motherlode-code-small-en-v0.1 by default (`sunstone.memoryReader`, `soup`; set it
to `bge-small` for the reader before it). It is a small encoder fitted for finding code: replaying Black
Window's published search path over the 411 SWE-bench Verified instances its contamination check leaves, it
places the file an issue needs first for 230 against bge-small's 192, and on scifact abstracts it scores 0.7093
against 0.6766. On COCO captions it trails by 0.0033. It runs here from its half-precision export, 67 MB where
bge-small's download is 133 MB, which matches PyTorch float32 at a smallest cosine of 0.99990 on WebGPU and embeds
2.1 times as fast as its float32 file. The figures and their artifacts are on the model's card at
huggingface.co/RiverRider/motherlode-code-small-en-v0.1.

A store woven by 0.1.3 or earlier is re-embedded once, on the first open after the update, and saved. 0.1.3 had
one reader and saved its shards without naming it. The reader setting added after it kept that format and labelled
every restored vector bge-small, so on those unreleased builds a store written under the soup would have been
re-embedded on every open. Each source now records its reader, and a new check, `persist.no.reembed`, fails when a
restore under the same reader embeds anything again. In a test profile the 0.1.3 package wove 34 sources into 1,171
vectors; 0.1.4's first open read none of them as saved and re-embedded all 1,171, and its next open read all 1,172
it then held as saved.

The licence's grant is worded in the form BUSL 1.1's covenant allows: production use for any internal purpose,
with the Terms' own permission to copy, modify, redistribute and use for non-production purposes left as it is.

The engine is Black Window at a newer build: the browser's fallback reader reads 256 tokens where it read 64, and
its wasm is built at opt-level 3, which embeds 6.2% faster in a one-thread bench and is 5,193,284 bytes where it
was 6,460,210.

## 0.1.3

A review of 0.1.2's freshness path found seven cases it got wrong. Each is now a check in
`npm run fresh`, each failed on 0.1.2, and all sixteen checks pass here: from an empty store, from a
restored one, and with the extension loaded from the installed package rather than the source tree.

- A file written after the weave into a path the folder walk excludes was indexed by the next
  search anyway. Build output under `out/`, a virtualenv, and a directory kept out by
  `sunstone.weave.exclude` were all returned by search on 0.1.2. A new file is now asked of the
  walk's own include and exclude globs through the same `findFiles` call, and saves take that path
  too, which they did not either.
- A directory deleted whole left its files answering. The watcher reports the directory once rather
  than each file under it, and that event was discarded for having no text extension. A path that
  is gone now takes every source under it with it.
- A renamed directory went on answering under its old path and never under the new one. A
  directory that appears is now walked.
- Searches issued together, as a model's parallel tool calls are, did not all see a write. Of three,
  one returned the new text and two the old. One freshen runs at a time, and a search that arrives
  during one waits for it.
- In a session whose store was built rather than restored, which is every first session after
  install, a re-weave with nothing changed re-embedded every file, 3 of 3 in the test folder. The
  0.1.2 note below says a rescan costs "a directory walk rather than a re-embed", which held only
  after a reload. Unchanged files are now skipped either way.
- A folder below the top of its repository, and a linked worktree or a submodule, read an empty
  git stamp, so a branch switch there was caught only if the watcher delivered it. The stamp now
  finds the repository above the folder and follows a `.git` file to its git directory.

An external write was searchable in 75, 77 and 77 ms on this version's three runs, and in 77 to
191 ms on four runs of 0.1.2 today, where the 0.1.2 note gives one run's 74 ms. The limit stated for
0.1.2 still holds: the suite runs on macOS, where the watcher does not overflow, so the stamp path is
confirmed rather than isolated.

`@blackwindow` no longer keeps its replies. Each turn used to go into memory as the question and the
whole answer, and later searches returned that answer as though it were a source, so an earlier reply,
right or wrong, could be cited back as evidence. It now keeps the question and the sources the reply
cited, and a later search leads to those sources as they are now. Replies kept by earlier versions
stay in the store and come back labelled as an earlier answer, not a source.

The listing's third measured row now names both things the measured arm held, the store and a
verdict tool over the claims ledger, because the extension ships the store and not the verdict tool.
The figures are unchanged.

## 0.1.2

A bulk rewrite no longer depends on the watcher noticing it. Dipankar Sarkar again: `git checkout`
can rewrite hundreds of files at once, and on Linux inotify's queue overflows and drops the events.
He suggested rescanning when the watcher reports an overflow. The VS Code API exposes no such
signal, `vscode.d.ts` has no mention of overflow at all, so nothing in the watcher path can know it
happened.

Freshness therefore no longer rests on events being delivered. Each search reads a generation stamp
for every woven folder, the branch and the commit it points at, taken from `.git/HEAD` and the ref
it resolves to. A read cannot be dropped. When the stamp moves, the folder is rescanned, and
`indexFolder` skips files whose mtime is unchanged, so the cost is a directory walk rather than a
re-embed. Files the new tree does not have leave the index, which the existing walk already handled.

Separately, more than 64 files marked at once escalates to a folder rescan rather than 64 individual
re-reads. That catches bulk changes with no git involved, and the siblings whose events were dropped.

`npm run fresh` now runs nine checks, all passing: external write returned in 74 ms, old text gone,
unsaved buffer's text is what search returns, deleted file drops out, branch switch returns the new
branch's text, drops the old, and a file that exists only on the other branch leaves the index when
you switch away.

One limit on that evidence. The suite runs on macOS, where FSEvents does not overflow the way
inotify does, so the watcher fires as well and the run confirms the outcome rather than isolating the
stamp. The stamp exists precisely for the platform where the watcher cannot be trusted, and that
path is unmeasured here.

## 0.1.1

A search now answers from the file as it is, not as it was when something last saved it. Dipankar
Sarkar put the gap plainly: grep is never stale, and an index that returns the pre-edit version of a
function can send an agent in circles.

The index was only refreshed by `onDidSaveTextDocument`, debounced 1500ms. That misses the two cases
that matter while an agent works. An agent writing through a shell command, a patch tool or a git
checkout never raises a save event at all, and an unsaved buffer is already different from the file
that was indexed.

Staleness is now tracked from three sources and resolved before a query rather than after a write.
`onDidChangeTextDocument` marks a buffer on the keystroke, a `FileSystemWatcher` on each woven
folder catches writes that never reach the editor, and `search()` re-indexes what is marked before
it reads. Marking is a set insert; only files that actually changed are re-read, so an unchanged
workspace pays nothing. A dirty buffer is indexed from its in-memory text rather than from disk, and
keeps the mtime of the file on disk so the save that follows is not skipped as unchanged. A deleted
file is dropped from the index instead of being returned as a path the agent will try to open.

`npm run fresh` is the acceptance run, writing `out/test/fresh.json`. Measured on one file: a write
from outside the editor is reflected in **75 ms**, an unsaved buffer's text is what search returns,
and a deleted file leaves the index. The old text is gone in every case, which is the part that
sends an agent in circles.

## 0.1.0

The first published version told you nothing about weaving, which is the step everything else
depends on. Nothing is indexed until you ask, and a fresh install therefore answered out of an
empty store while the models fell back to `grep`. Two `viewsWelcome` entries said so and neither
could render, because welcome content only shows when a view is empty and the Places tree always
returns its two groups. There is now a prompt on activation when the workspace has folders and the
weave has none, offering to weave or to open the guide.

`docs/GUIDE.md` ships with the extension and opens from **Sunstone: Open the Guide** or the book
icon in the Places title bar. It covers weaving and why it comes first, the five tools, servers in
the picker both local and remote, the window folding, the standalone page, packs, every setting
with its default, and what to do when each part misbehaves.

`extensionKind` is declared as `ui`. It was unset, and VS Code prefers `workspace` when it is, which
in a remote window puts the extension host on the remote while the webview still resolves
`127.0.0.1` to the local machine. For a local workspace nothing changes.

The source map now ships. Every 0.0.1 build ended with a `sourceMappingURL` pointing at a file the
package excluded, so devtools got a 404.

The Licensor is named as Sunstone North Lab LLC, and the source is public at
[space-bacon/sunstone-vscode](https://github.com/space-bacon/sunstone-vscode).

## 0.0.1

First release. Requires VS Code 1.104 or later, which is the first version carrying the language model
chat provider API this extension registers at activation.

- **Your own servers in the model picker.** Add a place by pasting its pairing line, and every model it
  serves appears alongside the built-in ones. A place's key is held in SecretStorage, never in
  `settings.json` and never in the page's storage.
- **A local server.** Start and stop llama.cpp from the editor, with a key generated on first run for
  this install alone.
- **Add a model to a box.** Name a Hugging Face repository and a router box downloads it, with progress
  reported as it arrives.
- **The weave.** Woven folders are embedded on the machine and searched by the model through a tool, so
  history a model's window cannot hold stays reachable. On SWE-bench Verified the weave puts the gold
  file first for 229 of 500 instances, against 5 for the same query permuted onto another instance and
  58 for text search.
- **Overflow is folded rather than refused.** A prompt past the model's window goes into the weave and
  is reached again through `bw_recall`. Measured on GLM-4.7-Flash at `n_ctx` 131,072: a fact 154,699
  characters past the 92,160-character cut returned verbatim in 32.1 s.
- **The assessment.** Run an item set against any model in the picker and record what each answered, how
  many tool calls it took and which asserted values appeared in something it was shown.
- **The Black Window page**, hosted in the editor, with the same engine that runs at blackwindow.xyz.
