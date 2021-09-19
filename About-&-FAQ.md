## What is lazybuilder?

lazybuilder is a set of ansible playbooks and pre-built roles that aid in the building, signing, and basic repo creation of RPMs. It can be used in multiple ways:

* Local building system for a user that wishes to build against an EL (or potentially other rpm based systems)
* Local building system for a user that wishes to build local modules (modularity/appstream) and don't want to use copr or setup MBS/Koji/pungi themselves
* Bootstrapping system for a user or group of users that wish to learn how or to potentially build their own EL clone
* A full fledged build system using Ansible Tower/AWX, jenkins, another CI/CD pipeline system (eg, zuul), or a combination of tools

"Just because you can, doesn't mean you should" - Well, I did it anyway.

## Why lazybuilder? Why is it named lazybuilder?

One of the question questions I've received in the Rocky Linux mattermost - Why lazybuilder? Why would you name it that? Why would you make this? What's the point, exactly?

Those are all very good questions. Let's start with the name, though. Lazybuilder, while being a silly name, was originally just a codename. I typically give stuff codenames at the beginning with the idea that I'll eventually name it something better. But like a lot of things, the temporary names end up being permanent because it just "sticks" and it feels right. As for the reason why I'd make this, originally it was meant to help bootstrap another architecture, but eventually it turned out to be something bigger over time, so I decided it'd be neat to see if I could build something close to a build system this way. Not a great one mind you, but at least it would be a fun exercise.

<details><summary>The longer explanation...</summary>
<p>

So *why* would I make this? Can't we just make another build system with a bunch of python or maybe go? And are you crazy?? *In ansible??* Yes, in ansible! I agree that I'm a bit crazy for doing this.

Also, sure! It's definitely possible to do a new build system in any other language and in fact, there are many examples of this (check out CentOS' reimzul for example for EL7) and a goal within Rocky is to make a brand new build system anyway to get away from Koji, et al. And really, there are many ways to do the job and there are definitely many working examples out there. The thing is, my python isn't all too great, I'm not great at programming (considering I dropped off from that when I was a teenager learning C++ on ubuntu 6.04 and 8.04). And I wanted to see if I could do something like this to help bootstrap the ppc64le architecture for Rocky Linux. In the middle of preparing for that, I realized pretty quickly that this can be something bigger and even more interesting. Which got me thinking further and also into the brief past.

During the development of Rocky as well as when we went RC1 and then eventually GA, myself and my team (Release Engineering) were being requested for a help a lot on the tooling that Fedora uses for their infra, which CentOS (and presumably Red Hat under a different name) use to build their distributions. We were under the assumption these users were trying to go off what we were doing so they could build their own EL, which is totally fair, and we are open to helping others or giving some insight. After all, the goal of Rocky and the tooling we make is to ensure that it can be used to start off the next clone in the event one falls off.

The thing is, we couldn't help with their development while simultaneously working on Rocky and leading our own personal lives outside of the project. So I figured having a tool like this could help those folks who are looking to develop their own EL equivalent or even build stuff against Rocky or EL in general. It would greatly simplify the headaches that my team endured and they were enduring as well. Granted, there are *better* ways of doing this. We (RelEng) also agreed that this tool will be the tool used for local builds instead of having a local instance of the new build system that is currently in planning phases.

I never meant for this to be a stop-gap solution to building a distro or the like, but I feel it can get someone somewhere down that path. There are so many ways to interface with ansible, that it can be a benefit. And I think that's important for the community as a whole.
</p>
</details>

## What are the goals of lazybuilder?

There are multiple goals for lazybuilder. Note that there are primary and secondary goals. The primary goals are the most important pieces where the secondary goals are either of my own or of the users/community who use this repo for their own goals outside of my own. 

Let's start with the primary goals:

* Provide the ability to build local RPMs from git repo and a lookaside cache using metadata files (`.name.metadata` or `sources`)
* Provide the ability to build local RPMs from a direct source RPM available from a web URL
* Provide EL distro bootstrapping capabilities
* Support multiple architectures where possible/available
* Support multi-arch builds (eg, building on both x86_64 and ppc64le at the same time - note this is just an example)
* Build local modules
* Build local modules with default module information
* Provide the ability to have isolated/segmented builds (eg for sig content) that may or may not clash with another version - think multiple versions of samba that would be better if they were in isolated repositories

Most of the above is already available and is working (with examples in the repository themselves under `examples`. So what are our secondary goals?

* Provide the ability to use in AWX/Ansible Tower/other tools for the purpose of having a build system
* Provide the ability to track RPM's builds already completed and done and cancel such builds instead of overwriting
* Provide the ability to build RPM content into pulp management system (see issue [#2](../issues/2))
* Provide the ability to add additional repos for mock builds
* Provide the ability to combine all built modules into a single repository (similar to how they appear in koji, but isolated from the bootstrap)
* Provide an optional utility to help the builders work together on mass builds, module builds, or builds in general to prevent duplication or overwriting builds that were already done
* Provide an optional database system for tracking if a user wishes (requires custom schema)

Some of the above is also there (albeit partly). For the things that aren't there, PR's are welcome!

## What's difference between building modules with this and MBS ([module build service](https://pagure.io/fm-orchestrator))?

The difference between this and MBS is that MBS requires a bunch of other magic to work and run. MBS is typically coupled with Koji and a message bus system to make things just sort of work. Don't get me wrong, it works when you got it all setup right. But at the end of the day, it's a complicated mess that didn't need to be one. So to summarize, I wanted this to be *simple*.

When I built this, the aim was to make things as relatively simple as possible. I wanted a user to be able to build local modules and have them come out in a similar manner to how MBS and Koji would build them. I wanted the hashes and dist tags to be produced in a similar way that when the repo was created, it would just work and appear as if it was built with an MBS-like system. The amazing thing is that it works. It's far from perfect and is missing some things, but it gets the job done.

## You have/had koji listed in your README before, what happened?

Early on in the development, I wanted to be able to interface with a bunch of stuff to give the user the option. But half way in, I realized, what's the point, really? If builds go through this just fine, this is bypassing koji to begin with. No reason to interface with it. There are also other ansible related things out there that do this already, so it's no longer an ideal thing to include. If someone has koji and wants to interface with it, there are some decent options out there.

## How does this compare with other build systems?

Other build systems are likely to be better than this overall, most of the time.

This is more of a personal project but also a way to allow our supporters an easy way to get in and understand how things should work when it comes to building an EL distribution.