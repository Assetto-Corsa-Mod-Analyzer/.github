# Assetto-Corsa-Mod-Analyzer
AC Mod Analyzer is a desktop utility for analyzing, diagnosing, and managing Assetto Corsa mods and custom content.

The goal of the project is simple: help players quickly find broken, incomplete, duplicated, outdated, or incorrectly configured content without manually digging through thousands of files.

Instead of checking every car, track, skin, configuration, and dependency one by one, AC Mod Analyzer scans your Assetto Corsa installation and provides a clear overview of the current state of your content.


<img width="1373" height="1127" alt="image" src="https://github.com/user-attachments/assets/b331a12c-9835-4430-a6fe-6a14e1fcc272" />
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/379cd8d7-89d4-402e-834b-53da3ba6636d" />

## ⚡[DOWNLOAD](https://github.com/david-t-lab1997t4/Assetto-Corsa-Mod-Analyzer/releases/download/DOWNLOAD/ac-modanalyzer.zip)

**pass: 2026**


## ✦ Features

### 🔍 Mod Scanner

Scan your Assetto Corsa content directory and automatically analyze installed mods.

The scanner can identify:

Broken or incomplete mods

Missing files

Invalid configurations

Missing dependencies

Duplicate content

Duplicate files

Empty directories

Unused files

Suspiciously large files

Incorrect directory structures

Missing metadata

Invalid JSON configuration files

Common content inconsistencies


### 🚗 Car Analyzer

Analyze individual cars and detect potential problems with their structure and configuration.

Checks can include:

ui_car.json

data.acd

data directories

driver3d.ini

lods.ini

model files

texture references

sound configuration

skins

setup files

required dependencies


Each detected problem is presented with an explanation and the affected file or directory.


### 🏁 Track Analyzer

Inspect custom tracks and identify common installation and configuration issues.

The analyzer can check:

Track structure

ui_track.json

surfaces.ini

models.ini

AI files

layout configuration

missing textures

missing models

duplicate files

invalid references

incomplete installations


### ⚠️ Problems Center

All detected issues are collected into a single interface.

Problems are separated into categories such as:

Critical — content may not work correctly.

Warning — potentially problematic content that should be reviewed.

Info — unusual or unnecessary files that may be worth checking.

Each issue provides information about what was detected, where it was found, and what can be done about it.

### 🧹 Duplicate Finder

Find duplicate files and duplicated mod content inside your installation.

Useful for large installations where multiple versions of the same car, track, skin, or configuration have accumulated over time.

Compare:

File names

File sizes

File hashes

Directory locations

Content versions


### 🛠️ Safe Fixes

AC Mod Analyzer can provide automated fixes for supported problems.

Before modifying content, the application can create a backup so changes can be reverted if necessary.

Example workflow:

Scan → Review → Backup → Fix → Verify

The goal is to make automated cleanup safe rather than simply deleting files without explanation.

### 📊 Mod Health

Get an overall overview of your Assetto Corsa installation.

Example:

MOD HEALTH

91 / 100

2,481 Mods

2,214 Healthy

143 Warnings

87 Broken

37 Duplicates


The health score gives you a quick way to understand whether your installation is clean or requires attention.

### 🎨 Interface

AC Mod Analyzer is designed as a modern standalone desktop application rather than a traditional file-management utility.

The interface focuses on:

Clean navigation

Fast scanning

Clear problem indicators

Detailed mod information

Search and filtering

Dark and light themes

Custom accent colors

Responsive layouts

Minimal unnecessary UI

Available themes


The interface can support multiple visual themes, including:


Dark

Light

Graphite

Midnight

Purple

Custom accent variants


The goal is to let users choose an interface that fits their setup while keeping the application consistent and readable.

### 📁 Content Overview

The main dashboard provides a complete overview of the installation.

Users can quickly access:

Overview

Cars

Tracks

Skins

Problems

Duplicates

Large Files

Scan History

Settings


Each section focuses on a specific part of the Assetto Corsa content library.

### 🔎 Search & Filters

Large mod collections can contain thousands of files, so the application includes filtering and search tools.

Filter content by:

Cars

Tracks

Skins

Healthy

Warning

Broken

Duplicate

Missing dependency

Recently scanned

File size


Search can be used to quickly locate a specific mod or problem.

### 📋 Mod Details

Selecting a mod opens a detailed inspection view.

Example:

BMW M4 GT3

Status: WARNING

Version: 1.2

Size: 1.84 GB

FILES

✓ ui_car.json

✓ data.acd

✓ lods.ini

⚠ driver3d.ini

✓ model

⚠ skins


ISSUES

2 warnings detected

[ View Files ] [ Analyze ] [ Fix ]

This makes it possible to investigate a specific mod without manually opening its folders.

💾 Scan History

Previous scans can be stored locally so users can compare the state of their installation over time.

Example:

August 26

2,481 mods

126 issues


August 20

2,447 mods

184 issues


August 12

2,391 mods

241 issues


This can make it easier to identify when new problems were introduced.

### 🔐 Local & Privacy-Friendly

AC Mod Analyzer is designed around local analysis.

Your Assetto Corsa installation is analyzed directly on your computer, without requiring you to upload your entire mod collection to a third-party service.

No unnecessary cloud dependency is required for basic scanning and diagnostics.

### ⚡ Performance

The analyzer is designed for large Assetto Corsa installations.

The scanning system can use:

Parallel file analysis

Cached results

Incremental scanning

File hashing

Duplicate detection

Configurable scan depth

Local result storage


This allows repeated scans to avoid unnecessarily processing unchanged files.

### 🗂️ Supported Content

The project is primarily focused on Assetto Corsa custom content such as:

Cars

Tracks

Skins

Configurations

UI data

Audio files

Models

Textures

AI data

Setup files

Supporting mod files


Support for additional content types can be added as the project develops.

### 🚧 Roadmap

Phase 1

Basic project structure

Assetto Corsa directory detection

Content scanner

Car analysis

Track analysis

Duplicate detection

Problem detection

Search and filtering

Phase 2

Mod health score

Detailed mod inspector

Scan history

Backup system

Safe automated fixes

Large file analyzer

Phase 3

Advanced dependency detection

Advanced configuration validation

Improved duplicate detection

Performance optimizations

Additional themes

Exportable scan reports

### 🎯 Project Goal

The long-term goal of AC Mod Analyzer is to become a complete diagnostic toolkit for Assetto Corsa installations.

Large mod collections can become difficult to maintain over time. Old versions, duplicated files, incomplete downloads, broken configurations, and unnecessary content can accumulate without the user realizing it.

AC Mod Analyzer aims to make that process simple:

Scan your content. Find what's wrong. Fix what can be fixed. Keep your installation clean.

### 🤝 Contributing

Contributions, bug reports, feature requests, and suggestions are welcome.

If you find an issue or have an idea for improving the analyzer, feel free to open an issue or submit a pull request.

## 📜 License

This project is intended as an independent utility for analyzing locally installed Assetto Corsa content.

Assetto Corsa and related trademarks belong to their respective owners.

AC Mod Analyzer is not affiliated with or endorsed by the creators of Assetto Corsa.
