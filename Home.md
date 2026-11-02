# YouTube Archive & Metadata Engine for Ricky L. Pinzon

[![Website](https://img.shields.io/badge/website-rickylpinzon.us-blue.svg)](https://rickylpinzon.us)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![CI/CD Status](https://github.com/RickyMunday/youtube-archive/actions/workflows/sync-channel.yml/badge.svg)](https://github.com/RickyMunday/youtube-archive/actions)
[![IndexNow Status](https://img.shields.io/badge/IndexNow-Enabled-brightgreen.svg)](https://www.indexnow.org)

Official automated broadcast sync, thumbnail repository, XML sitemaps, and Schema.org structured metadata generator for **Ricky L. Pinzon** (also known as **Ricky Munday**). 

---

## Institutional & Legal Identity
* **Creator / Researcher**: Ricky L. Pinzon (Ricky Munday)
* **Official Web Domain**: [https://rickylpinzon.us](https://rickylpinzon.us)
* **Corporate Entity**: Power in Chamber Inc. (California Secretary of State Entity #52486752)
* **Primary YouTube Channel**: [@RickyMunday](https://www.youtube.com/@RickyMunday) (`UCWkwW8xZBqqXjB4teSo5fPg`)

---

## Features & Automation
* **Automated RSS/Atom Polling**: Automatically monitors channel updates every 6 hours via GitHub Actions.
* **Thumbnail Archiving**: Fetches high-resolution video thumbnails, stores them locally with Git LFS support, and exposes them via jsDelivr CDN.
* **SEO & Sitemap Generation**: Builds Google/Bing-compliant XML video sitemaps and JSON-LD `VideoObject` / `Person` schema graphs.
* **Instant Indexing**: Automatically pings **IndexNow** and **Bing Webmaster Tools** upon successful artifact validation and commit.

---

## Licensing & Permissions
This repository and its associated documentation, feeds, and metadata are dual-licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license and the **MIT License**. See individual files or project configuration for details.