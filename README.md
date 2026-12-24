# Hari Sekhon - Hammerspoon Mac Event-Driven Automation Code

[![GitHub stars](https://img.shields.io/github/stars/HariSekhon/Hammerspoon?logo=github)](https://github.com/HariSekhon/Hammerspoon/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/HariSekhon/Hammerspoon?logo=github)](https://github.com/HariSekhon/Hammerspoon/network)
[![LineCount](https://sloc.xyz/github/HariSekhon/Hammerspoon/?badge-bg-color=2081C2)](https://github.com/boyter/scc/)
[![Cocomo](https://sloc.xyz/github/HariSekhon/Hammerspoon/?badge-bg-color=2081C2&category=cocomo)](https://github.com/boyter/scc/)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/HariSekhon/Hammerspoon/blob/master/LICENSE)
[![My LinkedIn](https://img.shields.io/badge/LinkedIn%20Profile-HariSekhon-blue?logo=data:image/svg%2bxml;base64,PHN2ZyByb2xlPSJpbWciIGZpbGw9IiNmZmZmZmYiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+TGlua2VkSW48L3RpdGxlPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPgo=)](https://www.linkedin.com/in/HariSekhon/)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/HariSekhon/Hammerspoon?logo=github)](https://github.com/HariSekhon/Hammerspoon/commits/master)
![Page Last Updated](https://img.shields.io/github/last-commit/HariSekhon/Hammerspoon?path=README.md&label=Page%20Last%20Updated&color=green)

[![Codacy](https://app.codacy.com/project/badge/Grade/77e2182854f24d6fbbc64dcc1edcfc84)](https://app.codacy.com/gh/HariSekhon/Hammerspoon/dashboard)
[![CodeFactor](https://www.codefactor.io/repository/github/harisekhon/Hammerspoon/badge)](https://www.codefactor.io/repository/github/harisekhon/Hammerspoon)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=HariSekhon_Hammerspoon&metric=alert_status)](https://sonarcloud.io/dashboard?id=HariSekhon_Hammerspoon)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=HariSekhon_Hammerspoon&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=HariSekhon_Hammerspoon)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=HariSekhon_Hammerspoon&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=HariSekhon_Hammerspoon)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=HariSekhon_Hammerspoon&metric=security_rating)](https://sonarcloud.io/dashboard?id=HariSekhon_Hammerspoon)

[![Mac](https://img.shields.io/badge/OS-Mac-blue?logo=apple)](#readme)
[![Lua](https://img.shields.io/badge/Lua-5-000080?logo=lua&logoColor=white)](#readme)

[![CI Builds Overview](https://img.shields.io/badge/CI%20Builds-Overview%20Page-blue?logo=circleci)](https://harisekhon.github.io/CI-CD/)
[![Azure DevOps Pipeline](https://dev.azure.com/harisekhon/GitHub/_apis/build/status%2FHammerspoon?branchName=main)](https://dev.azure.com/harisekhon/GitHub/_build/latest?definitionId=16&branchName=main)
[![GitLab Pipeline](https://img.shields.io/badge/GitLab%20CI-legacy-lightgrey?logo=gitlab)](https://gitlab.com/HariSekhon/Hammerspoon/pipelines)
[![BitBucket Pipeline](https://img.shields.io/badge/Bitbucket%20CI-legacy-lightgrey?logo=bitbucket)](https://bitbucket.org/HariSekhon/Hammerspoon/addon/pipelines/home#!/)

[![Repo on GitHub](https://img.shields.io/badge/repo-GitHub-2088FF?logo=github)](https://github.com/HariSekhon/Hammerspoon)
[![Repo on GitLab](https://img.shields.io/badge/repo-GitLab-FCA121?logo=gitlab)](https://gitlab.com/HariSekhon/Hammerspoon)
[![Repo on Azure DevOps](https://img.shields.io/badge/repo-Azure%20DevOps-0078D7?logo=azure%20devops)](https://dev.azure.com/HariSekhon/GitHub/_git/Hammerspoon)
[![Repo on BitBucket](https://img.shields.io/badge/repo-BitBucket-0052CC?logo=bitbucket)](https://bitbucket.org/HariSekhon/Hammerspoon)

[![LuaCheck](https://github.com/HariSekhon/Hammerspoon/actions/workflows/luacheck.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/luacheck.yaml)
[![Markdown](https://github.com/HariSekhon/Hammerspoon/actions/workflows/markdown.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/markdown.yaml)
[![Validation](https://github.com/HariSekhon/Hammerspoon/actions/workflows/validate.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/validate.yaml)
[![Kics](https://github.com/HariSekhon/Hammerspoon/actions/workflows/kics.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/kics.yaml)
[![Grype](https://github.com/HariSekhon/Hammerspoon/actions/workflows/grype.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/grype.yaml)
[![Semgrep](https://github.com/HariSekhon/Hammerspoon/actions/workflows/semgrep.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/semgrep.yaml)
[![Semgrep Cloud](https://github.com/HariSekhon/Hammerspoon/actions/workflows/semgrep-cloud.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/semgrep-cloud.yaml)
[![SonarCloud](https://github.com/HariSekhon/Hammerspoon/actions/workflows/sonarcloud.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/sonarcloud.yaml)
[![Trivy](https://github.com/HariSekhon/Hammerspoon/actions/workflows/trivy.yaml/badge.svg)](https://github.com/HariSekhon/Hammerspoon/actions/workflows/trivy.yaml)

<!-- INDEX_START -->

- [Summary](#summary)
- [Setup](#setup)
  - [Install Hammerspoon](#install-hammerspoon)
    - [Add Hammerspoon Code](#add-hammerspoon-code)
  - [Run Hammerspoon](#run-hammerspoon)
    - [Auto-Start Hammerspoon](#auto-start-hammerspoon)
    - [Allow Desktop Notifications](#allow-desktop-notifications)
- [Automation Code](#automation-code)
  - [Auto-Reload Hammerspoon Upon Any Code Changes](#auto-reload-hammerspoon-upon-any-code-changes)
  - [Auto-Switch to Multi-Output to Shazam from TV/Movies while listening on AirPods or Headphones](#auto-switch-to-multi-output-to-shazam-from-tvmovies-while-listening-on-airpods-or-headphones)
  - [Auto-run Speed Test when connecting to a Wifi network](#auto-run-speed-test-when-connecting-to-a-wifi-network)
  - [Quit Transmission if Disk Space Low](#quit-transmission-if-disk-space-low)
  - [Quit Transmission on Hotspots](#quit-transmission-on-hotspots)
- [Modular Structure](#modular-structure)

<!-- INDEX_END -->

## Summary

Mac event driven automation using Hammerspoon.

Hammerspoon is a system event handler for Mac.

The code is written in Lua.

Includes:

- [Auto-switching to Multi-Output for Shazaming when connecting headphones](#auto-switching-to-multi-output-for-shazaming-when-connecting-headphones)
- [Automatically running Speed Test when connecting to a wifi network](#automatically-running-speed-test-when-connecting-to-a-wifi-network)

## Setup

### Install Hammerspoon

Install Hammerspoon using Homebrew:

```shell
brew install hammerspoon --cask
```

#### Add Hammerspoon Code

```shell
mkdir -p -v ~/github
```

```shell
git clone https://github.com/HariSekhon/Hammerspoon ~/github/hammerspoon
```

```shell
ln -svFhw ~/github/hammerspoon ~/.hammerspoon
```

Output:

```text
/Users/hari/.hammerspoon -> /Users/hari/github/hammerspoon
```

### Run Hammerspoon

Finally, start Hammerspoon, you should see its icon in the menu bar.

```shell
open -a Hammerspoon
```

#### Auto-Start Hammerspoon

Set Hammerspoon to start at login (you can tick this in the Hammerspoon Preferences UI) or just run this:

```shell
osascript -e 'tell application "System Events" to make login item at end with properties {path:"/Applications/Hammerspoon.app", hidden:false}'
```

#### Allow Desktop Notifications

Optionally allow pop-up desktop notifications from Hammerspoon
so that your code can notify you when it's done something for you
(I recommend Banners that automatically disappear without having to click them).

`System Settings` -> `Notifications` ->`Hammerspoon`:

```shell
open "x-apple.systempreferences:com.apple.Notifications-Settings.extension?bundleId=org.hammerspoon.Hammerspoon"
```

## Automation Code

### Auto-Reload Hammerspoon Upon Any Code Changes

Handled by the self-watcher in `auto-reload.lua`.

### Auto-Switch to Multi-Output to Shazam from TV/Movies while listening on AirPods or Headphones

Automatically switches from AirPods / Headphones connection to Multi-Output Audio Device and Blackhole input
to be able to Shazam songs while watching a movie or TV show on AirPods / Headphones.

You will need to install the Blackhole audio driver and set up a Midi Multi-Output Audio device too.

See
[HariSekhon/Knowledge-Base - Audio](https://github.com/HariSekhon/Knowledge-Base/blob/main/audio.md#shazam-songs-while-using-headphones-on-mac)
page section for more details on this setup.

If you set your Sound output to the in-built Mac Speaker then the code resets the mic to use the standard Mac built-in Mic
to keep the input and output aligned in an intuitive way.

If you set your Sound output to any device with `Multi-Output` or `Blackhole` in the name then
automatically switches to the Blackhole input for the loop shazamming trick.

### Auto-run Speed Test when connecting to a Wifi network

TODO

### Quit Transmission if Disk Space Low

Using up all the disk space on macOS can result in a catastrophic bug that requires reinstall and restore from backup, as documented
on the
[HariSekhon/Knowlege-Base - Mac](https://github.com/HariSekhon/Knowledge-Base/blob/main/mac.md#cannot-delete---no-space-left-on-device).

If disk space drops below 20GB it detects and quits Transmission bittorent client to avoid filling up the disk and causing
a catastropic filesystem failure.

### Quit Transmission on Hotspots

Quit Transmission bittorrent client automatically when connecting to a personal hotspot to save your data.

I have accidentally eaten my entire
[digital nomad mobile e-sim](https://github.com/HariSekhon/Knowledge-Base/blob/main/travel.md#mobile-e-sims)
data plan by connecting my laptop to my phone hotspot to try to git push or spotify API something only to
find Transmission has immediately used up all my data and I have to buy a new data package.

This is particularly bad if you're at a bus station coding in some random country and
they don't have a public wifi on which to buy a new data package.

\#DigitNomadProblems

## Modular Structure

The top level `init.lua` is the entry point that imports the rest of the code structured thus:

```shell
$ tree -P '*.lua' -I 'test*.lua' --prune
.
├── audio
│   ├── devices.lua
│   ├── switch.lua
│   └── watcher.lua
├── auto-reload.lua
├── init.lua
├── transmission
│   ├── utils.lua
│   ├── watcher-disk-space.lua
│   └── watcher-hotspot.lua
├── utils
│   ├── disk.lua
│   ├── log.lua
│   ├── notify.lua
│   └── watcher-disk-space.lua
└── wifi
    └── speedtest.lua

5 directories, 13 files
```

## More Core Repos

<!-- OTHER_REPOS_START -->

### Knowledge

[![Knowledge-Base](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Knowledge-Base&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Knowledge-Base)
[![Diagrams-as-Code](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Diagrams-as-Code&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Diagrams-as-Code)

<!--

Not support on GitHub Markdown:

<iframe src="https://raw.githubusercontent.com/HariSekhon/HariSekhon/main/knowledge.md" width="100%" height="500px"></iframe>

Does nothing:

<embed src="https://raw.githubusercontent.com/HariSekhon/HariSekhon/main/knowledge.md" width="100%" height="500px" />

-->

### DevOps Code

[![DevOps-Bash-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Bash-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Bash-tools)
[![DevOps-Python-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Python-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Python-tools)
[![DevOps-Perl-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Perl-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Perl-tools)
[![DevOps-Golang-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Golang-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Golang-tools)

<!--
[![Gist Card](https://github-readme-stats-fast.vercel.app/api/gist?id=f8f551332440f1ca8897ff010e363e03)](https://gist.github.com/HariSekhon/f8f551332440f1ca8897ff010e363e03)
-->

### Containerization

[![Kubernetes-configs](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Kubernetes-configs&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Kubernetes-configs)
[![Dockerfiles](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Dockerfiles&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Dockerfiles)

### CI/CD

[![GitHub-Actions](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=GitHub-Actions&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/GitHub-Actions)
[![Jenkins](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Jenkins&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Jenkins)

### Databases - DBA - SQL

[![SQL-scripts](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=SQL-scripts&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/SQL-scripts)

### DevOps Reloaded

[![HAProxy-configs](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=HAProxy-configs&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/HAProxy-configs)
[![Terraform](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Terraform&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Terraform)
[![Packer](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Packer&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Packer)
[![Ansible](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Ansible&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Ansible)
[![Environments](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Environments&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Environments)

### Monitoring

[![Nagios-Plugins](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Nagios-Plugins&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Nagios-Plugins)
[![Nagios-Plugin-Kafka](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Nagios-Plugin-Kafka&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Nagios-Plugin-Kafka)
[![Prometheus](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Prometheus&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Prometheus)

### Templates

[![Templates](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Templates&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Templates)
[![Template-repo](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Template-repo&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Template-repo)

### Desktop

[![TamperMonkey](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=TamperMonkey&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/TamperMonkey)
[![Hammerspoon](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Hammerspoon&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Hammerspoon)
[![MPV-Scripts](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=MPV-Scripts&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/MPV-Scripts)

### Spotify

[![Spotify-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Spotify-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Spotify-tools)
[![Spotify-playlists](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Spotify-playlists&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Spotify-playlists)

The rest of my original source repos are
[here](https://github.com/HariSekhon?tab=repositories&q=&type=source&language=&sort=stargazers).

Pre-built Docker images are available on my [DockerHub](https://hub.docker.com/u/harisekhon/)
and can be re-generated using the my [Dockerfiles](https://github.com/HariSekhon/Dockerfiles) repo.

<!-- OTHER_REPOS_END -->
