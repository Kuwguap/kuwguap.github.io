---
title: "The Shop Was Open. So Was the Back of the Shop."
date: 2026-11-17
layout: post
category: Case Study
tags: [cybersecurity, firebase, recon, case-study]
description: "A reader asked me to check if a vendor was safe to buy from. The shop worked fine. The back of the shop was wide open, about 58,000 customer documents, no password needed."
---

What's good everyone!

So this one started on a Tuesday evening, with a message from a reader. He'd ordered from a US vendor that advertised "1 to 2 hour delivery, digital and physical." He paid, the digital copy landed in his email as a PDF, and the physical copy never showed up.

Then the part that made him write to me. He had the document checked by a legal professional, and it came back forged. So he'd been walking around with something that looked official and, going by someone who actually knows this stuff, wasn't. He tried the vendor's WhatsApp, then the email, then the phone number, and got nothing back.

> Can you check if this company is even real? And whether they're safe to buy from.

That was the whole brief. Not a pentest, not an engagement, just a worried customer and a URL.

One thing before I go on, because it matters. I took all of this to the vendor before I wrote a word, and I'm only publishing because they gave me the okay to. Names are changed, everything else is as I found it.

### First Look

The site was good, honestly. Clean design, a price list, a little support chat bubble. The checkout asked people to upload government documents, which lined up with what the site claimed to do.

Three small things caught my eye while I was reading, and I only caught them because I was looking at the page source and not the page. Some routes answered with a "Checking your browser…" interstitial even though the site has no bot problem worth solving. The HTML was basically an empty shell, with all the real content rendered by JavaScript. And that JavaScript named a database service, right there in the code that loads it.

Front-end code is public by definition, anyone can read it with Ctrl+U or the Sources panel, it's all just there. So the question is never "can I see it." The question is "what does it let me reach without a password?"

### The Cookie That Wasn't a Lock

That "Checking your browser" page set a cookie called `hc_js_gate` with one line of JavaScript and then reloaded. That's not security, that's a speed bump for crawlers.

I opened dev tools and added the cookie by hand. Reloaded, and the gate was gone. Behind it wasn't an admin panel or a login screen, just the same shop again, which actually told me something useful. There was no back office on the public site at all, so the data had to live somewhere else.

### The Database Was One Line of JavaScript Away

The app's config file named the project and shipped a public API key, the kind every Firebase app has to put in its front end. On its own that key proves nothing, it's an address, not a password.

So I took the address and pasted a plain read request into the browser's address bar, the way you'd open any other URL.

```text
…/projects/<project>/databases/(default)/documents/orders
```

The browser asked for nothing. No login, no token, no cookie. And it returned an order. Customer name, email, phone number. Home address with the apartment number. Payment status. A real person, in a real city, in a real house.

I hadn't guessed a password or found a bug in their code. I'd just asked their database a question it was set up to answer for anyone.

### Then I Looked at the Files

The order record pointed at uploaded documents, and the storage service had a listing address, so I opened that in a second tab. What came back was a page of JSON. File names, folder after folder, one folder per customer. Inside each one an `orders` folder. Inside that, folders named `license`, `insurance` and `sale-bill`.

I started paging. Each page held a thousand names and ended with a token to fetch the next one, so I kept going, one tab at a time over the evening, and the count kept climbing. Ten thousand. Twenty. Forty. The last page ended at 52,928 files. Add the order records, the support messages and the sales leads and you're at roughly 58,000 items, every one of them reachable by anyone who knows the address.

The names weren't anonymised either. They were the customers' own file names. Phone photos, scanned licences, insurance declarations, sometimes a person's full name typed straight into the filename.

Each customer record also carried a link to their uploaded driver's licence with a download token already attached. I clicked one. A licence photo opened in the browser. 2.3 megabytes, front side, name and date of birth readable. No login, no session, nothing but a URL the record had handed me. I clicked a second one to be sure, and then I stopped, because at that point I was staring at other people's identity documents and there was no reason to keep going.

### Somebody Had Already Been Here

While I was paging through the records I found one that didn't belong, a test account with the email `probe@example.com`, and a field written into a real customer's record that just read `was-here`. There were also two small images sitting at the top of the storage bucket, one named after a "zcode" and one named `poc.png`, the kind of marker a tester leaves to prove they got in.

That mattered for the story I ended up telling the owner. This wasn't a fresh hole. Somebody had found it before me, and nothing had been fixed.

Oh, and the coupon list was readable too. Most of it was normal discount codes, but three weren't, `ZCODE99`, `ZCODE100` and `ZCODE150`. I applied `ZCODE100` to a real $205 basket and the total came back $0.00. I didn't place it, the number was the whole point. Nobody had to break anything to get a free order, they just had to read a page.

### So What Does It Add Up To

None of this needed an exploit. It needed reading the page source. It needed clicking a link the app had already put in front of me. Then paging through the results. That's it.

A customer got scammed, maybe by the vendor, maybe by someone else using the vendor's name, and he asked me whether the site was safe. The honest answer turned out to be: the shop works fine, but the back of the shop is open.

And let me own something, because glossing over it would be dishonest. I paged way further than I needed to. One order and one licence already proves the door is open, but I kept going to see how far it went, and that turned out to be 58,000 items. Opening a stranger's licence is opening a stranger's licence, whatever your reason. That's why I stopped when I did, took the whole thing to the vendor, and didn't post a line of this until they said I could.

If you're fixing something like this, almost none of it is a rewrite, it's config done carefully and in order. Stop anonymous listing on the bucket and the database first, because requiring a signed-in user for reads kills the "walk the whole shelf" move in one line. Then scope reads to the owner and not just to "logged in". They had auth, they just never did the check after it. Turn off the public download tokens on those licences. Rotate them and serve documents through short-lived links that expire in minutes. Close the side doors one by one. The customer list, the coupon table, the chat transcripts, the receipt endpoint all answered strangers, and each needs its own rule. And retire those giveaway coupons. A 100%-off code anyone can read isn't a discount, it's a pricing bug sitting in public.

One more, and it's the uncomfortable one. With public listing on for who knows how long, you have to assume someone already has a copy, so treat the fix as containment and not a secret you restored. When a database full of driving licences and home addresses has been sitting open, the decent thing (and in a lot of places the legal thing) is to tell the customers, plainly.

The thing I keep coming back to is this. Every modern web app ships its database address in the browser, that's normal and fine. What's not fine is treating "we have an API key in the front end" and "our data is protected" as the same sentence. The key is just the address on the envelope. The rules are the lock on the door, and this vendor didn't have one.

I'll probably write up more of these as readers send them in, so if something smells off about a site you bought from, send it my way.

kuwguap out.
