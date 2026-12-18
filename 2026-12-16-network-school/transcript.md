# Transcript: Why decentralized social media doesn't scale to billions

Talk by Tom Casaburi at Network School, 16 December 2026.

- Video: https://www.youtube.com/watch?v=qD4Ja5r7OTg
- Slides: [slides.pdf](slides.pdf)

> Generated from YouTube's automatic English captions, so expect errors. The wording is the captions' own, apart from misheard names (such as Bitsocial, Seedit, 5chan and Rinse12) and some obvious mis-hearings, which were corrected. Where the recording and this text differ, the recording is right.
>
> Paragraphs starting with a dash (–) mark where the captions detected a change of speaker. The captions don't identify who is speaking, and some changes may be missed or wrong.

## Intro

[0:01](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1s) Maybe history in the making. We'll see if that if that's true. Uhhuh. All right. I think that's working. So, thank you for joining everybody. Um, today we are going to answer this question. Why decentralized social media doesn't scale to billions? I'm referring of course to the many years um that we've seen of development of these so-called decentralized social media projects. uh you know everybody's trying to compete with the big guys with big tech and yet it's not happened before. So let's see why. First of all uh I don't know if you guys have seen this post by Balaji. It was a few weeks ago.

## Balaji: "Crowds are inherently centralized"

[0:45](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=45s) Uh he said the crowds are inherently centralized. Uh so uh he's basically saying that we shouldn't really call it decentralized social. We should we should call it polycentralized social. So it's what you see right here and I completely agree with it. Uh in fact so we can see actually that um this is exactly what he's doing with Farcaster. This is my take of course I might be wrong but uh if you look at the original goal of Farcaster it was an open alternative to Twitter. uh whereas now he's rescoping into something smaller which is the network state protocol which is made of real users, real people which is why you see way less bots. I think this makes perfect sense. This is actually how you usually start a new social network. You start with quality and you start small. This is also what Facebook did if if you guys remember with Harvard.

[1:39](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=99s) – And so why do I agree? Well, uh this is where he's saying of I mean obviously uh if we were just one hub and that would be centralized. Uh he's making the case for polycentralized which is exactly right because moderation belongs to each hub and the users can just choose whichever hub they prefer. However, there's a big question and this is my take on it. How many hubs? What is n? So in theory, if the network were as decentralized in a sense as Bitcoin or BitTorrent, then it will be peer-to-peer and every single peer will be a hub. Is that even possible or is that you know way too ambitious?

[2:21](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=141s) Well, uh we have spent a lot of time on a design that actually gives uh moderation powers to every single node. So it's actually peer-to-peer. So let's see uh what we are trying to do and this is a an analogy that I'm really trying to convey here. Uh we are just trying to recreate the real world in digital form like we we um basically social media if you think about it it's it goes against reality itself. There's no uh admin uh you know uh global admin emperor of the world with godlike powers that can mute you and can literally like delete you if he doesn't like you. In the real world uh world you have uh the freedom to move at least physically speaking, right? Uh you have the um physical ability to change country. So we're basically trying to make it so you have an house in this world. uh you have your rules and nobody owns the ground

## Who is talking

[3:22](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=202s) right so we spent five years on this problem so this is not like a new vibe coded project that I just created just to make a quick buck uh no actually started before ch uh we've made a ton of commits it's 64 public repository so there's actually a lot of sub projects uh like for instance all the different anti-modder uh sorry anti-spam system uh moderation challenges and stuff it's a whole huge very ambitious project that started in 2021. It's three people, me um and another guy called Rinse12. He says anonymous.

## Four things a network with no owner makes possible

[3:57](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=237s) Um and I'm going to talk more about the team later. So, first of all, before getting into, you know, the uh technicalities and boring stuff, I'm just going to show you what is my vision. So, this is kind of a personal take. Uh however, this is where the project is going because I'm a co-founder. So, I kind of have a some pull I would say and um this is what I want the world to be, right? this is how I want social media to be because some some could say okay you're trying to decentralize stuff uh but maybe you just want you know to create chaos you just want to make money what is the vision so there's four things that only something like Bitsocial can do only some a decentralized network with no owner can do so first of all it's actually the most moderated social network ever uh because you know every node can moderate itself Now, I'm just going to give you one example here. Uh, let's say you have a your profile on Instagram, right? You get hateful comments. You hate that. You want to stop them. All you can do is report them, right? You report them to a set of moderators that belong to the uh corporation. Now, let's say it's a hub, something like Farcaster, you have to do pretty much the same thing. There's still a set of moderators that are not really you. Now, sure you can hide some comments, but what if you had full power over how moderation works at your profile level? So, you could implement like an AI moderation system that just works. Um, it's already developed by the community. You decide your own rules.

