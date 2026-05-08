# live_disk_cloner
Live Disk Cloner for Windows 11 for upgrading, replacing, or backing up your primary storage without requiring external boot.

# Motivation?

When I started this project, I was baffled in 2025 at how difficult it was to simply clone a disk without over-priced, predatory SaaS services I didn't even need.
Every disk cloner I could find with a free trial specifically blocked disk cloning from being done during the trial in any useful manner.
There was one open-source one I found, it was older, and required creating a USB and cloning from a USB boot.
All of my drives came with free cloning software, but in my last upgrade, none of them would work.
My new drive, the cloning software wouldn't detect it if it's in a USB, and the software for my current drive only worked if that drive was the destination.
I was shocked and thought, it's 2025, why is this still so difficult?
The idea of paying $50-$80/year just to be able to clone my drives was ridiculous, and that would severely increase my cost every time I upgrade.
So my goal became simple; I wanted to write software to clone the SSD in my laptop(s), then share it for free with others who experience similar issues.

# History

When I first started trying to build this app, I was doing it in Python, but I kept running into permission elevation problems.
Even running as an admin, I could not get the VSS to actually work.
Eventually, I gave up on Python and decided to give C# a go figuring it had better API support and lower-level access.

The C# implementation was a bit messy, I had to learn it while I went, and it took a lot of attempts.
Eventually, I got it to work and had a successful live clone.
I was so focused on getting it to actually work that I was really working more on an MVP at that point than an actually deployable app.

The framework is sloppy, it's not well modularized, and frankly, it has a bad structure all around.
What I decided was that ultimately, it needs to be rebuilt from the ground up with a proper modular framework, a consistent naming convention, 
and basically built to scale using what I learned along the way as the basis for that build.

I haven't gotten to that last part yet...

Currently, just for the sake of keeping everything together, I made this repo so I can store all versions of the app that I have.
There will be some duplicates, some backups, some history, it's sort of a mess.
The goal is that I will sort it in the repo and go from here, eventually ending at 1-2 deployable versions.

The reason I say 1-2 is the reason I wanted to do Python originally was so that I could eventually make it work with Linux as well.
I'm not sure how feasible that is.
If I remember correctly, the problem with Python was some silent updates to Windows 11 made the libraries I was using outdated, at least that seemed to be the idea.
It's been so long that for all I know, that stuff could be updated and running now, I'll really need to look into it.

However, I don't want to build an app that solely depends on libraries I have no control over, and the C# implementation seemed to be the easiest to just get to work with Windows.
So I don't know where I'm going to end up with this, but I do plan to rebuild and get at least the C# version built properly and I'd like to add it as a free app on the Windows app store.
