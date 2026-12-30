# AutoClip Global workflow

This fork adds a manual GitHub Actions workflow for generating a Telugu narrated short with MoneyPrinterTurbo. It runs on a GitHub-hosted Ubuntu runner; it does not install software on the user's Mac or phone.

## One-time repository setup

Add these repository secrets under **Settings → Secrets and variables → Actions → New repository secret**:

- `MPT_LLM_API_KEY`: API key for the selected LLM provider. The workflow defaults to Gemini.
- `MPT_PIXABAY_API_KEY`: free Pixabay API key for stock footage (get it after signing in at https://pixabay.com/api/docs/).

Optional repository variable:

- `MPT_LLM_PROVIDER`: provider name matching MoneyPrinterTurbo's configured provider (defaults to `gemini`).

Do not paste keys into workflow files, commits, issues, or chat. The workflow stops with a clear error if either required secret is missing.

## Generate a video

1. Open the repository's **Actions** tab.
2. Select **AutoClip Global - Generate Telugu Short**.
3. Choose **Run workflow**, enter a topic, aspect ratio, and Telugu voice.
4. Wait for the run to finish and download the `autoclip-global-video` artifact.

The default output is a 9:16 Telugu short with Edge TTS narration and subtitles, using Pixabay footage. The script prompt targets roughly 55–60 seconds; actual duration can vary with narration speed and generated script length.

## Cost and rights safeguards

- This workflow selects Pixabay stock footage and Edge TTS; it does not select paid AI video-generation providers.
- The LLM provider may charge according to its own plan/API pricing. No API is guaranteed free or unlimited.
- Check each downloaded asset's current license and any applicable attribution/restrictions before publishing. No automated workflow can guarantee that every asset is copyright-claim-proof or that YouTube monetization will be approved.
- Generated artifacts are retained for 7 days by GitHub Actions.
- This workflow does not publish to YouTube; publishing remains manual.

## Current scope

This is the first cloud automation step. It does not yet integrate the separate Agnes scene-generation service or character-reference continuity. Those require separate credentials and a tested workflow before being enabled.