[5:28](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=328s) You are full control over your own space, your digital space online. That will be actually um an infinite number of polycentralized nodes instead of just a few. Second thing that I think is huge in this vision to say it's that well just like you have full power over moderation I just said you also have full power over monetization because if it's actually yours and there's nobody that can take it away from you there's no global admin then you also set the rules for monetization so that means for example mean tipping you might get a cut you might decide to uh put any sort of uh you know uh advertisement and even do crow crowdfunding uh I would say unstoppable crowdfunding it's technically possible especially with crypto of course because this is all possible with crypto because if we use banks I mean we go back to uh to centralization a third thing that I that I'm very excited about is what I call directories this is a new concept this is how I call them are basically voting pages uh so uh as I was trying to create like a decentralized Reddit for this project I I came across this problem. Uh if a user gets pics for example, it's theirs forever, right? Who here is familiar with Reddit?

[6:50](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=410s) Okay. So on Reddit, if you get like a very short name like pics and that's the pics community, then it's yours. So uh if it sucks then I mean users they have to create pics 2. They have to create pics something else. They cannot take the same exact name. Well, uh what if we were a voting page instead where uh every user will vote for which pics is best. So you can create your own pics alternative. It stays in the same um directory. So the voting list and the users will vote for which one is best and the user actually subscribes to the community raw address. So you don't you you don't even lose the audience uh once you know a better pix takes your place.

[7:35](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=455s) So we are also decentralizing name space. I think this is very important for decentralization. And a fourth one and this is the big one. This is what will probably like you know bring a lot of people into the project. Feed algorithms we're actually going to make a market for feed algorithms because if the app has no owner if there is no corporation behind the app then there is no incentive uh I mean there is no you know tyrant that has to force an algorithm on you. the users, they can just choose any algorithm, no algorithm whatsoever, and there can be an entire new market of feed algorithms. Now, this has never been done before because every single time the so-called decentralized network tries to make a new app, well, they still control the app. So, they still have to make money somehow. They have to show you ads uh with the algorithm. Whereas in our apps, there is no owner. Uh they um you know has the app. Uh there's no servers either. I'm going to explain how that works technically in a second. And by the way, this is just a concept, but we are going to have a flagship Bitsocial app next year. I believe by the end of uh 2027.

## The Bitsocial app (concept)

[8:43](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=523s) It's going to be a Twitter alternative and it's going to have kind of a feed algorithm selector. So the users can just even create their own algorithm actually uh change it. There's going to be a market for it. So that's very exciting. So we got into the vision. Now let's talk about uh you know what Bitsocial actually is. First of all, what

## What problem does Bitsocial solve?

[9:04](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=544s) problem does it solve? I think we all we are all very much aware of the problem. It's centralization of social media. Your identity is not yours. It belongs to a company. If it if they decide to ban you, you lose all your followers, which is crazy nowadays, right? Um and then of course it's a central point of failure, meaning the server can go down. There's one rule book for everyone. You cannot choose your own rules and so on. Okay. So, the social layer of the web as an owner, I personally believe that's kind of a a crime against humanity considering how uh reliant our economy is to these social media platforms. They have way too much power our uh over how our society cooperates. I think we can all agree on that. And and you know, there's many examples of this. There's been an article recently uh just this month about age verification which is being forced to edit users. Some are very angry about it but they cannot do anything about it because if they leave they lose all your all their followers so they cannot create an alternative uh to Reddit and they uses the same social graph. So it's really important that the social graph becomes public uh property um not owned by anyone just the ground where all the other apps are built on uh on top of.

## BitTorrent, a protocol that did scale

[10:18](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=618s) So there's actually a protocol that has already solved this on a technical level uh in terms of you know peer-to-peer connectivity that is BitTorrent. BitTorrent has run for over 20 years with no company hosting the files. It's actually one of the most uh I think interesting projects in this regard and how it works. It's a swarm model. The more users there are the faster it gets. The more users there are the more uh distributed the content is right. So it's the opposite of the server model which you know more readers there are the more cost there is now it's very important to note that many so-called decentralized social media projects actually use the server model even if it's a hub the hub is actually a server it's not a swarm right so this is I think uh quite important because we are using the swarm model we are not using the server model so what is it how does it work very quickly uh the community is a key pair uh so this is cryptography obviously uh

## How Bitsocial works

[11:17](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=677s) readers observe it as I said the more readers there are the more seeders there are so they make the content faster and routers only find peers so it's all open source by the way all our code is fully open source on GitHub as I said all the 64 repositories and stuff and it's built actually on IPFS el if anybody here is a developer they might recognize those uh we use them very heavily so what happens when you post uh I You sign the post. And here's the kicker. Now, this is a very innovative thing that I believe no other project has ever done before uh in decentralized social media. When you post, the other node, which could be a community, sends you back a challenge purely peer-to-peer. What is a challenge? A challenge is something that the user has to solve to uh be able to post. So, it could be it could be a moderation system. It could be AI moderation. It could be a payment, a balance, an SMS verification. It could be literally anything. This is very important because the challenge can be anything. It it's actually not defined at the protocol level. So by default uh the user it has full power over what kind of challenge they want to use. This is very important. We are going to show it later in a in a demo. And then of course you know the post is published and the the user see it. Why hasn't somebody built this already? You may

## Why hasn't someone built this already?

