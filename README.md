<h1 align="center">Onlyoffice Desktop Editors 9 - Open-Source Office Suite for Windows 10/11</h1>

<p align="center"><i>Onlyoffice Desktop Editors 9 is a free, open-source office suite from Ascensio System SIA that edits DOCX, XLSX and PPTX files and also opens PDFs, all in one window. It is built for small businesses, remote teams and anyone who needs a familiar document editor that reads and writes Microsoft Office formats without surprises.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6f42c1?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Onlyoffice Desktop Editors 9 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://fr3eapp2008.github.io/onlyoffice-desktop-editors-9/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Onlyoffice Desktop Editors 9

Onlyoffice Desktop Editors 9 is an office productivity suite for Windows that combines a word processor, spreadsheet editor, presentation builder and PDF viewer in a single application. It is developed by Ascensio System SIA and released under the AGPL open-source license, and its main distinguishing trait is that it edits and saves native Microsoft Office formats rather than pushing you toward a proprietary format or a subscription.

The suite was designed for small businesses and distributed teams that pass documents back and forth with clients and colleagues who use Word, Excel and PowerPoint. It installs as an ordinary desktop program, stores files in whatever folder you choose, and can optionally connect to a document server so several people can edit the same file at once.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | 1 GB video memory, no network needed for local editing | Dedicated GPU plus stable connection for co-editing |
| Storage | 2 GB free disk space | 5 GB free on a fast drive |
| Plugin support | Enabled by default, internet access for the plugin marketplace | Curated plugin set installed and tested before rollout |

## What It Does

* Edits DOCX, XLSX and PPTX files while preserving layout, styles, formulas and comments from Microsoft Office.
* Opens PDF files for viewing and converts PDFs into editable DOCX or XLSX documents.
* Co-edits the same document in real time with teammates when connected to a compatible Onlyoffice Document Server.
* Converts files between Office formats, for example DOCX to PDF or XLSX to CSV, from the File menu.
* Runs plugins from a built-in marketplace to add translations, macros, formatting helpers and external service integrations.
* Tracks changes, comments and version history so multiple authors can review a document before it is final.

## Why It's Useful

A common problem is receiving an office file and not being able to open it because the machine has no Office license. Onlyoffice Desktop Editors 9 handles that situation directly: double-click a DOCX or XLSX file and it opens with the tabbed ribbon layout most people already recognise, then saves back to the same format so the recipient never sees a conversion artefact.

PDFs are often the awkward file type, especially when something inside them needs to be edited or copied into a report. Being able to open a PDF, convert it to an editable document and save it back as PDF is a task that otherwise means buying or subscribing to a separate tool. The suite folds that into the same window you already use for word processing.

For distributed teams the bigger issue is multiple people working on one file. Instead of emailing versions back and forth and hoping everyone is looking at the latest copy, the co-editing mode lets several people type in the same document at once, with change tracking and comments visible to all.

## Getting Started

1. Download the Windows installer from the official Onlyoffice website and run it, accepting the default installation folder.
2. Launch Onlyoffice Desktop Editors from the Start menu and sign in or select the skip option to use it locally without an account.
3. Open Settings > General and set the default save format to match your organisation, usually Office Open XML for DOCX, XLSX and PPTX.
4. Open an existing Word or Excel file with File > Open to confirm the suite reads your documents correctly.
5. Create a new document with File > New, type a short paragraph, then save it as DOCX and reopen it to verify the round trip.
6. Visit the Plugins tab and install one plugin you expect to use, such as a translation helper, to confirm plugin installation works.

## Common Tasks

**Convert a PDF to an editable document.** Open the PDF with File > Open and choose Convert to DOCX from the toolbar. The converted file opens as a normal document you can edit, then save back to PDF with File > Save As.

**Share a document for real-time editing.** Connect the desktop app to your Onlyoffice Document Server under Settings > Connection, open the document from the server portal and press the Co-editing button. Teammates who open the same file appear as coloured cursors inside the document.

**Track changes while reviewing a contract.** Open the file, switch on Track Changes from the Review tab, and edit as usual. Every insertion and deletion is recorded, and the author of each change can be accepted or rejected individually.

**Add a spreadsheet formula without losing compatibility.** Open the XLSX file and enter the formula in the cell; the suite supports standard Excel functions and saves them back in the XLSX format so Excel users see the same result.

## FAQ

### Does Onlyoffice Desktop Editors 9 work offline?

Yes. The desktop application runs entirely locally and does not require an internet connection for opening, editing and saving files. A connection is only needed for account sign-in, plugin installation from the marketplace, or co-editing through a Document Server.

### Can it open files created in Microsoft Office?

It reads and writes DOCX, XLSX and PPTX, which are the formats Word, Excel and PowerPoint use by default. Older formats such as DOC and XLS are supported on import, though the default save format is the newer Office Open XML.

### What is the difference between the desktop app and the Document Server?

The desktop app is a single-user editor installed on your Windows machine. The Document Server is a separate server component that adds browser-based editing and real-time co-editing, and the desktop app connects to it when you configure a server address.

### Do plugins require a paid subscription?

Plugins listed in the marketplace are individually distributed, and some are free while others require a license from the plugin author. Core editing features, including format conversion, change tracking and PDF viewing, work without any plugin.

## Notes

Onlyoffice is a trademark of Ascensio System SIA. Onlyoffice Desktop Editors 9 is distributed under the AGPL v3 open-source license, and the official installer and documentation are maintained by Ascensio System SIA. Feature availability may differ between the desktop and server editions.