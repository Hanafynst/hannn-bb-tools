# docu-floq-bb-tools

Build workflows for open-source bug bounty / penetration-testing tools.

This repository contains **only** GitHub Actions workflows that compile
well-known, public, open-source security tools from their upstream
repositories (ProjectDiscovery, tomnomnom, OWASP Amass, etc.) into
standalone binaries. The binaries are used locally for **authorized bug
bounty hunting** (in-scope targets only, no exploitation of
out-of-scope assets).

No secrets, no credentials, no target lists, no exploit payloads are
stored here — only build recipes. Each workflow run records the exact
upstream commit SHA in `build-info.txt` inside the artifact.

## Tools built here

These are the tools that could not be built on the small local VM
(1.5 shared CPU, ~8 GB RAM) or that need a toolchain the VM lacks
(Rust, JDK/Gradle):

| Tool | Upstream | Kind |
|---|---|---|
| osmedeus | j3ssie/osmedeus | Go |
| assetfinder | tomnomnom/assetfinder | Go |
| gotator | Josue87/gotator | Go |
| aquatone | michenriksen/aquatone | Go |
| cloudlist | projectdiscovery/cloudlist | Go |
| findomain | Findomain/Findomain | Rust |
| rustscan | RustScan/RustScan | Rust |
| jwt-hack | hahwul/jwt-hack | Rust |
| apihunter | Teycir/ApiHunter | Rust |
| zmap | zmap/zmap | C (cmake) |
| nmap | nmap/nmap | C (autotools) |
| autorize | Quitten/Autorize | Python source (Burp ext., no build) |
| active-scan-plus-plus | PortSwigger/active-scan-plus-plus | Gradle (Burp ext.) |
| backslash-powered-scanner | PortSwigger/backslash-powered-scanner | Gradle (Burp ext.) |
| authmatrix | PortSwigger/authmatrix | Python source (Burp ext., no build) |
| logger-plus-plus | PortSwigger/logger-plus-plus | Gradle (Burp ext.) |
| hackvertor | PortSwigger/hackvertor | Gradle (Burp ext.) |
| idor-scanner | 6h4ack/IDOR-Scanner | Python source (no build) |

## Usage

Trigger manually: **Actions → Build BB Tools → Run workflow**.
Each job uploads one artifact named `tool-<name>` containing the binary
(or JAR) plus `build-info.txt`.