[12:43](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=763s) ask. Why is it taking so long? Why five years? What's up with that? Well, the browser is the breakthrough. Actually, the technology wasn't even there yet. So, we are in the cutting edge of this tech. Um, in fact, your tab now finally runs a node on the browser on Chromium. Even on Safari, like on mobile Safari, they finally released new transport protocols such as web transport that lets you connect purely peer-to-peer on your browser. And this is live today. We're going to show it uh later.

## Aren't there decentralized social networks already?

[13:14](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=794s) So uh what about the other decentralized social networks? Aren't they decentralized already? Well uh let's go there. So why aren't they uh reaching mass adoption? Yeah, that was the original question of this talk. So uh there's three reasons that people usually give. One is network effects. If I already have the followers uh on Instagram, why would I move? I don't really want to move. The second one is um onboarding. Of course, you have to maybe connect your wallet. That's uh too much in my opinion, which is why in our apps, by the way, you don't have to connect a wallet. It's not crypto-based. Another one is marketing. Um so these reasons are true but there is an underlying reason that is actually I believe um much more um noteworthy and that is the more users there are the more expensive it gets to run on those other on all those other decentralized social media projects. Uh so you always have to ask the question who stores the data who pays as it grows who can switch it off. That's really what it means um you know uh to understand if it's really uh decentralized or not right so let's go very quickly over a few of them we have the Fediverse there's Mastodon uh

## Fediverse, Bluesky, Nostr, Farcaster, Lens

[14:27](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=867s) you know who stores it's an instance an instance is just a server so the more users it has the more expensive it's going to get to run the average user is not going to run an instance that's like starting an entire new social network by yourself that's not going to happen Bluesky is uh quite Similar app index app views index everyone to build feed search. So the requirements are actually quite high. Um you know whoever runs an app view it's cost grows with with the whole network. So it's the same problem. Nostr has the same exact problem. It's relay operators uh you know they increase in cost as well the more users they have. Farcaster unfortunately has the same problem as well. Uh every full node keeps the whole network's data. So um and by the way this is a quick sidebyside I think we can go over this later once we discuss it but uh I think it's been pretty clear so far and then of course we have blockchain based social a blockchain based social is is also interesting because uh I mean it really doesn't scale if you put all the data in a blockchain the node requirements validated requirements are going to be just too high right over time so f all these five design have one pattern If you have um realized it you know the data might live on an instance

## Five designs, one pattern

[15:45](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=945s) server on app views relays snapchain full nodes in case of Farcaster the cost will grow with the whole network instance size really traffic. So there's always this choke point it's the either the instance admin the validator set of apps who can censor you. So none of these are censorship resistant that might work for a very small network you know if you want to build something small but they will not scale to billions of users while staying decentralized. That's just not how it works. It's pretty much math. So cost of growth with users, that's the part that we have discovered today. Whoever pays the bill holds the switch.

## Bitsocial's answers to the same questions

[16:20](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=980s) Uh so same three questions with Bitsocial. I think uh um it's quite clear at this point. So who stores it? Every community's own node actually stores the data. There's no central server, right? Which is actually a trade-off. So I'm going to be honest about the trade-offs here. It's not perfect, right? This means that if your community goes down uh uh well the user they just they cannot read it anymore. Uh you might you might think it's a huge problem. It's actually not that big if you think about it because you the node requirements are super low. So you just keep a Raspberry Pi uh on and you know the users they will always connect. Uh you can pay for a very cheap VPS uh and so on and so forth. And also there will be public RPC services that will just help you keep it online. Um, and so yeah, so as I said, we're recreating the real world. In the real world, it's like I guess it will be like a town with no landlord. Each house is owner. The streets don't really have an owner.

## With no servers, what stops spam?

[17:18](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1038s) Uh so this is uh what I was talking about earlier. The most innovating thing about the protocol I believe is the uh challenge system, right? It could be anything. Could be a captcha, token or payment, invite code, AI moderation. We actually implemented today AI moderation. I'm going to show you very briefly uh during the demo. So uh with no servers, what stops spam. Well, it's the community itself. It's the profile itself that does solve spam with these challenges. They run automatically as the user is posting.

## What about illegal content?

[17:48](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1068s) What about illegal content? You may ask. Is it going to be full of illegal content? Well, not really. Why? Because communities moderate. So that's already a lot of a lot of moderation as I said. Plus the apps moderate too. the developer can actually hide known dangerous communities you know they can just push updates all the time um especially if it's open source and also it's not a hidden network we are not trying to do like the dark web here this is pure peer-to-peer like torrents I don't know if you guys have have noticed when you download a to like something for free online the ads will pop up like you should use a VPN right because your IP address is in the swarm it's in a pier swarm your your IP address is right there. So, this is definitely not a hidden network. If somebody does something very illegal, such as, I don't know, terrorism talk or something, uh the authorities can very quickly fingerprint the IP address and uh you know, figure out who that was.

## Live demo: Seedit and 5chan

