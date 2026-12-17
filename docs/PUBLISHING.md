# Publishing checklist (maintainer notes)

## 1. Put it on GitHub
1. Create a public repo named `feed-analysis-medium` under your account.
2. From this folder: `git init`, `git add .`, `git commit -m "Initial release"`, `git branch -M main`, add the remote and push.
3. Tag the release: `claude plugin tag --push` (creates `feed-analysis-medium--v1.0.0`).
4. Turn on Issues so people can report layout breakages.

## 2. Test the install the way a stranger will
```
claude plugin validate --strict --profile directory .
claude plugin marketplace add ./
claude plugin install feed-analysis-medium@dalecook-medium-tools
```
Start a session and run it on a profile with a short feed, then again from the GitHub address in a clean setup before announcing.

## 3. Versions
`plugin.json` sets `version`. Bump it on every change, or `claude plugin update` tells users they are already up to date. Never rename the plugin after release, because installs are recorded by `name@marketplace`.

## 4. Anthropic's directory (optional, after it has had some use)
- Submit from the developer portal at https://claude.ai/directory/manage. A paid claude.ai plan is required.
- The portal runs a safety scan and a policy review that the local validator does not. Expect questions about automated reading of a signed-in session and about paywalled content. The README and the skill both say plainly that it never works around a paywall.
- The icon in `.claude-plugin/icon.png` becomes the listing icon the first time it is saved or submitted, and changing it later does not change the listing. It is a plain abstract image with no Medium branding. Keep it that way.

## 5. Before you announce
- Add a sample output under `examples/` from an author who has agreed to it (your own is the obvious one). Do not publish analyses of other people without asking.
- Re-read the README caveats. They are the part most likely to be quoted back at you.
