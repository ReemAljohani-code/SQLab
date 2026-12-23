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

## SQL tutor

New to SQL? Open the no-typing walkthrough above the first exercise. Choose which specimen details to show, narrow the list by body site and run your first query. Each line of SQL appears beside its plain-English meaning.

Open **SQL tutor** below any editor to try an example, ask a question or request a clue. For example, trace one order to two result versions and see how the count changes. The guided tutor runs locally. Browsers with a compatible language model already installed can also generate open-ended replies. Use synthetic data only and check suggestions against the query output.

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

All records are synthetic. This is an educational development pilot, not a clinical system. Faculty review and formal learner evaluation are under development. The source archive includes attribution and partial curriculum mappings. No institutional affiliation, conference endorsement, continuing medical education credit, or educational effectiveness is claimed.
