# SQLab

**Interactive SQL learning through pathology and laboratory cases.**

Developed by **Reem Aljohani, MD**.

## Open the website

**[Launch SQLab](https://reemaljohani-code.github.io/SQLab/)**

The website is hosted on GitHub Pages. No account or installation is needed to use it. All exercises are available from the start.

![SQLab lesson workspace](SQLab-preview.png)

## Curriculum

31 cases in nine modules, 124 core exercises, 62 optional exercises, and six introductory edits. Each case follows Learn, Explore, Practice, and Apply.

Topics include SQL basics, filtering, summaries, joins, specimen quality, turnaround time, laboratory workload, and repeated test requests. Queries run in a real SQLite engine in the browser. Progress is stored only in the current browser.

## Source and development

[Download the complete React and TypeScript source](SQLab-source.zip), including content, references, tests, and build instructions. The files at the root of this repository are the compiled GitHub Pages website.

To rebuild from the source archive:

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm build:github
```

Upload the contents of `dist-github` to the publishing branch. The build uses `/SQLab/` for assets and hash-based lesson links so direct links and refreshes work on GitHub Pages. Earlier course environments are retained in the source archive; only SQLab is included in this website build.

## Educational scope

All records are synthetic. This is an educational development pilot, not a clinical system. Faculty review and formal learner evaluation are under development. Source attribution and introductory/partial curriculum mappings are available in the lesson notes. No institutional affiliation, conference endorsement, continuing medical education credit, or educational effectiveness is claimed.