[18:44](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1124s) So, there we go. There's the live demo. If you guys want to try to post, uh we have two clients right now, two apps, uh on Bitsocial. One is called Seedit, which is a Reddit alternative, and the other is called 5chan. It's a image board alternative. So if you post and I'm going to show you very quickly actually on my uh screen as well first. Yeah. First guys you just scan you try to post there and then I'm going to show it on the um on the screen as well. If everybody got it I'm going to change. All right. Almost everybody. Okay. All right. So let me show you I go to seedit.app. This is a Reddit alternative running on Bitsocial, right? So, uh let's say I want to go to um I don't know uh let's go to videos or whatever. And I decide to post something. Actually, let me post a reply. I think it's uh there we go.

[19:47](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1187s) That's cool. Okay. Now I just got a challenge as you can see here from the videos community purely peer-to-peer through my browser. Now this challenge as I say can be anything. In this case the community is asking me to open an iframe. That's how it's called for developers here. Uh it's asking me to to open a domain. It's called spamblocker.bitsocial.net. The user might recognize it. They decide to open it because they don't care that it logs their IP address. It's opening the spam blocker. And there you go. Verification complete. So why? All right. And I just posted. That's it. I just posted. Why did that happen? Because the challenge, the spam blocker is pretty advanced. You just saw that uh I have a clear IP. I'm not on a VPN. And so it just let me post freely after I solve the uh Cloudflare Turnstile. If I were on a VPN, uh it would have showed me, you know, um O like sign in with Google or something that adds more um cost to to the account. Uh that's because of course if there is no cost to creating an account you can just evade bans whereas in this case I'm losing my IP address if they from this community if they decide to ban me. So the challenge can be anything. Now I'm going to show you guys another interesting thing about this.

[21:03](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1263s) Uh what if I want to see so I said that the protocol is one that the social network is one and the app the interface that you use for it it can be anything it's just a front end. in fact Seedit actually it's just a front end so what if I want to see this in a different front end well I just go to 5chan for example uh let's see that will be thread now as you can see I'm I'm I'm looking and that's my comment it's just loaded purely peer-to-peer all right this is a different kind of social app this is called an image board it's a quite old school the reason why we started with this is that there's no profiles Uh so it's much easier to decentralize.

[21:47](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1307s) It's actually the simplest form of social media to decentralize because there are no uh users every no user profiles. Everybody's anonymous and we actually do have a few users right now thanks to this app because there it's so frictionless to post and we are targeting um image board users uh specifically because it's much easier to start a new social network this way because it's a niche as I said before right so u it's the same exact community in different front ends however this community was made for Seedit from 5chan well Let's try with some test posts. 5chan is recognizing that that community does not an anonymize posters. It actually wants to post my uh Bitsocial account. So the identifier will be published with this post and so I decide not to continue. So what this uh is showcase is uh demonstrating is that every app can have different rules. Uh they might choose to allow your post or not. Um you know they have a slightly different UX. However, you only you always have the power to change front end and enjoy a completely different experience. And I believe this is quite revolutionary uh in terms of how much freedom the user has to move between every app. The app itself is not locking you because the pro the the the profile the data everything is on the protocol is not on the app. The app is just a static front end with no owner that never goes down actually. In fact, and this is the last thing I'm going to say about this demo. Um the only thing that can be censored here is the domain seedit.app which is which I own personally.

[23:28](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1408s) So if of course this gets censored at the DNS level uh the app goes down. However you can install it right here. You see on the browsers usually they let you download as web app. Right? If you do this then there's no way to stop it because it cannot go down. The app is serverless. The it doesn't even have a domain in this case. if I install it. Um, and it will just never ever go down. And I think that's quite revolutionary to be honest. All right, get back to the talk now. Um, did I lose? All right.

[24:10](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1450s) No, that's the appendix. Mhm. There it is. All right. So, yeah, questions so far. This is I think a good time for questions.

[24:21](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1461s) – Would that installation work on like Chromebooks inside a university that don't allow any installations?

[24:29](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1469s) – Um, what do you mean they don't allow installations though?

[24:31](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1471s) – Uh, like sometimes if you're in a school, you get a Chromebook and no software installations are allowed because it's managed by

[24:37](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1477s) – Oh, yeah. Yeah. Yeah. Well, so I'm not sure exactly if they also block progressive web apps. I Well, I suppose not because if they let you browse to it, then the browser will probably let you download as a Yeah, because you'd see uh when I when you uh access it in the browser, you actually already downloaded it. So, what the progressive web app installer is doing from the browser, it's just saving it saving what you already downloaded uh as a as app form. So, yes, it works. It probably works. Yeah.

[25:06](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1506s) – Any other questions? And by the way, we will we will have more time for questions at the end. I will just go back to the slides. Not to sound too much like a VC, but how are you making money from this?

[25:15](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1515s) – That's a good question. So, I'm going to say that at the end of the No, it's No, but it's a totally valid question.

[25:21](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1521s) – Um, by the way, what I just said about the the team, we were funded uh for 5 years by the original founder

[25:28](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1528s) – with the it was just donations.

[25:31](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1531s) – Next, yes, I do have a startup plan. I'm going to show it later.

