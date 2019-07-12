# Introduction
Welcome to the Skärmkrock wiki!

This is a project by the nördförening Kulturkrock which aims to create the software suite Skärmkrock (eng. Screencrash) where users can pre-program shows (e.g. theater shows) and present these during live circumstances. The project started in July 2019 and will hopefully have their first Beta release during the spring 2020. However, this first release is expected to lack a lot of the potential features.

# Basic information
## Project repositories
The project is split into four different repositories:
* [screencrash](https://github.com/kulturkrock/screencrash): Main repo with links to all subrepos. If you wanna check out the release, here is where you get it.
* [screencrash-ui](https://github.com/kulturkrock/screencrash-ui): The web frontend for programming shows and presenting them.
* [screencrash-core](https://github.com/kulturkrock/screencrash-core): The core machinery - the brains of the application bundled with smart messaging features.
* [screencrash-components](https://github.com/kulturkrock/screencrash-components): The components which actually does something (e.g. display video, play sound, make the robot go _beep boop_).

## Building and running
All projects will be built with make. To just get a snapshot of the entire software, run the make script in the [screencrash](https://github.com/kulturkrock/screencrash) repository. This will output all the needed files. To build the separate projects, the same theory applies. Running the make file in the root directory of the repository should be everything you have to do.

For more information on how to run the software, read subpages in this wiki or checkout the README file in each repository.

## Getting involved

### Members of Kulturkrock
Join the _#skärmkrock_ channel on Slack. Talk to Henrik or Nano. Be awesome!

### Non-members of Kulturkrock
This project is mainly a thing we do within Kulturkrock. If you are a random dude/dudette/other outside Kulturkrock who wants to contribute, please let us know first. We might have some things in plan that doesn't show up in the repo which are important to consider. Also, we see this as an in-house project and would (probably) rather just develop everything ourselves. At least for now. Sorry <3