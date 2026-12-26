<p align="center"><img src="images/dlne.png" width="140" alt="DLNE"></p>

<h1 align="center">DLNE</h1>

<p align="center"><b>A free AI helper for your code and your phone, running on graphics cards that people lend each other.</b></p>

<p align="center"><a href="https://github.com/RGlabs84/DistributedLLMEngine/releases/latest"><b>Download</b></a> · <a href="#use-it-in-vs-code">Use it in VS Code</a> · <a href="#lend-your-computer">Lend your computer</a> · <a href="CHANGELOG.md">What is new</a></p>

<p align="center"><img src="images/donate-window.png" width="300" alt="DLNE Donate, ready to lend a computer"> <img src="images/donate-question.png" width="300" alt="DLNE Donate asks before it lends a graphics card, and says what you should know"></p>

DLNE writes and fixes code with you in VS Code, and it chats with you on your phone. There is no subscription, no account and no
price per message. A new user gets 100 free chats. After that, lending your graphics card or your processor keeps it free.

Behind it is one shared network. A model that is too big for one graphics card is spread over several, also over several computers.

**It was made for one idea: give a little computing power, get a lot of AI.**

## Why it is different

**Your computer comes first.** Lending stops while you play a game or render, and starts again after. You choose how much to lend,
and nothing runs until you switch it on.

**Secrets stay in your editor.** API keys, tokens and passwords in common formats are blanked out before anything is sent.

**It asks before it touches your files.** The coding agent asks before it changes your files or runs a command. Only its own notes
about your project (in `.dlne/`) are saved without asking, each with an Undo.

**You can have it all to yourself.** Run your own coordinator, and your chats and code stay on your own machines. (The phone chat's
web lookups still go to the web.)

## What it can do

| | |
|---|---|
| **Coding agent** | Chat that reads your project, edits files and runs commands, in VS Code, VSCodium and Cursor. In VS Code also with its own Ask, Edit and Agent modes |
| **Autocomplete** | Grey suggestions while you type |
| **Memory and skills** | It keeps short notes about your project, and how things are done there. You can read and change them |
| **Phone chat** | In the browser or as an Android app. It looks up the weather, Wikipedia, the news and the web, and shows its sources |
| **Pictures** | Show it a screenshot or a photo. Where the server offers it, ask for a picture |
| **Lending** | A graphics card, a processor, or both, from VS Code or from the small app DLNE Donate |
| **Models** | Chosen by the network from what its graphics cards can hold, up to Qwen4-35B-A3B. When cards leave, a smaller one takes over by itself |

## Measured, not promised

A token is a piece of a word. These figures are from our own machines.

| | |
|---|---|
| Writing speed, two AMD BC-160 cards (8 GB each) beside an Intel Celeron J4105 | **43.5** tokens a second with 3.0.2, **36.6** with 3.0.1 (Qwen3.6 35B, its smallest version) |
| An 80B model over two computers: those two cards and two AMD MI25 (16 GB each) across a wired home network | **29** tokens a second writing code (3.0.1) |
| The top model, Qwen4 35B (its Q6 version), on those four cards | **12 to 29** tokens a second writing (3.0.2) |
| A short question while somebody else's long text (17,000 tokens) is being read, on those four cards | first word after **6 seconds**, **62** before (3.0.2) |
| The second computer is shut down properly while the 80B model is answering | the answer is finished, and a smaller model answers **104 seconds** later (3.0.2) |
| NVIDIA's CUDA engine against Vulkan on a GeForce RTX 4070 | about **40%** faster writing, **85%** faster reading (2.7.0) |
| The `dlne` program | **one file**, about 10 MB to download |
| Automatic tests run before a release | about **1,400** |

## Privacy, plainly

- **To answer you, a computer has to read your question** and the code sent with it.
- The agent (`@dlne` and the DLNE sidebar) never reads files such as `.env` or `*.pem`, or what `.gitignore` leaves out. VS Code's
  own agent is the exception: its tools read the files.
