# What is new

## 3.0.2 (25 December 2026)

**Everybody updates together.** The model engine is a new one (llama.cpp b13623), and it does not talk to the old one. DLNE Donate and
the VS Code extension fetch the update by themselves. If you started `dlne worker` by hand, download the new program and start it again; your
settings stay.

**Safer**

- A volunteer's card outside the home network is only reached through its encrypted tunnel, and on the server no other program can use that
  tunnel. A card on the same home network as the server is reached directly: its card server has no login and is open to that network, so lend
  a card that way only on a network you trust.
- The first and the last part of a model stay on the server operator's own cards. They handle the words themselves. (An operator whose server
  has no graphics card can switch this off.)
- A photo is read on the operator's own computer, never on a volunteer's.
- The model engine has a key of its own, new at every start. Programs of other accounts on the computer cannot use it.
- A lent card no longer opens itself to the whole network when the server's name cannot be looked up, and it closes again when the computer is
  carried to another network.

**New**

- **Qwen4-35B-A3B**, the new top model, for networks with 30 GB of graphics memory or more. It brings its own photo reader. A
  coordinator you run yourself from these downloads knows Qwen3.6 only; other models you put in yourself.
- A fast folder for models: DLNE keeps checked copies there of the model in use and of the one it would step down to.
- A server can be told to use only its own cards, or to trust a second computer of its owner.

**Better**

- **A long request no longer holds up everybody else.** Short questions go first, and an answer that is being written goes on. On our
  four cards the first word came after 6 seconds instead of 62. This needs DLNE's own build of the model engine, as the public
  server has it; the official llama.cpp programs do not do this.
- Nothing is started that the graphics cards cannot hold. When borrowed cards leave, DLNE steps down to a model that fits the rest and
  does not move it into the computer's memory.
- About a fifth more words a second on small processors, when the whole model is on the cards.
- Only the operator switches or downloads models by hand, with the operator key. An API key is for using them.
- A switch that does not come up puts the old model back.
- A computer that lends its cards to the public server no longer fills its own memory while it works.
- A chat that was turned away while a model was loading is not counted against the free ones.
- The privacy notice and all texts say plainly what a lent graphics card gets to handle.

**Terms:** from 3.0.2 DLNE is free to use and its source is not public. Versions up to 3.0.1 were published under the MIT licence, and
copies of them keep it.

## 3.0.1 (24 December 2026)

Qwen3-Coder-Next (80B) became the top model for a network with 44 GB or more of graphics memory, and a model spread over several
computers is shared out better and switched more safely.

## 3.0.0 (23 December 2026)

DLNE was rewritten in Rust: one program instead of Python and its packages, and installed computers moved over by themselves.
