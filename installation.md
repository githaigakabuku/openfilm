# OpenFilm on Ubuntu 24.04

This guide installs OpenFilm's Linux CLI and browser-based Studio, with Gemini CLI as the AI agent. It does not install
the OpenFilm Electron desktop app: the project currently documents desktop downloads for macOS and Windows. The CLI
and Studio work on Linux.

## What you need

- Ubuntu 24.04 and an internet connection
- Node.js 22.18 or newer
- FFmpeg and Git
- A Google account for Gemini CLI sign-in

OpenFilm's first render downloads a headless Chromium browser. Keep the project directory and its exported media on
the same computer.

## 1. Install system packages

Open a terminal on your Ubuntu computer (not a Codespaces terminal) and run:

```bash
sudo apt update
sudo apt install -y ffmpeg git curl ca-certificates
```

Check that FFmpeg is installed:

```bash
ffmpeg -version
```

## 2. Install Node.js 22

Install Node Version Manager (nvm), then install the latest Node 22 release:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Close and reopen the terminal, then run:

```bash
nvm install 22
nvm alias default 22
node --version
npm --version
```

Confirm `node --version` prints `v22.18.0` or newer.

## 3. Install and sign in to Gemini CLI

```bash
npm install -g @google/gemini-cli
gemini
```

Follow the sign-in prompts and authenticate with your Google account. Gemini CLI can use the Google-account quota
available to your account. Google AI subscription access and Gemini API-key billing are separate; a student plan does
not automatically mean API usage is free. Check the quota shown for your account and do not add a paid API key or
billing method unless you intend to use paid API calls.

## 4. Add OpenFilm's agent skill

Make a folder for your video projects and enter it:

```bash
mkdir -p ~/Videos/OpenFilm
cd ~/Videos/OpenFilm
```

Install OpenFilm's skill:

```bash
npx skills add openfilm/openfilm
```

In the prompts, select **Gemini CLI** and choose user scope if you want the skill available in every project, or
workspace scope if you want it only in this project. In Gemini CLI, `/skills list` should show the installed skill.
Restart Gemini CLI if it was already open.

## 5. Create a video project with the agent

Make a separate folder for each video or batch, then start Gemini CLI from inside it:

```bash
mkdir -p ~/Videos/OpenFilm/video-001
cd ~/Videos/OpenFilm/video-001
gemini
```

Ask the agent to use the OpenFilm skill and create the project files in the current folder. For example:

> Create a 60-second vertical 9:16 video about [topic]. Use the reusable style guide in STYLE.md: [brand colors,
> fonts, title treatment, caption style, pacing, music, and intro/outro]. Use only footage and assets in this folder
> unless I approve another source. Make the edit, then tell me what needs review. Do not publish or upload anything.

Create `STYLE.md` in your project folder with your recurring visual rules. Reuse it for each video and change only the
topic, footage, and any video-specific instructions. Start with one video, review it, and refine the style before
batching up to five videos a day.

## 6. Preview and export

After the agent creates `film.html`, open another terminal in that project folder and run:

```bash
cd ~/Videos/OpenFilm/video-001
npx -y openfilm@latest open .
```

Studio opens in your browser. Review the timeline and watch the full video before exporting. Use **Export** in Studio
to create the final MP4. Export separate vertical versions if you need different platform settings or captions.

## 7. Publish with human approval

For the first version of the workflow, upload the reviewed MP4 manually to Instagram, TikTok, and YouTube. Have the
agent draft titles, descriptions, captions, and hashtags, but verify them and approve every upload yourself.

Automated publishing can be explored later through each platform's official API. It requires account authorization,
and TikTok and YouTube may require additional app review or API audits before public posting is enabled. Do not give an
agent your social-media password or session cookies.

## Codespaces note

This repository is open in a GitHub Codespace, which is a separate remote Linux environment—not your Ubuntu 24.04
computer. Installing OpenFilm in the Codespace will not install it on your PC. Use the commands above in your PC's
Ubuntu terminal. You can edit this guide or other repository files in the Codespace, then commit or sync those changes
to GitHub.

## References

- [OpenFilm package requirements and commands](https://github.com/openfilm/openfilm/blob/main/packages/openfilm/README.md)
- [OpenFilm project overview and agent skill installation](https://github.com/openfilm/openfilm/blob/main/README.md)
- [Gemini CLI installation](https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/installation.md)
- [Gemini CLI quotas and pricing](https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/quota-and-pricing.md)
- [Google AI plans and Gemini API billing distinction](https://ai.google.dev/gemini-api/docs/google-ai-plans)
