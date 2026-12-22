# Dibatto for Claude

Dibatto is a podcast studio with an AI co-host. Bring one topic, one public article or a transcript, and it helps you plan a 20-minute episode, practise your argument against a skeptical co-host in text, and choose clip candidates with caption and newsletter drafts. None of that needs an account.

This plugin connects Claude to Dibatto and adds three skills that keep the work honest: facts taken from an article are checked before they go in a plan and anything unchecked is marked, rehearsal waits for your own replies, and clips keep your actual words. If you sign in, Claude can also read your own shows, rundowns, episodes and transcripts, and prepare a sourced rundown or a private episode draft after you say yes. Recording, audio, video and publishing stay in the Dibatto app.

## What it connects to

- **One remote server:** https://dibatto.com/mcp (the only address the plugin contacts). It runs nothing on your computer.
- **Sign-in:** not needed for the three workshop tools. The nine studio tools ask you to sign in to Dibatto on Dibatto's own page, where you approve three permissions: reading your studio, preparing a rundown, and preparing an episode draft. The plugin holds no private details; your Claude client keeps the connection.
- **Data sent to Dibatto:** the text Claude passes for you. For the workshop tools that is one public subject or public article address, the claim and replies you rehearse, and the transcript text you paste, with private details removed first. For the studio tools it is the show, episode, rundown and date you pick, and a working title if you give one.
- **Public search:** only when you ask for it, the episode plan tool sends public subject keywords to Crossref, a public index of scholarly works.
- **Data returned to Claude:** episode plans, rehearsal challenges, clip candidates with title, caption and newsletter drafts, and, when signed in, your own shows, dated rundowns with citations, episodes, transcripts with timed speaker turns and post-production state.
- **What is kept:** two tools save something in your Dibatto account, a prepared rundown and a private episode draft, and only after you approve. A share link, made only on request, carries a copy of the draft, and anyone with the full link can read it. How Dibatto handles what it receives is described in its privacy policy.
- **Charges:** no tool takes a payment or buys anything. Preparing a new sourced rundown runs research work for your show on your Dibatto account, and what your plan allows is decided by Dibatto, so Claude asks first.

## Tools

| Tool | What it does | Sign-in | Type |
| --- | --- | --- | --- |
| `build_episode_rundown` | Reads one public article or checks a reference page for a public topic, and returns an opening, three debates and a close for a 20-minute episode | Not needed | Read-only |
| `spar_with_cohost` | Challenges one claim at a time over three rounds, waiting for your reply between rounds | Not needed | Read-only |
| `pick_transcript_clips` | Picks up to five excerpts from transcript text you supply, with title ideas, caption guidance and newsletter copy | Not needed | Read-only |
| `dibatto_list_shows` | Lists the shows in your Dibatto studio | Needed | Read-only |
| `dibatto_get_show` | Reads one of your shows, its co-host and research beat | Needed | Read-only |
| `dibatto_get_rundown` | Reads the saved, dated rundown for one show with its citations; starts no research | Needed | Read-only |
| `dibatto_prepare_rundown` | Prepares a cited rundown for one show; may run new research on your account | Needed | Write, asks first |
| `dibatto_list_episodes` | Lists or searches your episodes, in pages | Needed | Read-only |
| `dibatto_get_episode` | Reads one episode, its notes, chapters, factual review flags and current state | Needed | Read-only |
| `dibatto_get_transcript` | Reads the existing transcript and timed speaker turns of one episode | Needed | Read-only |
| `dibatto_get_wrap_status` | Reads post-production progress for one episode; starts nothing | Needed | Read-only |
| `dibatto_prepare_episode` | Creates a private episode draft in one of your shows | Needed | Write, asks first |

## Skills

| Skill | When it triggers |
| --- | --- |
| `episode-workshop` | "Make a 20-minute rundown about local libraries", "be a skeptical co-host for three rounds", "find clip candidates in this transcript". No account needed. |
| `prepare-episode` | "Pull today's rundown for my show", "write an episode brief from my Dibatto rundown", "save this as a private draft". |
| `review-transcript` | "List my recent Dibatto episodes", "summarize last week's transcript", "is post-production finished on my latest episode". |