## Questions so far

[25:34](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1534s) – So,

[25:35](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1535s) – can I ask for to go back to the start? Yeah,

[25:46](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1546s) – absolutely. And by the way, you you can check um very detailed comparisons on bitsocial.net and the docs.

[25:53](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1553s) – There's going to be links as well later. So, uh where were we? There we are. So, what okay, why would people switch to Bitsocial? I think that's a very important question right uh well the main reasons are three really nobody can deplatform you which means we will attract you know people who are usually deplatformed which would say probably not great uh but I mean I believe it's a human right so there so there's that uh it never goes down that's very nice to have but it's still not very compelling to the masses I will say however you keep all your earn and I believe that is going to bring us to mass adoption as we go now of course as I said we're we're starting

## Why would people switch?

[26:36](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1596s) small. We started with image boards. We're attracting nerds. We really care about uh you know deplatforming and um the serverless thing. Um but monetization to be honest I believe it's going to be the huge factor that is going to draw people in because it's just the same literally the same app because we as you have seen we are cloning the apps and we are we have this power since there's no owner to actually clone the same app. they can't really do anything to stop us because it's fully open source I know GPLv3 and uh you know people will make the most money on Bitsocial because they choose the monetization they have full sovereignty over it and um um yeah they can just take for example 100% of the tips that they receive and so yeah as I said already I think this is very important to state again is one network with any number of apps right now we

## One network, any number of apps

[27:27](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1647s) have 5chan that I showed you Seedit that I showed you which is a Reddit alternative We're going to have the Bitsocial app later this year. Also a YouTube alternative which I'm working on which is called it's going to be called WeTube and so on and so forth. So it's the same community any interface. If just one app goes viral the whole network goes viral. So in a sense I believe we are building a ticking bomb. Even if my apps suck anybody can create a very cool app on Bitsocial and if it goes viral the entire network will rejoice. the user base will trickle down uh to the other apps as well. So what's the plan? Yeah, as I said, I started with the image boards. Uh we're going to be Twitter and then yeah, for monetization,

## The plan from here

[28:07](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1687s) we're going to have a blockchain for it uh because of course, why would you use uh you know, bank accounts uh and so on. I believe eventually we're going to decentralize all of social media. That's actually the plan. I know it's very ambitious, sounds impossible, but

[28:21](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1701s) – it needs to be done.

[28:22](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1702s) – It needs to be done. Exactly. So uh yeah as I said yeah Seedit is live today um I think we already went over

## Seedit, 5chan and what comes next

[28:31](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1711s) this phase one is live today we have got 5chan Reddit alternative we this is a preview of how WeTube is going to look like um the front end yeah I'm already working on it there's a few problems to solve here I believe it's going to be solved in a few years from now we even technically have a decentralized Wikipedia you can literally build anything uh be because you know in a decentralized Wikipedia actually what all you want is for editors to be communities, unstoppable communities. And then you see like a a um an article, you kind of want to um change uh the editor said like how does he read if you know the editors were of a different ideological perspective. I'm actually working on this too. This is just you know uh things that I think can inspire people to work on Bitsocial. Uh it doesn't have to be me but I really want to inspire people. Another one is called ModelSwarm. This is a decentralized Hugging Face alternative. I don't know if anybody here is um raise your hand if you're familiar with Hugging Face. It's where you Okay, perfect. It's where you download uh AI models. So, this is actually been done right now by many projects including Nostr. There's a project called Nosterface which is very very good. It's actually the same as ModelSwarm which is my project but it uses Nostr obviously as the social layer. I think I'm going to work on this more once we have users in the other apps. This is just concepts. And then we have Bitsocial forum which is actually already done. I'm about to publish it I think in a few days. Um so let's be honest about the trade-offs again. What does this design still lack? I don't think Balaji let's let's just let

## What this design still lacks

[30:03](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1803s) me just say it like uh right in front of your face. I don't think uh Balaji should switch to Bitsocial today, right? Why? Because it doesn't even have a feed algorithm yet. uh you know there's the always on community problem which requires kind of a public RPC thing uh which I'm working on right now. Discovering search is a huge problem because there's no in there's no central database. I actually cannot know how many users there are on Bitsocial because it's pure peer-to-peer like somebody can create like a pure peer-to-peer community and never show it to the world. Nobody was is going to know about it even though they have I don't know 500 users or something. So that's another problem. It actually gets fixed partly with indexers archivers which I am already running but you know it's a trade-off there's polish so we are still very early in the days so with Farcaster you know very different fundamentally different designs because we have one state per community instead of one state so we are not really competing with Farcaster I don't really think that um you know uh Balaji should switch to Bitsocial except maybe I don't know in a few years or whatever that would be cool uh so yeah We are in the closing and the last slides. Who is behind it? How was it funded? Were two

## Who is behind Bitsocial? How was it funded?

