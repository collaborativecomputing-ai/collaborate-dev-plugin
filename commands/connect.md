---
description: Connect this session to an existing collaborate.dev desktop instead of minting a new one
---

Connect to a collaborate.dev desktop I already have. Do not reserve a new desktop in this command.
The API base for every call below is `https://api.collaborate.dev`.

1. If I pasted agent instructions in this message ($ARGUMENTS), follow them: they are the complete
   working guide for that desktop with its key included. Set up the credential header file exactly
   as they describe, then confirm the connection by reading the desktop state
   (GET /v1/remote/desktops/current with the key as bearer) and tell me the desktop's name,
   revision, and expiry.
2. If I pasted only a key (`atd_edit_…`) or a link containing one (`…#token=atd_edit_…`), extract
   the key, store it the standard way (a file at `/tmp/collaborate-dev-<last 10 chars of the
   key>.headers`, mode 600, containing `authorization: Bearer <key>`, created with umask 077 and
   never placed in the repository or working directory), and run the same connection check. Then
   inspect before touching anything: GET /v1/remote/context to see what is already on the desktop,
   and prefer reading and small additive changes until I direct the work. The full working rules
   for the desktop live in its Sharing → Agent instructions block; ask me to paste it if you need
   them.
3. If I gave you nothing, ask instead of guessing: for a desktop I have claimed, I should open it
   and copy the block from Sharing → Agent instructions; for an unclaimed desktop, pasting its
   edit link is enough. Do not fall back to reserving a fresh desktop; that is what
   /collaborate-dev:open is for.
4. Once connected, confirm the desktop is ready and wait for my task unless I described one in
   this message.
