USEC Website consists of 2 parts, a live website and a devbuild in the backend used for development.This is particularly in order because it is hard to get the website running locally on your machine due to very specific (and old) systems and configuration it's using.

Website is connected to GitHub Webhook via a PHP script which runs every time something is commited on any branch on this repository, it will pull the changes and show them live on the devbuild website.

Due to oldness of the website and it's inability to properly run on local development environments, a Devbuild Branch Selector accessible through administrator pages was written, which allows you to input a branch name and the devbuild website will switch to it and you may test your features/fixes.

**Relase (Primary) Branch**  
`release` branch = released features -> main website  
This branch is the main you see on the website, you should NEVER commit directly to it on GitHub, it gets handled by merging master on release dates.

**Master (Primary) Branch**  
`master` branch = development -> test directory  
This branch is the one you should pull requesting feature branches into. You should NOT commit directly to it unless very tiny changes or 100% fixes.

**Feature/Fix Branches**  
Every feature or (hot)fix goes into a separate branch. This ties into the Website's Devbuild Branch Selector described above. Once a feature/fix is confirmed working and stable, it is to be pull requested into master on GitHub (NOT simply merged and pushed!).

**Pull Requests**  
Once a pull request (PR) is made, other developers can inspect and test it themselves for some time before it can get merged into master (time below). Merging is also done via GitHub and feature/fix branch deleted afterwards.

Minimum time before merging PRs:
- *!NOT IN EFFECT!*  
- Trivial: 0 hours
- (Hot)fix: 48 hours
- Feature: 72 hours
- *!NOT IN EFFECT!*  