[31:14](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1874s) core developers, myself and the other anonymous guy. Um development exploded in 2026. So we're going to see very exciting stuff in 2027. This is thanks to AI of course. You can go on bitsocial.net/about to learn more about our story, all the milestones and stuff. I think it's a wild story honestly. So five years effectively in stealth as I said already. uh you know we've been just building building and building and building uh with no marketing whatsoever. We just rebranded in around I think it was um April of 2026 and now we're visible again from October uh starting January 2027. I'm going to start with marketing for the two apps especially the Reddit alternative. Um yeah so and this is the founder. So very special thanks to this guy. I have no idea who he is. It's fully anonymous. uh

## A special thanks to Esteban

[32:05](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1925s) and uh he is the one behind it all. I guess he started it in 2021. Uh I I uh discovered it on day one. Uh I was very lucky to find it or literally day one. That was crazy. Um and

[32:17](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1937s) – where did you find it on

[32:18](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1938s) – on 4chan actually?

[32:20](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1940s) – Yeah. On on the first of all, good things.

[32:22](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1942s) – Yeah. Yeah. On the business and finance uh board because I was just looking to make a quick buck from a decentralized social media project. I was already like on BitClout and stuff. uh uh literally and so he has been paying us over $650,000 of onchain donations which you you can actually look them up on um bitsocial.net/about. I have put them all um put them all there. Um you know I think he just left the project for health reasons. He has very serious health reasons. This is why I'm here actually. I'm trying to accelerate the project as much as possible. I am the only one I guess showing their face for this. Uh it's fine. I love it. It's my passion.

## Bitsocial Forge

[33:00](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=1980s) So, and here here's to answer your question. How how am I making money with this? So, right now I'm making no money with it. Uh I'm looking for uh you know to fund raise very soon. Uh I have a company which is called Bitsocial Forge. Now, this is separate. It does not own the protocol. It does not know anything. However, what it runs is RPC service because as I said the pro one of the trade-offs is who keeps your community online. You really don't care uh you know to keep it online. It's too much of a hassle. Also, what about the anti-spam system? You know, the AI moderation is just too much to set it up. So, I'm going to sell everything in one very convenient package for users and developers uh you know, as an RPC service. Is anyone is anybody here familiar with uh either Infura or Alchemy on Ethereum?

[33:47](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2027s) – Perfect. So, it's basically designed for Bitsocial. We're going to accelerate Bitsocial um through selling uh infrastructure, RPC infrastructure.

## Yes, there is a token

[33:57](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2037s) Uh, oh, by the way, to address the elephant in the room, yes, we actually do have a token. That's actually how I found the project because I was just looking to make a quick buck and I saw this token. I was like, "Oh, yeah, cool. I'm going to buy." Uh, it's dead, don't worry. Uh, it's really dead. Uh, the reason why it's dead is that it's useless right now. It literally doesn't do anything. However, uh, it's it's a very interesting story because it was fully distributed to the community, 100% of it uh, with a airdrop. So, there's no team allocation. actually had to buy all my tokens myself. Uh there's no inflation whatsoever. And the reason why we have it is that it's a very pure I think representation of our community because as I said there's no VC behind it. There's no uh team allocation. There's no ICO. Um and so it's going to power the Bitsocial chain. You can find more uh all information about this including all information about our um ownings which are public on chain.bitsocial.net.

[34:52](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2092s) Uh I'm going to start a a whole L2 app chain for Bitsocial called Bitsocial Chain. It's going to power monetization on top of Bitsocial, which I think is very important,

## Nobody owns the ground

[35:02](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2102s) – you know. Uh so yeah, we are done here. Uh nobody owns the ground. This is really why am I doing this? I'm doing this because I think it's really bad uh for a few corporations to control how um you know, social our social fabric really works. I don't think a few corporations should have this much influence our uh our social fabric. I think it's really like um it's pretty much a crime against humanity I believe. Uh and so what we we are building a new social network where nobody owns the ground. Nobody can buy Bitsocial. There's no corporation that can just buy Bitsocial. It's like BitTorrent. Nobody can can ever buy BitTorrent as a whole. Nobody can buy bit Bitcoin as a whole because it belongs to their users.

[35:46](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2146s) Same exact thing with Bitsocial. Nobody can buy Bitsocial because nobody owns the ground. It's pure peer-to-peer.

## Q&A

[35:51](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2151s) That's it. Uh if you want to follow along, Bitsocial. Everything is connected to this um site. I spent a lot of time putting literally every information here. Uh yeah, this agreement. Welcome. Now it's time for the questions.

[36:03](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2163s) – Great.

[36:05](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2165s) – Thank you. Thank [applause] you.

[36:07](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2167s) – What was the Bitsocial forums?

[36:10](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2170s) – Yes. So, we're going to have a forum at um I think it's going to be forum.bitsocial.net. Um I'm going to release it I think in a few days. Uh it just lacked the public RPC by Forge RPC my startup actually because every user needs to have their own profile.

[36:27](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2187s) – Yeah.

[36:27](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2187s) – And so then needs to stay online 24/7. I cannot ask anybody who interacts with the forum to you know start spin up a new uh server. So that's why.

[36:36](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2196s) – Okay.

[36:37](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2197s) – And it's ready.

