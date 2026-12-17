---
title: "I Gave My Kindle a Second Life with Linux"
datePublished: 2026-12-17T13:02:37.874Z
cuid: cmxrkke9w000102nt1ab8er4b
slug: i-gave-my-kindle-a-second-life-with-linux
cover: https://cdn.hashnode.com/uploads/covers/56ee654dbcca2d711e191e2a/58d33154-be69-4644-9394-619acbc2e5e1.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/56ee654dbcca2d711e191e2a/38a40680-78f6-48f5-9c60-08b98e5003e2.png
tags: kindle, eink

---

In my previous article, [When Customer Support Costs More Than the Product Itself](https://blog.productsway.com/when-customer-support-costs-more-than-the-product-itself), I shared how trying to recover my Amazon Japan account cost me S$137.70 in international calling fees without resolving the issue.

I ended that article with a simple message: Bye bye Amazon Kindle.

But it turns out I didn't need to say goodbye to my Kindle. I just needed to say goodbye to Amazon's software ecosystem.

## Running Linux on My Kindle

I decided to jailbreak my Kindle Paperwhite and install [Inkwell](https://github.com/akaped/Inkwell), an open-source alternative to Amazon's interface powered by Alpine Linux.

My current setup:

- Kindle Paperwhite 4 (2018), purchased in 2019.
- 32 GB storage and approximately 512 MB RAM.
- Inkwell 1.1.0.
- Alpine Linux 3.24.2.
- Linux kernel 4.1.15.

![Inkwell home screen](https://raw.githubusercontent.com/jellydn/my-kindle/main/docs/images/home.png align="center")

It's fascinating how much you can still do with eight-year-old hardware.

I now have SSH access, custom applications, customizable typography and a Linux environment that I can experiment with.

And so far, I love the experience.

## My Books, My Library, My Device

One of the things I wanted was greater control over my digital library.

I set up BookOrbit on my Mac using Docker, backed up my Kindle books and imported my DRM-free Apple Books.

I also built a small native application in C that connects to my book server through OPDS, allowing me to browse, search and download books directly from my Kindle.

My reading workflow no longer depends entirely on a commercial ecosystem.

I've also been experimenting with open-source reading fonts, including Literata, Bitter and Atkinson Hyperlegible Next, to improve the reading experience.

## More Than an E-Reader

Once you have a programmable E Ink device, there are many interesting possibilities.

![My personal E Ink dashboard](https://raw.githubusercontent.com/jellydn/my-kindle/main/docs/images/dashboard.png align="center")

I've customized my Kindle to display:

- Weather and calendar events.
- Reading progress.
- Personal to-do items.
- AI subscription usage through CodexBar.

I've also built a native Todo application using Inkwell's UI library.

Instead of buying another device, I'm discovering new ways to use something I already own.

## Is It Better Than the Original Kindle?

For me, yes.

Not because everything is faster or more polished, but because I have more control.

There are still limitations. Ghosting needs improvement, some reading applications have compatibility issues, and features such as dictionaries, highlights and annotations are still missing from Inkwell's built-in reader.

However, I can investigate these problems, report issues, propose fixes and contribute to the project.

That is the beauty of open-source software.

## Learn in Public

I've created a repository to document my experiments, configurations, custom applications and lessons learned.

**GitHub:** [**jellydn/my-kindle**](https://github.com/jellydn/my-kindle)

Everything is available under the MIT license.

If you have an old Kindle sitting in a drawer, you might want to explore [Kindle Modding](https://kindlemodding.org/). Just remember to check your device and firmware compatibility before making any modifications.

## Final Thoughts

A frustrating customer support experience unexpectedly turned into an enjoyable engineering project.

I spent S$137.70 trying to regain access to my Amazon account. In the end, what made my Kindle more useful wasn't Amazon's customer support. It was the open-source community.

Sometimes, you don't need better hardware. You just need better software and the freedom to decide how to use it.

Bye bye Amazon.

Hello, Linux.

#LearnInPublic #BuildInPublic #OpenSource #Kindle #Linux #EInk