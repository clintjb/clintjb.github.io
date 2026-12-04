---
layout: post
tags_color: '#666e76'
title: 'A Weekly Automated Post'
date: 2025-06-21
description: A blog post generated with LLMs based on this weeks Hacker News.
tags: [digitalization, GPT, hacker, news, tech, LLM, automation, blog]
categories: [digitalization]
comments: true
image: '/images/posts/2025/weekly.jpg'
---
![](/images/posts/2025/weekly.jpg)

_⚠️ **THIS POST IS GENERATED WITH LLMs**: This post is newly generated a few times a week based on trending articles from hacker news. It takes the tone of my writing style, takes the topic from Hacker News - throws in some LLM magic and generates this post. Please be aware I don't read what gets generated here - it means I may agree, I may not - its a crap shoot - its not meant to be an opinion piece but merely [an experiment](https://github.com/clintjb/Weekly-Post) with the services from [OpenRouter](https://openrouter.ai) - last updated Friday 04 December 2026_

# Why I’m finally taking post-quantum cryptography seriously

My son recently got his first PC and we were discussing over breakfast that there’s more you can use PCs for than just playing games! 🤯

So we did what any slightly obsessed digital enthusiast father would do: we started thinking about a little project together. Something simple, something useful, something that could turn into a weekend lesson. That led to a Fortnite profile card idea, a bit of Python, a bit of automation, and one of those moments where you’re standing at the kitchen counter thinking, “Wait… is this actually the right analogy for something much bigger?”

Because here’s the thing: a lot of the digital world still runs on assumptions that feel solid until they aren’t.

Post-quantum cryptography is one of those assumptions.

I’m not a cryptographer. I’m just a father, a leader, a bit of a technology nerd, and someone who has spent years trying to make systems less fragile. And from that angle, post-quantum cryptography doesn’t feel like a theoretical future problem anymore. It feels like a practical operations problem that many organisations are still treating as “interesting, but not quite urgent yet.”

That’s the part that bugs me.

If you’re responsible for something long-lived — financial systems, identity, healthcare, government services, critical infrastructure, or even just your own digital life — the time to transition is now. Not in a panic mode, not in a “we’ll replace everything this weekend” mode, but in a clear-eyed, disciplined, continuous improvement mode.

For me, lean has always been about respect: respect for the flow of work, respect for the people using it, respect for reality. A lot of digital transformation fails because the strategy is polished but the operational picture is messy. Post-quantum crypto is exactly that kind of messy transformation.

It isn’t enough to say “we’re secure.” You have to know which systems touch the keys, which libraries, which certificates, which devices, which old APIs, which vendor promises, and which long-lived data might be harvested today and decrypted tomorrow.

That’s the real challenge.

We are all walking around with assumptions that are older than our children. The public key idea has been quietly doing its job for decades. It’s like the old fridge in the back room: nobody notices it, it just keeps things cold. But one day you find out the compressor is on borrowed time. You don’t want the discovery to happen after the milk has gone off.

If you’re asking what this actually looks like in practice, I think it starts with humility.

Start with a map. What cryptographic systems do we depend on? Which of them are exposed to quantum risk? Which of our vendors are ready, which ones are bluffing, and which ones we haven’t asked at all? What data do we handle that needs to remain confidential for ten, twenty, or thirty years? What happens if someone records it now and decrypts it later?

Then move to sequencing. Not everything can change at once. Some systems are easy, some are expensive, some are politically awkward, and some are just plain old. That’s normal. The mistake isn’t that the path is uneven. The mistake is pretending it isn’t.

Then test. Test like you mean it. Because migration is where theory meets reality, and reality usually has a few surprises. Compatibility, performance, certificate chains, embedded devices, firmware, supply chains — all of it can throw a spanner in the works. If you’re doing this properly, you’re not trying to make one grand leap. You’re trying to build a safe, repeatable transition.

I like to think of it a bit like cooking brisket properly. You can’t just crank the heat because you’re hungry. You need a steady temperature, patience, and enough awareness that the thing you’re protecting might be ruined by trying to force it. Same with cryptography. You don’t want to “move fast and break things” when the thing being broken is trust.

You want a calm, continuous improvement cycle: understand the value stream, reduce waste, make the next system better, and don’t let perfection become the enemy of progress.

There’s also a leadership angle here that I find genuinely interesting.

This isn’t only a security project. It’s a way of forcing teams to ask: what do we actually own? What do we depend on? Are we designing for a future we can’t fully control, or are we just patching today? In my experience, the best teams treat uncertainty as a design constraint, not an excuse. They build systems that can evolve. They choose standards and libraries that won’t leave them stranded. They ask their vendors tough questions before the contract is signed, not after the incident.

And maybe that’s the part I care about most.

I don’t want to make this sound mystical or catastrophic. I want to make it normal. If my son grows up in a world where a laptop can log into a game, sign a document, or move money, he should not have to wonder whether the locks were built for a future that didn’t exist. We have to leave the digital world better than we found it. That’s what leadership looks like when nobody is asking for a slide deck.

So, in the spirit of a quick and dirty reflection: if post-quantum cryptography has been sitting in the “interesting but not urgent” pile for you, it might be time to move it.

Not because you need to become a mathematician overnight, but because you need to become a better steward of the systems that depend on you.

Start small. Make a list. Ask one hard question. Test one migration. Talk to one vendor. Document one assumption that might be outdated. Then keep going. Continuous improvement isn’t just for factories and teams; it’s also for the quiet infrastructure that keeps the modern world from falling apart.

And maybe, while we’re at it, we can teach the kids that computers can do more than play games. They can help us build something more resilient.

{% include agent-hp/hp-005.html %}