- Code from a private repository is answered only by DLNE's own server and machines it trusts, unless you choose otherwise.
- **Graphics cards that volunteers lend help the server, and that is not secret from them.** A determined volunteer could work out
  much or all of a request and its answer. No setting keeps a request off those cards. So send nothing secret.
- The phone chat is a separate path: nothing is blanked out there. A photo is never sent to a volunteer's computer, but the lent
  cards help with it too.
- There is no account. DLNE's source code is not public.

All of it, with what none of this can promise: **[docs/privacy.md](docs/privacy.md)**.

## First steps

### Use it in VS Code

1. Search the Extensions view for **DLNE Code Assistant**: [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=dlne.dlne-code-assistant)
   or [Open VSX](https://open-vsx.org/extension/dlne/dlne-code-assistant). The `.vsix` file is also with the downloads.
2. Type `@dlne` in the Chat view, or open the DLNE sidebar.

**On your phone:** open [DLNE Chat](https://dlne.rossgilsonlabs.dev/chat) in the browser, or get the Android app (8.0 or newer)
from [the website](https://dlne.rossgilsonlabs.dev). It is not on Google Play.

### Lend your computer

In VS Code, click **Donate compute** in the DLNE sidebar. Without VS Code, use **DLNE Donate**, a tray app for Windows and Linux:
[download](https://github.com/RGlabs84/DistributedLLMEngine/releases/latest) the `.exe` or the `.AppImage` and start it. On Linux,
make the `.AppImage` executable first (`chmod +x`).

| You lend | You get | When the network is busy |
|---|---|---|
| A graphics card | Unlimited coding, while your card is in use | First in line |
| A processor | 300 chats in any 5 hours | Second in line |
| Nothing | The 100 free chats | After those who lend |

### Run your own coordinator

The coordinator is the server behind it all. Download `dlne` for your system, add the model engine from llama.cpp and a model, set
a secret key, close the free trial to strangers, and start it: `./dlne start`. Then point the extension at it. Do it step by step:
**[docs/coordinator.md](docs/coordinator.md)**.

On Linux you can check a download: put `SHA256SUMS` beside it and run `sha256sum -c SHA256SUMS --ignore-missing`.

## Tested on

| | |
|---|---|
| **Coordinator** | Linux, also on a small PC with an Intel Celeron J4105 and 16 GB of memory |
| **Graphics cards** | AMD BC-160 · AMD Instinct MI25 · AMD Radeon RX 580 (pictures and voice) · NVIDIA GeForce RTX 4070 |
| **Windows** | Windows 11 in a virtual machine, 31 of 31 checks (3.0.2). Not yet with a real graphics card since 3.0 |
| **Mac** | the automatic update, on a rented Mac. Not yet: a model on a Mac's graphics chip |
| **ARM computers** | the programs are built, but not tested yet |

**It runs on something that is not in this list? [Tell us](https://github.com/RGlabs84/DistributedLLMEngine/issues), and it goes in.**

## Good to know

- Answers come from an AI model and can be wrong. Check what matters.
- The public network is shared and free. It can be slow, busy or down.
- Lending uses electricity and keeps your graphics card working.
- From 3.0.2 everybody updates together. DLNE Donate and the VS Code extension do it by themselves; if you start `dlne worker` by hand, download
  the new program.

## Terms

Free to use, at home and in a business. This page has the downloads; the source is not public, and changed versions may not be
published: [LICENSE](LICENSE.txt). Versions up to 3.0.1 were published under the MIT licence, and copies of them keep it. The programs
and data of others inside keep their own licences: [THIRD-PARTY.md](THIRD-PARTY.md).

Found a security problem? [SECURITY.md](SECURITY.md). Questions and news: [Discord](https://discord.gg/RNxvxWn8cw). Something is
broken: open an [issue](https://github.com/RGlabs84/DistributedLLMEngine/issues). Toward the power bill of the public server:
[buy a coffee](https://buymeacoffee.com/wubarrk).

<p align="center">Made by Ross Gilson / RGlabs</p>
