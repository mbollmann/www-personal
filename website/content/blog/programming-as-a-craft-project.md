---
Title: Programming as a craft project
description: I've thought about quitting my involvement in the ACL Anthology because of generative AI. What makes me feel so repulsed by AI for programming tasks sometimes?
date: "2026-12-20"
layout: blog
---

Several times over the past year, I’ve felt like quitting my involvement in the [ACL Anthology development](https://github.com/acl-org/acl-anthology/) because of generative AI.  Every time I see another vibe-coded feature implementation, or read an obtuse LLM-generated "summary" of one, I get this visceral gut reaction to it that makes me want to flip the figurative table and just walk away. But AI has also enabled new, shiny features that would have taken way longer to do – maybe not even have been feasible – without it. Why do I sometimes feel so repulsed by it?
<!--more-->

- - -

### Programming before and after AI

Even though I studied computational linguistics and have no formal computer science education, I always had a passion for programming.  I typed in listings in Commodore 64 BASIC when I was a young kid, then later, on my first PC, played around with Turbo Pascal and Visual Basic.  Over the years, I learned – to various degrees – C and C++, Perl, Prolog, Python, PHP, Ruby, Rust, and maybe more that I can't remember.

{{< figure src="C64_startup_animiert.gif" caption="Commodore 64 start-up screen" >}}

Initially, I programmed just for the fun of it, not really building anything to share with the wider world. During my PhD, I programmed (kind of amateurishly, I would say today, as my webdev knowledge wasn’t very strong then) an [annotation interface for historical texts](https://github.com/comphist/cora) that would be used by our collaborators.  In 2019, when I had some months off between postdoc contracts, I’ve started coding for the ACL Anthology, [rebuilding the entire website](https://www.aclweb.org/adminwiki/index.php?title=2019Q1_Reports:_Anthology_Director) with a static site generator.  I’ve been [developing for the Anthology](https://aclanthology.org/info/credits/) ever since, regularly working on new features or helping to improve the tooling, which among other things led to the creation of the [`acl-anthology` library on PyPI](https://pypi.org/project/acl-anthology/).

All of this was before the advent of generative AI and coding agents.

I’ve definitely been a late adopter of AI tools, and am probably still on the more conservative side when it comes to using them, compared to many people I know. In the beginning, I think that was mainly because I’ve been skeptical about the reliability of their output, given that I know and [teach](https://liu-nlp.ai/lang-tech/) how these things work. But there’s no doubt anymore that AI can do incredibly powerful things.  People develop entire [open-source alternatives to Adobe’s Creative Suite](https://craft.wiki/), some even [vibe-code their own office suite](https://www.msn.com/en-gb/technology/software/i-replaced-microsoft-365-with-an-office-suite-built-using-claude-and-it-worked-better-than-i-expected/ar-AA2iX5OG).  Why not tap into this potential?

### The joy of crafting things

Do you know [book nooks](https://en.wikipedia.org/wiki/Book_nook)?  I can’t go to a bookshop anymore without seeing several DIY kits for book nooks on the shelves.  They come with sheets of laser-cut wood pieces and tiny stickers, and require hours of careful piecing-together with pincers, glue, and curse words.  I made one earlier in 2026:

{{< figure src="booknook.jpg" caption="Picture and a close-up of a book nook I built during 2026" height="26em" >}}

Whether you enjoy crocheting, origami, woodworking or, well, building book nooks, we clearly find an appeal in hand-crafting our own things.  You can buy a sweater from the store, but if you knit it yourself, you might feel a lot prouder wearing it, and you might even find the process of making it to be fulfilling or relaxing.

Programming, I have come to realize, is a lot like a craft project to me.

I enjoy the process as much as, if not more than, the result. And I certainly feel quite differently about a piece of software I’ve designed, conceptualized, and coded myself than a tool I just downloaded from somewhere on GitHub, or one that an AI has made for me.

Perhaps nowhere is this more evident than in my slightly obscure hobby of [typesetting piano scores](https://github.com/mbollmann/lilypond-scores/) in [LilyPond](https://lilypond.org/), a markup language not unlike “LaTeX, but for sheet music”. Most of the sheet music that I typeset already exists. You can legally download it for free in PDF form (as is common with a lot of older, classical music). Yet there is something deeply satisfying to me about constructing a score note by note and slowly seeing the pieces come together.

{{< figure src="lilypond.png" caption="Snippet from a piano piece that I typeset in LilyPond" height="16em" >}}

Outsourcing this to a machine would entirely defeat the point for me, just as you don’t buy a DIY book nook kit to then let a robot assemble it.  Why would you outsource the fun to AI?

<!-- ### The price of automation -->
### I can't get no satisfaction

I have started using Claude Code for individual tasks, and it _is_ amazing what it can do.  I've used it to build a small tool for recurring course management tasks, like distributing student submissions to course assistants by sorting them into folders, or turning their feedback from an online spreadsheet into nicely-formatted PDF documents.  I've used it in the process of writing this blog post, to construct a command for pasting two images next to each other using [`magick`](https://imagemagick.org/command-line-processing/), and to make some CSS layout tweaks.  And I've also used it for my work on the ACL Anthology, for example to implement [a larger conceptual change to its internals](https://github.com/acl-org/acl-anthology/pull/11420) in about a day that might have taken me a week or two to implement by hand.

And yet, while I can appreciate how AI freed up a lot of my time this way, time I could use on other hobbies or to implement even _more_ features for the Anthology, I can already feel that I care much less about this code implementation than previous ones I crafted by hand.  Like Julien Danjou says, [something real gets lost](https://julien.danjou.info/blog/the-flow-is-gone/) in the process of outsourcing work to AI agents:

{{% blockquote author="Julien Danjou" source="The Flow is Gone" sourcehref="https://julien.danjou.info/blog/the-flow-is-gone/" %}}
[T]he deep satisfaction of _thinking through_ a hard problem, turning it over in your head until the shape of the solution reveals itself, that’s fading.
{{% /blockquote %}}

I mourn this loss.  And while there is, of course, a difference between craft projects done for personal enjoyment and professional projects done to deliver a product, the ACL Anthology lives in a weird space between the two.  It’s connected to my professional community, yet it is also volunteer work.  No one pays me for it.  If I don’t get some level of personal satisfaction out of it, there is little reason for me to continue doing it.

### The foolhardiness of vibe-coding

So why don’t I just continue tinkering the way I like to, and let others build shiny features with the help of coding agents, if they wish?  After all, it’s not like I’m working for a video game company that [mandates the use of AI for everyone](https://bsky.app/profile/kerrblimey.bsky.social/post/3n4v3dz4btc2g).  Still, if only it were that simple.  Just as smoking has a negative effect on bystanders, so does vibe-coding on those who maintain the code base.

For one, there is a real risk to outsourcing your thinking that means you’re more likely to introduce subtle bugs or inconsistencies that might not show directly, but will come back to bite you or your fellow developers at some point.  As Julien puts it:

{{% blockquote author="Julien Danjou" source="The Flow is Gone" sourcehref="https://julien.danjou.info/blog/the-flow-is-gone/" %}}
[I]f you’ve never held the full system in your head, you don’t know which questions to ask, and you won’t catch the bugs that live in the gaps between modules. That’s the real risk for AI-native developers: not that they’ll miss the feeling, but that they’ll miss the traps.
{{% /blockquote %}}

Of course, using a coding agent does not automatically equate to "never holding the full system in your head" – you can direct one to implement features in a way that is guided by your knowledge of the code base and your conscious design decisions – but in my observations, the "pure vibe-coding" approach is the much more common one, and also what is naturally encouraged by this technology.

{{< figure src="xkcd_writing_is_communication.png" caption="Excerpt from the recent [xkcd #3338](https://xkcd.com/3338/)" height="16em" >}}

There is also a certain level of brazenness to producing a large volume of output with an LLM and then expecting a human to volunteer time to try and make sense of it.  This is what’s driving the [peer review crisis in academic publishing](https://www.cambridge.org/core/journals/data-and-policy/article/peer-review-crisis-and-the-future-of-scholarly-publishing-notes-from-the-editorial-frontline/B6F003950FDE4CA8D1B9E1701826F35F) that even [smaller journals are feeling](https://www.nejlt.org/post/2026-longer-processing-times/), and it also applies to software projects where code review is the norm before accepting a change.  If you cannot be bothered to write an e-mail, why should I be bothered to read it?  If you cannot be bothered to conceptualize the problem, develop a mental model of the code, and reason about your changes, why should I be bothered to review the outcome?

And this, I believe, is what makes me so viscerally angry sometimes when I see purely AI-generated feature suggestions.  It feels disrespectful of my time.  And it deteriorates everyone’s mental model of the code base in the long run.

### Some guiding principles

I’m not a professional software developer, so I won’t pretend to know what’s best for a team working on a shared code base.  But I know what’s needed for myself to stay interested in contributing to a coding project, and I think it comes down to these principles:

1. **I want to retain a mental model of the code base.**  At least of the important parts.  If I decide to use an LLM for some things, I still want to be the one making conscious design decisions.  Likewise, I want to be able to understand code that other people contribute.

2. **If I ask you to review code, I can explain it to you.**  This directly follows from the first point.  If I used an LLM to produce code, I can still explain the functionality and rationale to you.  I would feel like I’m violating basic expectations of human interaction if I couldn’t.

3. **If you cannot explain the code to me, I’m not interested in reviewing it.**  I will probably find the request low-key insulting.  No, AI-generated explanations don’t count.  You might as well just use another AI to do the code review, because what’s the point?

There’s a difference between projects where you just care about getting some stuff done, and projects that you do out of personal enjoyment.  For the latter, if AI-driven development without human understanding ever becomes the norm, I’m out.  I don’t get any satisfaction out of being a puppet master for AI agents (or worse, being the puppet), and I would like to keep the outsourcing of thinking that is already happening in many places as a result of AI as far away from my personal life as possible.

I’m not sure yet if I’ll always stick to these principles. They might evolve. But I want to continue to be able to craft things by hand. When that’s no longer viable, just replace me with an LLM altogether, and I’ll go find something else to do.
