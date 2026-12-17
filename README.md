# Feed Analysis: Medium

Give Claude one Medium author's profile link. It reads that author's recent posts and writes a detailed, best-guess markdown analysis of what they think, organised by subject.

It is a Claude skill, packaged as a plugin. There is a sister plugin for LinkedIn (`feed-analysis-linkedin`), and each one only accepts links for its own platform.

## What you get

One file, `<author>-analysis.md`, with:

1. **TL;DR** with the main subjects and positions. The first lines say what was actually covered, and which positions rest on posts that were only partly read.
2. **Scope**: the date range, how many posts were read, which limits were used, how deeply the long posts were read, and anything missed or paywalled.
3. **One section per subject**, with the author's reasoning, short quotes and post numbers (M12, M44).
4. **Claims to check**: up to about eight factual claims the author leans on, each labelled "not verified". It reports what they said. It does not fact-check them.
5. **Ignored media**: the images and videos it did not use, or a plain statement that images were not viewed.

## Requirements

- Claude Code, Cowork or claude.ai with the **Claude in Chrome** extension, in a Chrome where you are signed in to Medium.
- A Medium membership if the author has member-only posts you want it to read. Without one, it reads the public posts and lists the rest as unread.
- A paid Claude plan with enough room for a long run. Reading is the slow part.

## Install

From a shell with Claude Code:

```
claude plugin marketplace add dalecook/feed-analysis-medium
claude plugin install feed-analysis-medium@dalecook-medium-tools
```

Or from inside a session:

```
/plugin install feed-analysis-medium --marketplace dalecook/feed-analysis-medium
```

## Use

Ask Claude, or call the skill directly, with just the link:

```
Analyse https://medium.com/@someone
```

The defaults are the last **3 months** and at most **60** posts, whichever limit comes first. To change either one, say so in the same message:

```
Analyse https://medium.com/@someone for the last 12 months
Analyse https://medium.com/@someone last 100 posts
```

The file always states the limits that were used and whether the time window or the post cap ended the run.

## How it reads long posts

Medium posts are long, so reading depth matters. The skill works out how long each post really is, then:

- Posts of about 3,000 characters or less are always read whole.
- If reading everything whole would be modest (about 30,000 tokens or less), it just does that and doesn't ask.
- Otherwise it asks once how deeply to read the long posts, showing an approximate token cost for each option and a "won't fit" mark where an option is too big: title and first third, title and last third, first and last third (the recommended default), or the full post.
- If you don't answer, or nobody is watching, it uses the recommended option and says so in the file.

The file records which option was used, how many posts were read whole and how many in part, and what was not read, so you know which parts of the analysis are inferred.

## How it works

- It checks you are signed in to Medium. If you aren't, it stops and tells you what to do. It never asks for or types a password, and it never works around a paywall.
- It checks the link is one person's own profile. Publications and any page that gathers articles from many authors are refused, with an explanation, and nothing is collected.
- It scrolls the profile, collects every post inside the limits, newest first, and reads the bodies through your own signed-in session.
- If an author's posts redirect to their own domain (for example `name.medium.com`), it follows them there.
- It keeps working notes while it reads, writes the analysis from the notes, then checks five specific figures, names or quotes in the finished file against the text it collected before delivering.

## Things you should know first

- **Check Medium's terms.** The skill reads pages through your own signed-in browser, but automated access to a site can still be restricted by its terms. Use it for personal research, keep runs reasonable, and respect paywalls. You are responsible for how you use it.
- **It's an interpretation.** The output is a best guess at someone's views from what they published. A feed isn't a full picture of what anyone thinks, and people sometimes write on assignment, in character, or about reprints of older work. Treat it as a starting point for your own reading, not as a verdict on a person.
- **Be careful with what you do with it.** It builds a profile of a named person. Don't publish it or act on it without checking the sources yourself, and don't republish their paywalled text.
- **Partial reads.** On a long feed the default reads the first and last third of each long post. That can miss the argument in the middle. The file says exactly what was and wasn't read.
- **Page layouts change.** If Medium changes its pages the skill can break. If it does, please open an issue with what you saw.
- **One person per run.** It analyses a single author's own feed.

## Licence

MIT. See `LICENSE`.
