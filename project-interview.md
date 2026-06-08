# Project Interview Notes

## Project Title

Taste Analyzer — AI-Powered Music Taste Tool

## One-Sentence Project Summary

A web tool that pairs songs from a user-inputted list and uses AI-generated situational questions to help people understand what actually connects the music they value.

## Starting Point

A friend sent me a bias sorter — a tournament-bracket style ranker for an artist's full discography. While going through it, I noticed something: when I was forced to pick between two songs, I found I liked some of them a lot more than I thought I did. I also felt genuinely conflicted. Different songs had different things attached to them — memories, feelings, how much I actually listen to them versus how much I genuinely like them. It got hard to say which one was "better" when all of that was pulling at the same time.

I wanted to capture that conflict and the forced-choice aspect of it. I also just wanted to walk away with a real product — something you could actually use, not just a research paper or a presentation.

## Inquiry Question

Where can AI be used to learn more about people's personal tastes and implement that knowledge in a way that is useful to the individual without flattening or homogenizing their unique interests?

## Why This Question Mattered

I'm quite fond of odd stats about myself — my music taste, how many books I read in a month. It helps me realize and contextualize thoughts about myself so I can properly describe my interests or leanings. But the existing tools — stats.fm, Obscurify, Spotify Wrapped — mostly surface data about your listening behavior. They can quantify things like how obscure an artist is, or what your 49th most listened-to song is, which is cool. But they don't tell you why you listen the way you do, or what it means.

The question was whether AI could do something more useful than that.

## Research and Sources

- **Multi-armed bandit algorithm research** — recommendation algorithms start with exploration (figuring out what you like) and then shift to exploitation (pushing more of that at you). That's the mechanism behind why taste gets locked in over time.
- **Eugene Wei** — covered how TikTok moved away from social graphs toward preference and interest graphs, making recommendations specifically tailored to the individual rather than based on who you follow.
- **Kyle Chayka** — argues that even if individual feeds feel personal, personalization at scale still homogenizes culture broadly. His book Filterworld goes deeper on this.
- **Maggie Appleton and Adam Aleksic** — the ouroboros concept: people make content, AI trains on it, AI generates new content, new models train on that synthetic content, people see it and make more from it. A feedback loop increasingly detached from anything real.
- Additional sources across II.1–II.7 in the research map, including the NotebookLM synthesized reports and primary source readings.

## What I Found

I went in assuming algorithms flatten taste and culture. Some of my research supports that — Chayka makes a convincing case at a cultural scale. But at the individual level it's more complicated. Algorithms aren't pushing you toward the majority. They're pushing you deeper into your own niche, because that's what keeps you on the platform. Your taste isn't being flattened — it's being reflected back at you and then reinforced.

Both things are true at the same time, just at different scales. The ouroboros idea is broader context more than something that directly connects to what I built, though you could argue a similar cycle happens when people get pigeonholed into content niches over time.

## Source Verification

I used NotebookLM to create condensed reports and slide decks of each source as a starting point. But I usually ended up reading through parts of the original source after — I wanted to make sure what I was working with was actually in there, not just an AI interpretation of it.

## How Research Shaped the Project

The multi-armed bandit and Eugene Wei research gave me a more specific argument than I started with. The problem with algorithmic recommendation systems isn't that they don't know you — it's that knowing you is in service of keeping you engaged, not helping you understand yourself. That distinction shaped the tool directly. No engagement metric, no feed, no recommendations pushed at you. It asks, reflects, and stops.

The situational question format came from thinking about what existing tools miss. Stats.fm tells you what you listen to. It doesn't tell you why or what that says about you. Asking which song you'd reach for in a specific moment is a different kind of question than asking which one you played more.

## Research Dashboard / Approach and Engagement

Seven information interactions across the project, ranging from algorithmic theory (multi-armed bandit) to cultural criticism (Chayka) to platform analysis (Wei) to internet theory (Appleton, Aleksic). I used NotebookLM for condensed reports and synthesis, then checked against primary sources. My inquiry question didn't change, but my position on it did. I moved from "algorithms flatten taste" to something more specific: algorithms personalize at an individual level while potentially homogenizing at a cultural one. Those aren't the same thing, and figuring out the difference mattered for what I ended up building.

## AI Tools and Prompt Experiments

**Tools used:** Claude (brainstorming, direction, prompt engineering, project interview), Claude Code (app scaffolding and build), Google Gemini (early brainstorming), NotebookLM (research synthesis), Anthropic API (powers the live tool).

**What mattered most:** The prompt engineering for the comparison questions. Ten versions of the question prompt, three versions of the reflection prompt, nine test sessions. The biggest shift was from philosophical, abstract questions — "which version of losing control do you find more honest?" — to situational, physical ones — "which do you play at mile three when the hard part is still ahead?" I also had to ban specific situations that kept repeating (leaving somewhere, sitting in a parked car, waiting outside a door) and explicitly tell the model that positive, high-energy situations were allowed, since every early output was a downer.