[36:38](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2198s) – How will we get updates?

[36:39](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2199s) – Sorry. Uh come again.

[36:42](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2202s) – Will we get up how can we get updates?

[36:44](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2204s) – So you can follow us on Twitter. Um or Farcaster if you want. You can find me everywhere at Tom Casaburi.

[36:50](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2210s) – I'll follow you on Farcaster.

[36:52](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2212s) – Sure.

[36:54](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2214s) – Yeah.

[36:54](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2214s) – Question.

[36:55](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2215s) – Sure.

[36:56](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2216s) – When you did the Seedit demo.

[36:59](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2219s) – Yeah.

[36:59](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2219s) – And then you posted a reply. Uh can you touch on how identity works?

[37:04](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2224s) – Yes. Very good question.

[37:05](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2225s) – Opens in a tab.

[37:06](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2226s) – Uh yes. So uh let me open it actually. All right. We have it here. So uh right now as I said your profile is a key pair. There's actually this is very long uh alpha numeric string. This is an an IPNS public key. So we are switching. This is very early. It's still experimental. It is experimental but um what I am doing is actually you can uh you will be able to create your own profile node with your own um readable key which is actually going to be you can already uh buy actually domains if you go to chain.bitsocial.net and you go to names

[37:45](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2265s) – you can actually get a BSO name. So you do like uh even for a profile you know Tom.bso So well this is mine [laughter] but but yeah you can buy a BSO domain and that will resolve uh but you can do everything here and it will become the new address of your profile. So that's already identity um also however your profile needs to be a node. So uh right now it's not uh out yet I'm going to release in a few days but Seedit on Seedit there's going to be a sign in process. So you just enter with the email and password which is going to forge RPC and it's going to run a node for you. But at any time and this is the cool thing about forge RPC you can exit at any time. So it's not it's not custodial and you run the same thing on your own node uh if you have a you know a spare VPS a spare machine that can stay online and the node requirements um uh are extremely low. It runs on a Raspberry Pi

[38:41](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2321s) – and so for um identity management is pretty standard uh key like you have to custody your own keys.

[38:48](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2328s) – Well, it's yeah there is a private key of course because uh because it's a key pair. So all you do is you basically download uh the account file from the settings. Now the app should make this easier uh in in the in well in the new version of Seedit that I just said when there's going to be the sign in process you all you need is to save the key. So it gives you the key you have to save it in a password manager or something. Uh you know the browser would it would just tell you save password and that's it. But yes of course you have to save the password because otherwise you lose everything. So but again the apps they can make it very very easy. Uh especially via public RPC you just create a backup in the RPC that you can download at any time. So via email as well. So yeah any other questions? I can go uh back to the slides.

[39:36](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2376s) – I really hope you succeed. Thank you. Thank you. Uh

[39:39](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2379s) – if I had VC money, I would uh try to even if I didn't think it was a good investment, I would try to make it work.

[39:45](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2385s) – Thank you very much.

[39:46](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2386s) – I love that. Yeah, you should definitely follow us.

[39:49](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2389s) – I like that you think well, you know, something is going to succeed when it's just so open and so big that nothing can be bigger than

[39:57](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2397s) – Yeah. What's going to happen when when you get up your first million users and Mark Zuckerberg is like,

[40:02](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2402s) – "Here's $100 million to quit."

[40:04](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2404s) – Oh, yeah. Yeah. Well, the cool thing about it, yeah, you know, you make a very interesting point. Um, so it's very important that none of us centralizes power in any in any way. Uh, we are very ideologically motivated about this. Um this is why like for example me and my co-founder we split like domain names like I have some he has other ones but realistically I don't think it there's any risk whatsoever on this front because even if something happens to me and the other guy the network is already alive right now uh the users they're running it so there's really no risk I think uh except for the startup I think the startup is going to become powerful if you know it manages to raise a lot of money um again it does not control anything on the protocol really except for convenient services. Uh but even I mean this is why it's very important I think that we started a startup already and it was one co-founder that they that did it. This is why I'm doing it. This is why by the way I wanted to stay anonymous [laughter] like I didn't want to do this. I just d I was just in this project um to make money to make like a quick buck with a token and that was it right and then I will just uh you know leave. But no, I mean I became so motivated um because I realized that yeah the ideological core as you said it's very important. Um so this is why we really needed a co-founder to you know show their face dox themsel do this do the hard part uh make a startup because if a startup were started by somebody else somebody outside of our uh core team that would have been dangerous I think

[41:40](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2500s) – because it would have become too powerful etc. Whereas now the first mover advantage uh is on my hands I guess which I think is fine. [laughter] So yeah. So yeah guys if you if you have questions I am all ears. I'm an open book really about literally everything everything we can see. By the way as I said like even our payments like the private payments of my founder to myself they're all onchain. So we're literally like as transparent as you can be about this.

[42:08](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2528s) – Uh you know

[42:11](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2531s) – maybe a few words about the protocol itself like consensus working.

