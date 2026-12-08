# Pratham Brahmbhatt — Cybersecurity Portfolio

Portfolio for Pratham Brahmbhatt, served by GitHub Pages at [pro4501.github.io/portfolio](https://pro4501.github.io/portfolio/). The page keeps the editorial column (about 1100px, Inter for reading) on a graphite background close to GitHub dark. One muted terminal green is the accent. Amber is used only for the `$` prompt. JetBrains Mono is used for section commands, the hero terminal, dates, credential IDs, and tool tags.

No photograph is used. The supplied illustrations (`images/pentester-avatar-illustrated.jpg`, `images/pentester-hero-illustrated.jpg`) stay in the repository and are not shown on the page.

Facts on the page follow confirmed CV and LinkedIn notes. Nothing here is a placeholder profile.

## Project structure

```text
portfolio/
├── index.html
├── favicon.svg
├── README.md
├── files/
│   └── HookLink-Security-Assessment-Report-Public.pdf
└── images/
    ├── og.png
    ├── certs/                         # one thumbnail per certification
    ├── pentester-avatar-illustrated.jpg
    ├── pentester-hero-illustrated.jpg
    ├── soc-alert-triage-demo.jpg
    ├── chain-of-custody-contract.jpg
    ├── nmap-practice-range.jpg
    ├── pro-test-passive-scan.png
    ├── pwnlab-recon-nmap.jpg
    ├── forensicflow-ai.jpg
    ├── hooklink-certificate.jpg
    ├── kc7-threat-hunt.jpg
    ├── hospitality-portal.jpg
    └── settle-acknowledgement.jpg
```

Image paths are relative (`images/...`) so they resolve under `/portfolio/` on GitHub Pages. The two illustrated portraits are unused by the page. `images/og.png` is a text-only terminal card for link previews. `favicon.svg` is a `>_` mark. Neither uses a photograph.

## Sections

| Section | ID | What it shows |
|---------|-----|----------------|
| Opening | `#top` | Name, role, `[+] open to roles`, the hero terminal, and a proof bar |
| About | `#about` | London (Wembley) background, focus areas, and current status |
| Experience | `#experience` | Work history, newest first |
| Projects | `#projects` | Case studies (problem, approach, tools, outcome) and coursework notes |
| Write-ups | `#writeups` | The HookLink public report and the PwnLab: Init lab write-up |
| Achievements | `#achievements` | OWASP London CTF placement, then the Settle disclosure |
| Certifications | `#certifications` | Twelve credentials with All / AI Security / Threat Hunting / Web Security filters |
| Education | `#education` | MSc and BSc at Middlesex University |
| Skills | `#skills` | Tools, frameworks, and TryHackMe / Hack The Box cards |
| Contact | `#contact` | Roles, timing, London, email, LinkedIn, and GitHub |

## Experience

Newest first:

- **Mercor** — Generalist Expert (Contractor), remote, Aug–Oct 2026. AI-related project work.
- **Rynex Security** — Penetration Testing / Red Team Intern, Jul–Aug 2026. Four authorised engagements, including a public-facing website, a Metasploitable target, and an OS dump supplied by Rynex. The page does not name a fourth target.
- **Bugcrowd** — Security Researcher (handle `pratham4501`). Responsibly reported two valid security issues through Settle's vulnerability disclosure programme on Bugcrowd; both triaged and accepted as valid, with a written acknowledgement from Settle.
- **Yatri India** — General Manager, Wembley, Dec 2024–May 2026 (previously Assistant Manager, Sep 2022–Nov 2024). The title and the December 2024 start are unchanged. LinkedIn still shows a longer General Manager range; that conflict is not copied here.

## Education

- **MSc Cybersecurity & Emerging Threats**, Middlesex University — Sep 2026–Sep 2028, including a placement year. Postgraduate study in emerging cyber threats, including AI-enabled attacks, LLM and agent security, supply-chain compromise and cloud-native threats.
- **BSc Cybersecurity & Digital Forensics**, Middlesex University — 2020–2024, 2:1.

The MSc is not labelled part-time or full-time. The September 2028 end, with a placement year, is the date used on the page. LinkedIn currently lists Sep 2026–Sep 2027.

## Certifications

Newest first. Each entry shows the issuer, issue date, and credential ID. A Verify link is included only where one was supplied.

| Certificate | Issuer | Issued | Credential ID | Verify |
|-------------|--------|--------|---------------|--------|
| AI Security for Everyone | AI Security University | Dec 2026 | 937791be-8159-4bfd-aa54-b9c9a099368e | [Verify](https://aisec.university/verify/937791be-8159-4bfd-aa54-b9c9a099368e) |
| Managing Your Agentic Employees | AI Security University | Dec 2026 | 137cec2c-483d-4509-864c-07d2b5c0862b | [Verify](https://aisec.university/verify/137cec2c-483d-4509-864c-07d2b5c0862b) |
| HookLink Web Range (Certificate of Completion, signed Leighlin Ramsay) | WebVerse Pro | 30 Nov 2026 | 7AF236B3 | No external verify link. The entry links to the HookLink project on the page. |
| LLM Security Fundamentals | AI Security University | Oct 2026 | a288406f-b623-4b7f-9b22-6dd67968de29 | [Verify](https://aisec.university/verify/a288406f-b623-4b7f-9b22-6dd67968de29) |
| Introduction to AI Security | AI Security University | Oct 2026 | a301d21a-6505-40c9-90b5-e8231c23baed | [Verify](https://aisec.university/verify/a301d21a-6505-40c9-90b5-e8231c23baed) |
| Zero Touch API Governance | AI Security University | Oct 2026 | f5623241-e124-40ea-a5bb-8ffc43da27f1 | [Verify](https://aisec.university/verify/f5623241-e124-40ea-a5bb-8ffc43da27f1) |
| Virustotal Fundamentals | KC7 Foundation | Jul 2026 | 73769 | [Verify](https://kc7cyber.com/certificate/earned/73769) |
| MCP Security Fundamentals | AI Security University | Jul 2026 | ae0cbcf6-a355-4078-b98f-6a5d1fedb1b9 | [Verify](https://aisec.university/verify/ae0cbcf6-a355-4078-b98f-6a5d1fedb1b9) |
| Jojo's Hospital | KC7 Foundation | Jul 2026 | 68430 | [Verify](https://kc7cyber.com/certificate/earned/68430) |
| Valdorian Times | KC7 Foundation | Jul 2026 | 67455 | [Verify](https://kc7cyber.com/certificate/earned/67455) |
| Rap Beef | KC7 Foundation | Jun 2026 | 67263 | [Verify](https://kc7cyber.com/certificate/earned/67263) |
| AI Testing | IT Talent Hub | Nov 2024 | None on file | No credential link |

## Projects

Project cards use an image that actually exists in the public repo, on the live demo, or as output from that repo's own code. Coursework notes have no repository link. The private archived `cloude9-cafe` repo is not used.

| Project | Image source | Link |
|---------|--------------|------|
| Multi-Agent SOC Analyst Platform | `images/soc-alert-triage-demo.jpg` — output of `python main.py --demo` in [soc-alert-triage](https://github.com/pro4501/soc-alert-triage) | [Repository](https://github.com/pro4501/soc-alert-triage) |
| Pro-Test | `images/pro-test-passive-scan.png` — `examples/local-demo/screenshots/passive-scan.png` in [pro-test](https://github.com/pro4501/pro-test). Localhost passive demo only. | [Repository](https://github.com/pro4501/pro-test) |
| Chain of Custody Management System | `images/chain-of-custody-contract.jpg` — opening of `contracts/EvidenceCustody.sol` in [chain-of-custody](https://github.com/pro4501/chain-of-custody) | [Repository](https://github.com/pro4501/chain-of-custody) |
| KC7 Threat Hunting Investigations | `images/kc7-threat-hunt.jpg` — existing still. No public repository for this project. | None |
| Hospitality Staff Training Portal | `images/hospitality-portal.jpg` — existing still. No public repository linked. | None |
| Nmap Practice Range | `images/nmap-practice-range.jpg` — screenshot of the live page | [Repository](https://github.com/pro4501/nmap-practice-range) and [live demo](https://pro4501.github.io/nmap-practice-range/) |
| PwnLab: Init | `images/pwnlab-recon-nmap.jpg` — `screenshots/01-recon-nmap.jpg` in [writeups/pwnlab-init](https://github.com/pro4501/writeups/tree/main/pwnlab-init). Recon only. The credential screenshot in that repo is not published here. | [Repository](https://github.com/pro4501/writeups/tree/main/pwnlab-init) |
| ForensicFlow AI | `images/forensicflow-ai.jpg` — the app's upload screen, from [forensicflow-ai](https://github.com/pro4501/forensicflow-ai) | [Repository](https://github.com/pro4501/forensicflow-ai) |
| HookLink Web Range | `images/hooklink-certificate.jpg` — WebVerse Pro certificate. No photograph. | [Public report](files/HookLink-Security-Assessment-Report-Public.pdf), [write-up](https://github.com/pro4501/writeups/tree/main/webverse-hooklink), [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7533319741835444224/) |
| Digital Forensic Investigation (BSc), Sep 2022–May 2023 | None | No public repository. Middlesex University. |
| Bash System Info Menu Tool | None | No public repository |
| GRC Report on a Hypothetical Organisation | None | No public repository. Middlesex University. |
| MATLAB Encryption and Decryption Tool | None | No public repository |
| Python Game: Threading and OOP | None | No public repository. Middlesex University. |

HookLink copy on the page stays at the public level: an authorised WebVerse Labs Pro web-app range (a mock dating-app platform), 7/7 flags, the full chain in about an hour from an anonymous visitor to root on the moderation server, and the access-control lesson. It does not include flags, request paths, payloads, or secrets. The hosted PDF is the sanitized public report. PwnLab copy stays at the educational-lab level and does not repeat credentials or exploit steps.

The write-ups repo also has NovaTrack, Tr0ll 1, and Kioptrix Level 1.3. Those three are on the page as write-up entries: a summary, the attack chain, the tools, and the findings, plus a link to the GitHub write-up. NovaTrack also links to the lab repository named in that write-up. None of the three directories contains an image. The entries do not include payloads, credentials, or exploit commands. No other write-up directory is in that repo.

## Achievements

Newest first:

- **2nd Place – OWASP London CTF**, OWASP London Chapter, Nov 2026. Placed 2nd, solo, in the chapter Capture the Flag sponsored by Bugcrowd and TryHackMe. No photograph is used.
- **Settle (Bugcrowd VDP)**, October 2026. Two valid reports, accepted as P4, with the written acknowledgement. The page stays at that severity label. It does not add endpoints, steps, or payloads.

## Training

Styled profile cards. They repeat only the stats already published on the page: TryHackMe top 20% (handle `08prathambarot`, from the public profile field `rank` / `topPercentage` on 8 December 2026), and 6 Hack The Box Academy badges. Modules include Network Enumeration with Nmap. The public badge image is not shown. No points or room count is added.

- [TryHackMe — 08prathambarot](https://tryhackme.com/p/08prathambarot)
- [Hack The Box Academy](https://profile.hackthebox.com/profile/01a162d7-4b64-7167-b3c1-ba81b749f5f5)
- Completed AI Security University courses, including MCP Security Fundamentals, AI Security for Everyone, and Zero Touch API Governance.

## Contact

Open to penetration testing, SOC analyst, and AI/LLM security roles, including a placement or internship, and full time from September 2027. London-based (Wembley). Also open to junior penetration tester, security consultant, and GRC roles in the UK.

There is no CV file in the repository, so the page has no download button. Copy email uses the address already on the page.

The subject profile also notes that he finds the way in, then writes the finding so the client's SOC knows how to catch it, with every finding mapped to a detection and a fix.

- Email: [08prathambarot@gmail.com](mailto:08prathambarot@gmail.com)
- LinkedIn: [linkedin.com/in/prathambrahmbhatt](https://www.linkedin.com/in/prathambrahmbhatt/)
- GitHub: [github.com/pro4501](https://github.com/pro4501)

External links use `target="_blank"` and `rel="noopener"`.

## Local preview

No build step. From the repository root:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Styling

CSS custom properties live at the top of the `<style>` block in `index.html`:

```css
:root {
  --bg: #0d1117;       /* Graphite, not pure black */
  --ink: #e6edf3;      /* Body text */
  --accent: #3fb950;   /* Muted terminal green */
  --amber: #d29922;    /* Prompt only */
}
```

The opening is the name, role, `[+] open to roles`, and summary beside a small terminal card. The card runs `whoami`, `cat focus.txt`, and `cat status.txt` once. A proof bar under the hero counts up to 12 certifications, 4 red-team engagements, 2nd at OWASP London CTF, and 2 valid bug bounty reports, and shows TryHackMe top 20% as a fixed label. The contact terminal types the same roles once when it scrolls into view. A 2px line tracks scroll position. `?` opens a keyboard help dialog, and the footer has the same control. `prefers-reduced-motion` shows the terminal text and the proof numbers immediately, leaves the cursor still, and does not run the count-up or the contact type-on. A faint dot grid sits behind the column. Section labels are shell commands (`ls ./projects`, `ls ./writeups`, `./contact`) and the headings stay in Inter.

Certificate filters are tabs: All (12), AI Security (7), Threat Hunting (4), and Web Security (1). Filtering hides cards with the `hidden` attribute and leaves the lightbox bindings in place. Arrow keys move the selected tab.

The column is `min(1100px, 100%)`. Project images keep their aspect ratio inside a dark frame (`max-height`, `object-fit` is not used to crop). The HookLink certificate and other stills stay fully visible.

## Accessibility

- `prefers-reduced-motion` turns off smooth scrolling, the hero and contact typewriters, and the proof-bar count-up. The cursor stays visible and does not blink. Final text and numbers are in the HTML.
- Sticky header. Section links stay visible and wrap onto extra lines on narrow screens. A short script marks the section in view.
- Certification filters are a tablist. The certificate lightbox and the keyboard help dialog trap focus, close on Escape, and return focus to the control that opened them.
- Copy email announces the result in a status message.
- Single-key jumps (`h`, `a`, `e`, `p`, `w`, `v`, `f`, `d`, `s`, `t`) and `c` to copy email are ignored while a dialog is open, and while Ctrl, Alt, or Meta is held.
- Headings sit below the bar via `scroll-padding` set from the header height
- Visible focus styles on links and buttons
- One `h1`. Section titles are `h2`. The shell commands above them are `aria-hidden`. Cards and entries use `h3`; coursework titles and training groups use `h4`
- The hero terminal and the contact terminal repeat facts already in the page and are hidden from assistive tech
- Project images have descriptive alt text and scale with the viewport
- Body text, muted text, green links, and the amber prompt meet WCAG AA on the graphite background

## Browser support

Current Chrome, Firefox, Safari, and Edge. The page uses CSS custom properties, Grid, Flexbox, one cursor blink, and Intersection Observer. There is no framework and no animation library.
