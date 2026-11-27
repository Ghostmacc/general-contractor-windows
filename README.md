# General Contractor for the Claude app on Windows

A software factory you talk to. Tell Claude what should exist. A crew plans it, builds it, inspects it, signs it off, merges it and checks it, as pull requests on GitHub. You can step in anywhere. You never have to.

## Install (no terminal)

1. Download **general-contractor-0.1.5-windows-x64.mcpb** from the [latest release](https://github.com/Ghostmacc/general-contractor-windows/releases/latest) and double-click it. The Claude app opens and asks to install it. Say yes.
   - If nothing happens: open Claude, Settings, Extensions, and drag the file in.
   - If your Claude has no Extensions page: download the **.zip** instead, unzip it, open the folder and double-click **Install General Contractor**. Then quit Claude (right-click its icon by the clock, Quit) and open it again.
2. In Claude, say: **Set up the General Contractor for OWNER/REPOSITORY**. Claude walks you through it: a short code to enter on GitHub, and one sign-in to ChatGPT in a browser window. Say "continue the setup" after each.
3. Say: **Check the General Contractor**. Each member of the crew does a small real task, so you know it works on your machine.

## Models and sign-in

No keys. The crew runs on OpenAI's Codex under your ChatGPT plan: **Sol** builds, **Astra** plans, inspects and signs off, so the dearer model is called least. Setup downloads Codex for you from OpenAI's own releases if you agree (about 400 MB); nothing else has to be installed. Every seat thinks at medium effort to spare your plan. Claude is the one you talk to. Nothing is ever signed in to Claude.

## Use

- **"Have the General Contractor add ..."** One prompt. The Architect plans it into work orders; each ships as its own pull request.
- **"Where does everything stand?"** Projects, work orders, pull requests, anything waiting for you.
- **"Give me the closeout for that project."** Who built, inspected and signed each work order, and what it merged as.
- **"Stop the General Contractor"** and **"Resume"**. The emergency stop.

**/ship** is typed in the Claude app's **Code** tab. On Windows it opens and reviews the pull request and does not watch it; the General Contractor picks it up from there, has a model that did not write it inspect it, and merges and verifies it. /ship needs Git and the GitHub command line on your PATH: say "set the General Contractor up so /ship can find Git" and setup adds the package's copies, with your agreement.

## The crew

| Seat | What it does |
|---|---|
| Architect | Plans your project into work orders. |
| Tradesman | Builds one work order as one pull request. |
| Inspector | A different model from the Tradesman. Judges the exact change. |
| Owner's Representative | Signs off where the rules want the owner. Refuses when it should, and then it waits for you. |
| You, the Owner | Review, comment on or close any pull request and the crew answers. Nothing merges over your objection. |

## How it was tested

- On Linux, live: one prompt through the connector to a merged, verified pull request in under twelve minutes, with no person involved. Then one prompt planned as two work orders, the second waiting for the first, both merged and verified.
- New in 0.1.5: when GitHub's own deployment step fails and later succeeds, the held work order now recovers by itself instead of waiting for a person. A check that fails after a merge is run once more before it waits for you, and it records why it failed.
- The Windows program, end to end under Wine (a Windows emulator): the installer, setup by conversation, the crew check, one prompt, merged and verified in five and a half minutes. That was version 0.1.0, with a Claude crew behind a bridge.
- The ChatGPT crew that setup writes, on Linux with a stand-in for Codex (a program answering to Codex's command line that passed each prompt to another model, because the build account's Codex limit was reached): setup, the crew check, and one prompt to a merged, verified pull request in four minutes. That proves the setup and the path, not Codex's own models or sandbox.
- 0.1.5's setup, under Wine, as far as the ChatGPT sign-in: GitHub sign-in, Codex for Windows downloaded and started, repository cloned, sign-in window opened.
- **Not yet on a Windows machine.** The PATH step for /ship has not been run at all. Not exercised: the Claude app's install dialog, the notification pop-ups, the sign-ins, and Codex itself at work. If a step fails, say "check the General Contractor": it shows what failed and Claude can correct it.

Git and the GitHub command line are inside the package, with their licences.

This page holds the Windows package and its instructions. The source is kept in a private repository.