## Signing in

You can use the episode plan, the rehearsal and the clip picker straight away, with no account.

Claude asks you to sign in only when you ask for something from your own Dibatto studio, such as your shows, a saved rundown, an episode or a transcript. You sign in and approve the permissions on Dibatto's page. Claude never sees or asks for your sign-in details in chat.

## Example prompts

- "Plan a 20-minute episode on whether local libraries should open on Sundays, then spar with me for three rounds, then find clip candidates in the transcript I paste."
  Uses `build_episode_rundown`, `spar_with_cohost` and `pick_transcript_clips`. Expected: a timed plan with an opening, three debates and a close, each fact marked checked or unverified; three challenges, one at a time, each waiting for your reply; and up to five clip candidates in your actual words. No account is asked for.
- "Be a skeptical co-host and challenge my claim that a podcast always needs two hosts. Start round one."
  Uses `spar_with_cohost`. Expected: one pointed challenge, then Claude waits for your answer before round two.
- "Pick up to five clip candidates from this transcript and draft a short post for each."
  Uses `pick_transcript_clips`. Expected: candidates with timestamps only where your transcript had them, plus caption drafts for you to post yourself. Nothing is rendered or posted.
- "Write an episode brief for Friday from my Dibatto rundown and save it as a private draft."
  Uses `dibatto_list_shows`, `dibatto_get_show`, `dibatto_get_rundown` and, after your yes, `dibatto_prepare_episode`. Expected: Claude asks you to sign in, writes the brief from the saved citations, then asks before creating the draft and gives you the link the tool returns.
- "Summarize my latest episode and tell me whether post-production is finished."
  Uses `dibatto_list_shows`, `dibatto_list_episodes`, `dibatto_get_episode`, `dibatto_get_transcript` and `dibatto_get_wrap_status`. Expected: a summary with quoted moments from the saved transcript and each processing step as Dibatto reports it. Nothing is started or changed.

## Limits and boundaries

- Text only. The connector does not record, create audio or video, render clips, or publish. Claude will not say an episode was recorded, produced or published.
- Claude asks for your explicit yes before `dibatto_prepare_rundown` or `dibatto_prepare_episode`, and before making a share link. One yes covers one action.
- A share link carries a copy of the draft. Anyone with the full link can read it. Claude never sends it to anyone.
- Facts from an article are checked against what the tool actually read or what you supplied. A page title or a pasted address is not treated as evidence. Anything else is marked unverified.
- Claude does not invent quotes, sources, replies, timestamps or progress.
- The episode plan takes one public subject or public article of up to 500 characters. A rehearsal claim or reply is up to 500 characters. Transcript text for clips is up to 26,000 characters.
- Only your own shows and episodes are visible when signed in.
- Creating or changing a show, recording, post-production and publishing happen in the Dibatto app.
- No outreach to guests or anyone else, no collection of email addresses, and no suggestions of other products.

## Troubleshooting

- **Claude says the Dibatto tools are missing.** Connect the Dibatto connector in your Claude client, then ask again.
- **Claude asks you to sign in for a simple topic.** The episode plan, rehearsal and clip tools need no account. Ask for one of those by name, or say you want to work without your studio.
- **Your show list is empty.** Shows are created in the Dibatto app. Create one there, then ask again.
- **No rundown or transcript comes back.** None is saved yet for that date or episode. Claude can prepare a rundown if you approve it; transcripts come from recordings made in the Dibatto app.

## Privacy, terms, support

- Privacy: https://dibatto.com/legal/privacy
- Terms: https://dibatto.com/legal/terms
- Support: https://dibatto.com/about
- Developer guide: https://dibatto.com/developers
- Website: https://dibatto.com

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Soxoa LLC.
