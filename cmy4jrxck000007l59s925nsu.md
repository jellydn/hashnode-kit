---
title: "From a Frustrated Kindle Owner to an Open-Source Contributor"
datePublished: 2026-12-26T15:01:29.862Z
cuid: cmy4jrxck000007l59s925nsu
slug: from-a-frustrated-kindle-owner-to-an-open-source-contributor
cover: https://cdn.hashnode.com/uploads/covers/56ee654dbcca2d711e191e2a/dd212f33-317e-4fdd-8bb5-6f50233f2954.png
tags: amp, kindle, inkwell, eink, verso

---

A few weeks ago, I spent S$137.70 trying unsuccessfully to recover my Amazon account.

That frustrating experience led to two blog posts:

- [When Customer Support Costs More Than the Product Itself](https://blog.productsway.com/when-customer-support-costs-more-than-the-product-itself)
- [I Gave My Kindle a Second Life with Linux](https://blog.productsway.com/i-gave-my-kindle-a-second-life-with-linux)

Today, the story continues with a new open-source project: **Verso Inkwell**.

![](https://cdn.hashnode.com/uploads/covers/56ee654dbcca2d711e191e2a/06eb10ac-6334-4b2a-b4cb-e5b41d2c4ff4.png align="center")

## Finding the Missing Piece

After installing Inkwell, I had greater control over my Kindle. I could run Linux applications, access my personal book server and build my own tools.

However, something was still missing: a great reading experience.

That's when I discovered [Verso](https://github.com/ShaderCompilation/Verso), a lightweight e-book reader written in Rust, focused on typography, performance and simplicity.

There was just one problem. It didn't work under Inkwell.

## From Reporting a Bug to Maintaining a Fork

On December 17, I opened an [issue](https://github.com/ShaderCompilation/Verso/issues/102) to investigate why Verso couldn't run without Amazon's system services.

What initially looked like a simple launcher issue turned into a more interesting engineering challenge:

- Running applications from storage that doesn't allow executable files.
- Managing sleep and wake without Amazon's power management service.
- Restoring Wi-Fi after suspending the device.
- Controlling the frontlight directly through Linux.

I submitted a proof of concept upstream. Since the maintainer preferred to keep Inkwell compatibility outside the main project, I decided to maintain a dedicated fork.

That's how [Verso Inkwell](https://jellydn.github.io/verso-inkwell/) was born.

*How I brought Verso to my eight-year-old Linux Kindle.*

## My Reading Experience Today

On my Kindle Paperwhite 4, I can now enjoy:

- Fast page turns and clean typography.
- Offline dictionaries, bookmarks and highlights.
- Access to my BookOrbit library through OPDS.
- Reading progress synchronization.
- Automatic sleep and Wi-Fi recovery.
- Seamless navigation between Verso and Inkwell.

Not bad for a device released in 2018.

## Building with AI, Testing on Real Hardware

I used #Amp as my AI coding agent to help implement the compatibility changes.

Working with embedded Linux is quite different from building a web application. Passing automated tests is important, but you still need to pick up the device, press the power button and see whether it actually wakes up.

This project was a good reminder that AI can accelerate software development, but real-world validation remains essential.

## What's Next?

The latest experimental release is available on GitHub. I'm also working towards making Verso available directly through Inkwell's application catalogue.

The project is still experimental, with compatibility currently verified on the Kindle Paperwhite 4.

- **Website:** <https://jellydn.github.io/verso-inkwell/>
- **Source code:** <https://github.com/jellydn/verso-inkwell>

Special thanks to the creators of Verso and Inkwell for their excellent work.

## Final Thoughts

What started as an expensive customer support experience has become one of my most enjoyable personal engineering projects this year.

I didn't recover my Amazon account through those calls. Instead, I discovered a new community, learned more about embedded Linux and contributed something back to open source.

Sometimes, the best upgrade isn't buying a new device. It's discovering what your old one can still become.

#LearnInPublic #BuildInPublic #OpenSource #Kindle #Linux #EInk