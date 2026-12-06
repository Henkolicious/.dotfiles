# Suggested Pi configuration

Nothing in `suggested/` is installed. `~/.pi` stays outside this repo on purpose --
it holds auth, trust decisions, and sessions next to its settings -- so this is an
offer, not a step: take it if the machine is going to run the Pi coding agent, skip
it otherwise.

## Installing Pi

Pi is an npm package, not a winget package, and bootstrap.ps1 does not install it.
Node.js 22.19 or newer is required.

```powershell
npm install -g @earendil-works/pi-coding-agent
```

The same command works inside Ubuntu-24.04. Do not rely on the Windows npm shim
leaking in over `/mnt/c`; install it in the distribution that will run `pi`.

Sign-in is not in this repo. After install, `/login xai` stores credentials under
`~/.pi`. Those files stay on the machine.

## The settings template

`settings.json` only selects the startup provider and model:

```json
{
  "defaultProvider": "xai",
  "defaultModel": "grok-4.7"
}
```

Pi reads user settings from `~/.pi/agent/settings.json`. Merge those two keys into
the file that is already there. Do not replace the file: a real one also carries
package declarations and other local choices, and none of that belongs in a public
repo.

```powershell
New-Item -ItemType Directory -Force $HOME\.pi\agent | Out-Null
Copy-Item .\suggested\pi\settings.json $HOME\.pi\agent\settings.json
```

The copy is only safe when `~/.pi/agent/settings.json` does not exist yet. If it
does, copy the two keys by hand.

Copying rather than junctioning is deliberate. Claiming `~/.pi` to share two keys
would pull auth, sessions, and machine-specific extension paths into this repo.
