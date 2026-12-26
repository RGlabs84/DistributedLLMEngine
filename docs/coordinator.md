# Run your own coordinator

A coordinator is the server that the extension and the phone chat talk to. Run your own to keep your code on machines you control,
to use DLNE without the free-trial limit, or to share one machine with graphics cards among a team.

**You need:** a computer with a graphics card (Linux or Windows; a processor alone cannot run the coding agent), about 15 GB of
graphics memory for the model below, and three downloads: the `dlne` program, llama.cpp and the model. A Mac with an Apple chip has
its own files, but nobody has run a model on one this way yet. Intel Macs will not do: llama.cpp has no build for them.

## 1. Get the program

From the [latest release](https://github.com/RGlabs84/DistributedLLMEngine/releases/latest) take `dlne-bin-win-x64.zip`,
`dlne-bin-linux-x64.zip` or `dlne-bin-macos-arm64.zip` (there are `arm64` files for Windows and Linux too). Unpack it into a folder
of its own. DLNE keeps everything beside the program.

**Linux and Mac** (on a Mac, take the `macos-arm64` file):

```bash
mkdir -p dlne/config dlne/bin dlne/models && cd dlne
unzip ~/Downloads/dlne-bin-linux-x64.zip
```

**Windows:** right-click the zip, **Extract All**, into a folder named `dlne`. In it, make the folders `config`, `bin` and `models`.
Then right-click in the `dlne` folder and choose **Open in Terminal**. Type the commands of this page there.

## 2. Get the model engine

DLNE does not come with `llama-server` for your coordinator. Take it from llama.cpp
[release b13623](https://github.com/ggml-org/llama.cpp/releases/tag/b13623) (these builds work with AMD, Intel, NVIDIA and Apple
graphics), and put **all the files** in it into `bin/`:

| System | File |
|---|---|
| Linux | `llama-b13623-bin-ubuntu-vulkan-x64.tar.gz` |
| Windows | `llama-b13623-bin-win-vulkan-x64.zip` |
| Mac | `llama-b13623-bin-macos-arm64.tar.gz` |

- **Linux and Mac:** `tar -xzf ~/Downloads/llama-b13623-bin-ubuntu-vulkan-x64.tar.gz && cp -a llama-b13623/. bin/` (on a Mac, the
  `macos-arm64` file)
- **Mac:** if it refuses to start what you downloaded from these two pages, run `xattr -dr com.apple.quarantine .` in the `dlne`
  folder.
- **Linux** also needs a Vulkan driver. On Ubuntu and Debian: `sudo apt install libvulkan1 mesa-vulkan-drivers` (NVIDIA's own driver
  brings one).
- **Windows** also needs the [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/18/release/vc_redist.x64.exe). Without
  it the engine does not start.

Every machine of your network needs this same llama.cpp release.

## 3. Write the settings file

Create `config/config.txt` with these two lines:

```
NETWORK_KEY=pick-a-long-random-secret
STARTER_QUOTA_INFERENCES=0
```

- `NETWORK_KEY` is how your other computers prove they are yours. Make it long and random: 40 or more letters and digits, for
  example from a password manager. Keep the file private.
- **Do not leave out the second line.** Without it, anybody who can reach this computer gets 100 free chats on your graphics card
  without a key: everybody on your network, and the whole internet once you make it reachable from outside.
- On Windows, write the file with Notepad, not with `>` in the terminal.

More settings, if you want them:

| Key | What it does |
|---|---|
| `DEFAULT_MODEL` | The model file to start with |
| `AUTO_SWAP` | `true` (the default): DLNE may switch models by itself. `false`: it stays with yours |
| `ENGINE_SLOTS`, `ENGINE_CONTEXT` | Coding requests at once, and the total context. `0`: the engine decides |
| `ENGINE_PHONE_SLOTS` | `0` to `8`, default `0`. Places for the phone chat. See the warning under "Who may use it" |
| `ENGINE_MMPROJ` | The file that lets the model read pictures. The same warning applies |
| `ENGINE_OWN_MACHINE` | The home network address of a second computer of yours. See "Add workers" |
| `SHARD_POLICY` | `local`: use this computer's graphics cards only |
| `CUSTOM_GGUF_DIR` | Where model files lie (default: `models/`) |
| `FAST_MODEL_DIRS` | A folder on a fast disk, for copies of the model in use |
| `BIND_IP`, `BIND_PORT` | Where to listen (default `0.0.0.0` and `11435`) |
| `TRUST_PROXY_HEADERS` | `true` behind a reverse proxy |
| `ENFORCE_CONTRIB_CLAUSE` | See "Who may use it" |

## 4. Get the model

**The program does not fetch its first model by itself.** It is set up for Qwen3.6 35B-A3B, 13.7 GB. Save it into `models/`
(on Windows type `curl.exe` instead of `curl`):

```bash
curl -L -C - -o models/model.part https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/resolve/a483e9e6cbd595906af30beda3187c2663a1118c/Qwen3.6-35B-A3B-UD-IQ3_S.gguf
mv models/model.part models/Qwen3.6-35B-A3B-UD-IQ3_S.gguf
```

If the download breaks off, run the first line again; it goes on where it stopped. The second line is for when it is complete.

For another model, or with less graphics memory, put a different `.gguf` file into `models/` and add to `config.txt`
`DEFAULT_MODEL=<its file name>` and `AUTO_SWAP=false`.

## 5. Start it

```bash
./dlne start --port 11435
```

This runs the coordinator and a worker on the same machine, so its own cards join at once. Open `http://<this machine>:11435/`: the
front page shows the computers and the graphics memory connected. `./dlne status`, in a second terminal, says what the server is
doing. `Paused (Awaiting Model Download)` means the model file is not in `models/` under its name.

## Who may use it

- The coordinator's own computer is always let in.
- Everyone else, your laptop in the same house included, needs an API key (this is what `STARTER_QUOTA_INFERENCES=0` makes true):

  ```bash
  ./dlne apikey create --name "my-laptop"    # shows a dlne_sk_... key once
  ./dlne apikey list
  ./dlne apikey revoke <key_id>
  ```

- **The phone chat (`/chat`) never asks for a key.** Once it can answer (`ENGINE_PHONE_SLOTS`, `ENGINE_MMPROJ` for photos, or a
  worker that lends a processor), whoever can reach the port can use it. Leave those out if that is not what you want.
- `ENFORCE_CONTRIB_CLAUSE=false` lets everyone in without keys and without limit. Only on a network where you trust everyone.
- Switching or downloading a model by hand takes the operator key (`./dlne adminkey create`), also on the coordinator's own machine.

## Add workers

On each other computer, do step 1, and put llama.cpp into its `bin/` as in step 2. Then:

```bash
./dlne worker --coordinator 192.168.1.50:11435 --network-key "pick-a-long-random-secret"
```

At home, give the coordinator's home network address; from elsewhere, its `https://` address.

**Name your second computer.** A worker counts as a stranger's until you say it is yours. Put its home network address into the
coordinator's `config.txt`:

```
ENGINE_OWN_MACHINE=192.168.1.60
```

- Without this line, **a coordinator with only one graphics card does not use the worker's card at all.** The log says why.
- One computer can be named. Other workers only run the middle of a model, between cards of your own, so it takes two of those
  (both in the coordinator, or one there and one in the named computer) before theirs are used.
- A coordinator without a graphics card uses workers' cards only with `ENGINE_VOLUNTEERS_MAY_READ_REQUESTS=true`. Their owners can
  then read the requests and answers.

**Ports on a worker at home:** it waits for the coordinator on 50052 and 50053, and they have no password. Let only the coordinator
reach them, and never open them to the internet. Workers elsewhere need no open port.

A worker of yours says at start that it could not update `ggml-rpc-server` from the coordinator. That is expected: it uses the one
in its `bin/`. Coordinator and workers must run the same version of DLNE and the same llama.cpp release. Useful options:
`--allowed-gpus`, `--max-vram` and `--max-ram`.

## Point the extension at it

```json
{
  "dlne.serverUrl": "http://192.168.1.50:11435",
  "dlne.apiKey": "dlne_sk_your_key_here",
  "dlne.privacy": "trustedOnly"
}
```

Use your coordinator's address. Put this into your **User** settings; DLNE reads it only from there. To lend another computer to your
coordinator, run `dlne worker` on it (above): the extension's **Donate compute** button and DLNE Donate are for the public network.

**Your chats and code do not go to the public network.** The extension has no fallback: if your coordinator is down, it says
**Offline** and the chat fails. It still asks Open VSX for updates of itself (`dlne.autoUpdate` turns that off). The phone chat is at
`/chat` on the same address; its web lookups go to the web. The Android app needs an `https://` address.

## Keep it running (Linux)

Stop `./dlne start`, then run these as yourself:

```bash
./dlne install-systemd
sudo cp daemon/systemd/dlne.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now dlne
```

The service listens on `0.0.0.0:11435` whatever `BIND_IP` and `BIND_PORT` say. To change that, edit the `ExecStart` line.

## From outside your home

First check that `STARTER_QUOTA_INFERENCES=0` is in `config.txt`, and add `TRUST_PROXY_HEADERS=true`. Use HTTPS. With
[Caddy](https://caddyserver.com) on the same machine, this `Caddyfile` is enough:

```
dlne.example.com {
    respond /v1/admin/* 403
    reverse_proxy 127.0.0.1:11435
}
```

The first line inside keeps the operator's pages off the internet. If you do not want the phone chat reachable from outside, add
`respond /v1/app/* 403` under it. Caddy tells DLNE who is calling; a proxy that does not makes every caller look like the
coordinator's own computer, and everyone is let in.

| Port | What | Open it? |
|---|---|---|
| 80 and 443 | The proxy | Yes, from outside |
| 11435 | Editors, phones and workers | At home only. From outside everything comes through the proxy |
| 50052 and 50053 on the coordinator | Its own worker | **No** |
| 50052 and 50053 on a worker at home | The coordinator's way to its card | To the coordinator only |