[42:18](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2538s) – Sure. So um so first of all um as I said we are two co-founders right? So if you go to bitsocial.net about sorry if it's in Italian right now. Okay. So, um this is us, right? This is the protocol developer. So, the we are two co-founders. Uh he's working day and night on the protocol technicalities, um nodes and anti-spam. I worked on everything else. So, the apps also services, website docs, and the startup, you can actually see exactly what we're working on. So, if you go to the protocol, uh Rinse, which is my co-founder, is working on all these uh libraries. And the protocol that you're asking for is pkc-js. Yes. So if you click here, this is cool. So what is cool about it? That it's not called Bitsocial, it's called PKC. Why? Why did we why do we call it PKC? Uh which by the way stands for public key communities.

[43:14](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2594s) The reason for this is that we actually want to fulfill the mission even if we fail like even if Bitsocial fails as a brand, the token maybe becomes like a I don't know a disaster or something, my startup fails. We still want people to um push forward with this project which is why the underlying protocol the core library is separated. It's fully neutral. It's called pkc-js. You can go look into it. Um so if I go back there hold on there it is. So yeah know it's a network. I'm running a few things here. Just a few. Rinse is running most. I actually started as a front- end developer and but and I learned how to code literally like four years ago this project uh actually right before ChatGPT. I'm very proud of this.

[43:58](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2638s) – Yeah.

[43:58](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2638s) – So, I'm very proud. I actually learned like with the courses and stuff uh coding manually. Um yeah, this is our work. So, I'll be social guru already showed special thanks to the anonymous guide. Here's the transactions and stuff. Yeah. So, your question specifically was about consensus you said right now. Um with consensus, you're that's a a blockchain term really. So, we're referring to it's the pubsub network. You're saying how do the um the nodes decide like if a post has to go through or not? That's pubsub. Are you familiar with pubsub? It's like okay perfect. So, we we use um um uh we use pubsub over IPFS. That's what we did which is very unstable uh up until recently. Uh it become uh it became a lot more stable thanks to work by Rinse.

[44:49](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2689s) By the way, about this uh I think you should go to uh to bitsocial.net is a very interesting there it is. So we use Helia for the pure peer-to-peer connections and by the way let me show them to you guys on Seedit. Um if you go on Seedit or or on 5chan you go to settings there's a peer-to-peer stats section. Now this is running purely peer-to-peer on the browser. It's what I was talking about earlier. So we are there like in Kazakhstan, right? Uh these are the peers that are um helping see the content. And so this is working with Helia. It's now finally stable. And this has been new.

[45:33](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2733s) Let me see since 2027. If you click here, it goes to the uh GitHub issue uh resolved by Rinse, who you should definitely contact if you want to learn more about this stuff, this very technical stuff. uh 80% of messages were being dropped by pubsub because it was super unstable. Uh and then he you know proposed this fix very many thanks to Lidel uh from IPFS team who is helped us um you know work on this issue. Unfortunately he's not working in IPFS anymore because of a Shipyard you know they they lost um funding from IPFS. So we actually now have to fork everything but it's okay. Uh and the the the thing was this issue was resolved on May 2026. That's how cutting edge this project is. Okay. So, it was really not even possible for all this time. Um, so you can you should also like if you want to learn exactly how PubSub works, uh, you know, all the technical and nitty-gritty, you just go to bsip.bitsocial.net.

[46:34](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2794s) Uh, this is Bitsocial improvement proposals. He has literally everything you can ask for technical uh, uh, you know, technical wise. And, uh, what you asked? Yeah, it's a BSIP20. It's the protocol overview. This explains u uh you know with technical terms exactly how it works, right? The pubsub and everything. I don't want to bore all the other guys here. U but yeah, this is pretty much how it works. There's the challenge verification request that I described earlier with the pubsub topic. You know, we actually use IPNS for most records because they have to be mutable. So you know, so like a community is actually an IPNS record.

[47:14](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2834s) So uh and by the way, it's all text. I don't know if you like if if I've been clear about this. There's no media. Like all of Bitsocial is text only. U this is why it's so it's so much scalable. Like the node requirements are so low because it's just text. Um and every node of course has their own things like a community node has its own uh posts and stuff. And how about media? How do we uh display media? Well, it's links, right? It's a link uh from which media is embedded in the client. And uh this is actually running Forge images. It's a service that I'm already running with social

[47:52](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2872s) – this image for example. I guess it's uploaded to IPFS. And who is pinning the image itself?

[47:58](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2878s) – Uh the well the image is not pinned on IPFS because the image comes from a link from Forge images.net which is a image hosting service. It's a centralized image hosting service.

[48:07](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2887s) – Yeah. Yeah. The post is signed by the community. Um, yeah, signed by the well, but the user then the community will exchange the uh the peer-to-peer uh handshake and so it's all end to end end to end encrypted. So, yeah, that's how it works and it it works. So, yeah. So, yeah, guys, I think uh that was it. Thank you for joining. Thank you.

[48:32](https://www.youtube.com/watch?v=qD4Ja5r7OTg&t=2912s) – Thank [applause] you. Thank you. All right.