The thing I learned: the reasoning field the AI writes to explain the connection between two songs determines the quality of the question. When the reasoning goes abstract and psychological, the question follows. Keeping the reasoning simple and specific pulled everything back toward what I was looking for.

## Process Page / Workflow and Pivots

Research ran weeks 6 through 8. The original plan had me landing on a direction earlier, but after a conversation with my professor I stayed in research mode longer since I hadn't found something solid after week 6. I picked the music taste analyzer in week 9 and started building.

Two reasons it felt right: I could actually finish it in the time I had left, and I was genuinely interested in it. Both mattered.

The build was fast — input screen, comparison engine, results screen, Netlify deployment. The hardest part wasn't the code. It was getting the questions to sound right. Nine test sessions and a lot of iteration. Claude Code handled the technical parts I didn't have experience with (API calls, state management, serverless proxy), but every call about what the questions should feel like was mine.

One thing that didn't go as planned: Claude Code replaced my carefully iterated prompt with a generic one when building the comparison screen. I didn't catch it until the fallback question started showing up in production. After that I maintained the prompts manually.

## Final Product or Outcome

A working web tool at taste-analyzer.netlify.app. You put in a list of songs — at least six — that feel personally significant. The app shuffles and pairs them. For each pair, the AI finds a connection between the two songs and writes a situational question based on that connection. You pick which song fits the moment. After all rounds, the AI writes a short reflection based on the pattern of your choices — naming actual sonic qualities and drawing a conclusion about how you listen.

Features: input screen with validation, pairwise comparison engine, progress bar, see reasoning button, undo, results screen with AI-generated reflection, hash routing, Netlify serverless proxy to keep the API key server-side.

## Product Page / Authorship and Synthesis

The questions and the reflection are the strongest parts. The question prompt took the most work — I knew what wrong sounded like and kept iterating until the outputs matched what I had in my head. The reflection does something the existing tools don't: it names the specific thing that connects your choices in language that actually means something.

Honest limitation: the tool leans more toward making connections between songs than helping people explain or explore their taste more broadly. It's also limited to users who have an Anthropic API key, which is a real barrier for anyone who doesn't have one set up.

Things I rejected: a ranked output, because ranking implies false precision — a song that beats one other song doesn't definitively outrank a song it never faced. Album art for v1, because the API integration added scope I didn't have time for. Spotify import for the same reason, and also because manual input is more intentional — you curate what goes in rather than dumping your entire listening history.

## What I Learned

AI is useful. It mostly depends on how you use it. The problem with most recommendation systems isn't the technology — it's what the technology is optimized to do. My tool uses the same AI toward a different end.

Prompt engineering is real design work. The difference between a bad prompt and a good one isn't technical. It's knowing what you want the output to feel like and being able to say why a given output falls short.

## Reflection Notes

**Click moment:** Picking this as my final project. Before that I felt like I was floundering — too many directions, no real one. Once I committed, I could actually work.

**Then vs. now:** I went in thinking algorithms flatten taste. I came out with a more specific argument: they personalize at the individual level while homogenizing at a cultural scale. Both are true, just at different scales.

**What I'd do next:** Prompt refinement, removing the API key barrier so anyone can use it without setup, playlist or library import (Spotify, iTunes, downloaded music), album art on the comparison screen, round-robin mode as an alternative pairing option.

## Private Evaluation Notes

*Keep in Canvas or private evaluation board — not for the public site.*

- Research ran longer than planned on instructor recommendation after week 6
- Direction wasn't finalized until week 9
- Build took approximately a week and a half
- Some prompt drift toward melodrama in reflection outputs is a known issue, not fully resolved
- See reasoning was the last v1 feature added

## Evidence to Include

- Screenshots of all three screens (input, comparison, results) in final state
- Example comparison questions — especially the strongest ones from test sessions
- Reflection outputs before and after prompt iteration to show the improvement
- Prompt log entries showing v1 through v10 with what changed and why
- The bias sorter that inspired the project (midwestindigoenjoyer.github.io/top-bias-sorter/)
- User flow sketch from week 9
- Screenshots of Netlify function logs showing successful API calls

## Links and Workspace Materials

- Live app: https://taste-analyzer.netlify.app
- GitHub repo for app: https://github.com/teliasont/taste-analyzer 
- Milanote board: https://app.milanote.com/1Wi9N01iBa3KDK?p=2mVWYvnvGuG 
- Sources: Kyle Chayka (Filterworld, The Age of Algorithmic Anxiety), Maggie Appleton (The Dark Forest and Generative AI), Adam Aleksic (Algospeak), Eugene Wei, multi-armed bandit algorithm research
- Tools used: Claude, Claude Code, Google Gemini, NotebookLM, Anthropic API, VS Code, Live Server, GitHub, Netlify, Google Fonts
