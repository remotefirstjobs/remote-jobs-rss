<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.svg">
  <img alt="Remote Jobs RSS by Remote First Jobs. A feed for every job category and skill. Free and public." src=".github/assets/hero-light.svg" width="100%">
</picture>

# Remote Jobs RSS Feeds

**Free, no key.** Remote jobs from company career pages in your RSS reader.

[![Remote First Jobs][badge-site]](https://remotefirstjobs.com)
[![RSS: free][badge-free]](https://remotefirstjobs.com/rss)
[![feeds: per category][badge-feeds]](#feed-urls)
[![docs: /rss][badge-docs]](https://remotefirstjobs.com/rss)

[Remote First Jobs](https://remotefirstjobs.com) · [RSS page](https://remotefirstjobs.com/rss) · [Feed URLs](#feed-urls) · [OPML](remote-jobs.opml) · [Jobs API](https://github.com/remotefirstjobs/remote-jobs-api) · [MCP server](https://github.com/remotefirstjobs/remote-jobs-mcp)

</div>

## Quick start

Paste a feed URL into any app that reads RSS:

```text
https://remotefirstjobs.com/rss/jobs/python.rss
```

Every jobs page on Remote First Jobs has a feed: take the slug from the page URL,
`https://remotefirstjobs.com/jobs/<slug>`, and use

```text
https://remotefirstjobs.com/rss/jobs/<slug>.rss
```

To add every category at once, import [remote-jobs.opml](remote-jobs.opml) into your reader.

## API, RSS or MCP

| | What you get | Use it for | Page |
|---|---|---|---|
| [API](https://github.com/remotefirstjobs/remote-jobs-api) | JSON, search by text and category, up to 5 pages of 100 jobs | Your app, site or job board | [/jobs-api](https://remotefirstjobs.com/jobs-api) |
| **RSS** (this repo) | One feed per category and skill, the newest 100 jobs | An RSS reader, Slack, a webhook | [/rss](https://remotefirstjobs.com/rss) |
| [MCP](https://github.com/remotefirstjobs/remote-jobs-mcp) | Job search as tools for AI apps | AI assistants and code editors that support MCP | [/mcp](https://remotefirstjobs.com/mcp) |

## Feed URLs

| Feed | URL |
|---|---|
| All remote jobs | `https://remotefirstjobs.com/rss/jobs.rss` |
| Software Development | `https://remotefirstjobs.com/rss/jobs/software-development.rss` |
| Cybersecurity | `https://remotefirstjobs.com/rss/jobs/cybersecurity.rss` |
| Customer Service | `https://remotefirstjobs.com/rss/jobs/customer-service.rss` |
| Design | `https://remotefirstjobs.com/rss/jobs/design.rss` |
| Marketing | `https://remotefirstjobs.com/rss/jobs/marketing.rss` |
| Sales | `https://remotefirstjobs.com/rss/jobs/sales.rss` |
| Product | `https://remotefirstjobs.com/rss/jobs/product.rss` |
| Business | `https://remotefirstjobs.com/rss/jobs/business.rss` |
| Data | `https://remotefirstjobs.com/rss/jobs/data.rss` |
| DevOps | `https://remotefirstjobs.com/rss/jobs/devops.rss` |
| Finance & Legal | `https://remotefirstjobs.com/rss/jobs/finance-legal.rss` |
| Human Resources | `https://remotefirstjobs.com/rss/jobs/hr.rss` |
| QA | `https://remotefirstjobs.com/rss/jobs/qa.rss` |
| Writing | `https://remotefirstjobs.com/rss/jobs/writing.rss` |
| Project Management | `https://remotefirstjobs.com/rss/jobs/project-management.rss` |

Skill and other pages work the same way, for example `python`, `golang`, `react`, `ai`, `senior`,
`entry-level`, `full-time` or `contract`. The [RSS page](https://remotefirstjobs.com/rss) lists the popular ones.

- Each feed holds the newest 100 matching jobs, newest first.
- A job enters the feeds 6 hours after it goes live on the site.
- The server rebuilds a feed every 10 minutes, and shared caches keep a copy for up to an hour.

## What is in a feed item

| Field | Meaning |
|---|---|
| `title` | Job title and company name, as `<title> at <company>`. |
| `link` | The job page on Remote First Jobs, where you apply. |
| `description` | A plain-text excerpt of up to 300 characters, cut at a word and ended with `…`. The full description is on the job page. |
| `guid` | The job ID. |
| `pubDate` | When the job went live. |

[sample-item.xml](sample-item.xml) shows the shape of a feed with one item, with a placeholder job.

## Recipes

- **RSS reader:** import [remote-jobs.opml](remote-jobs.opml) where your reader offers an OPML import, or paste
  one feed URL.
- **Slack:** with Slack's RSS app installed, type `/feed subscribe https://remotefirstjobs.com/rss/jobs/python.rss`
  in a channel. `/feed list` shows the channel's feeds, `/feed remove <ID>` drops one
  ([Slack help](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)).
- **Webhook:** poll a feed, keep the `guid` values you have sent, and post only items with a new `guid`. Once an
  hour is enough, given the cache above.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/how-it-works-dark.svg">
  <img alt="Company career pages, then Remote First Jobs, then /rss/jobs/slug.rss, then your RSS reader" src=".github/assets/how-it-works-light.svg" width="100%">
</picture>

## Data terms and credit

The feeds are free and public, under the rules on the [RSS page](https://remotefirstjobs.com/rss):

- If you show these jobs on your website or app, credit Remote First Jobs as the source with a link back.
- Do not pass these jobs on to other services as a feed or dataset, for example to LinkedIn Jobs, Indeed or
  Jooble, and do not resell them.

The job data stays under the [Remote First Jobs terms](https://remotefirstjobs.com/terms). For jobs as soon as
they go live, see the paid plans of the [Remote Jobs API](https://remotefirstjobs.com/jobs-api).

## Support

Questions and reports go through the [contact page](https://remotefirstjobs.com/contact-us).

Remote First Jobs was previously called JobsCollider. Links to the old repo redirect here, and jobscollider.com
feed URLs redirect to remotefirstjobs.com.

## License

The docs and files in this repo are under the [MIT License](LICENSE). The job data the feeds serve stays under
the [Remote First Jobs terms](https://remotefirstjobs.com/terms).

---

<div align="center">

[remotefirstjobs.com](https://remotefirstjobs.com) · [Remote Jobs RSS](https://remotefirstjobs.com/rss) · [Remote Jobs API](https://remotefirstjobs.com/jobs-api)

</div>

[badge-site]: https://img.shields.io/badge/remotefirstjobs.com-E9003E?style=flat-square&labelColor=0F1215&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzMDAgMzAwIj48cmVjdCB3aWR0aD0iMzAwIiBoZWlnaHQ9IjMwMCIgcng9IjQ4IiBmaWxsPSIjRTkwMDNFIi8%2BPHBhdGggZD0iTTEwMy4yMTEgMjEyLjIxOEwxMDIuODk0IDE3OS4xNTNDMTAyLjg5NCAxNTYuMDYgMTAzLjUyOSAxMzguNjUzIDEwNC44MDEgMTI2LjkzMkMxMDYuMDcyIDExNS4yMTEgMTA2LjcwOCAxMDkgMTA2LjcwOCAxMDguM0MxMDkuMDM4IDEwMi4xNzcgMTEzLjQ4OCA5OS4xMTU2IDEyMC4wNTcgOTkuMTE1NkMxMjEuNTQgOTkuMTE1NiAxMjIuMjgyIDk5LjgxNTMgMTIyLjI4MiAxMDEuMjE1QzEyMi4yODIgMTAxLjM5IDEyMi4wNyAxMDIuNzg5IDEyMS42NDYgMTA1LjQxNEMxMTcuODMyIDEyOS45MDYgMTE1LjkyNSAxNjIuMjcxIDExNS45MjUgMjAyLjUwOUMxMTUuOTI1IDIwNy40MDcgMTE2Ljc3MyAyMTguNjA0IDExOC40NjggMjM2LjA5OEMxMjAuMTYzIDI1My41OTMgMTIwLjkwNCAyNjMuNzQgMTIwLjY5MyAyNjYuNTM5QzEyMC40ODEgMjY5LjUxMyAxMTguNzg2IDI3MSAxMTUuNjA3IDI3MUMxMDguODI3IDI3MC40NzUgMTAxLjMwNCAyNjYuMTAyIDkzLjA0MDQgMjU3Ljg3OUM4NC45ODg1IDI0OS42NTYgNzcuNDY2MiAyMzkuMjQ3IDcwLjQ3MzggMjI2LjY1MUM2My40ODEzIDIxNC4wNTUgNTcuNjU0MSAxOTkuMzYgNTIuOTkyNSAxODIuNTY1QzQ4LjMzMDggMTY1Ljc3IDQ2IDE0OS4zMjUgNDYgMTMzLjIzQzQ2IDExNy4xMzUgNTAuMDI2IDEwMC4zNCA1OC4wNzggODIuODQ1NkM2Mi43Mzk2IDczLjA0ODYgNjguMjQ4OSA2NC4xMjYzIDc0LjYwNTcgNTYuMDc4OEM4MS4xNzQ0IDQ4LjAzMTQgODkuNzU2MSA0MS4zODM0IDEwMC4zNTEgMzYuMTM1QzExMC45NDYgMzAuNzExNyAxMjIuNiAyOCAxMzUuMzEzIDI4QzE1OC44MzQgMjggMTc3LjkwNCAzNi40ODQ4IDE5Mi41MjUgNTMuNDU0N0MyMDcuMzU3IDcwLjI0OTUgMjE0Ljc3NCA4OS40MDYxIDIxNC43NzQgMTEwLjkyNEMyMTQuNzc0IDEzNi4xMTcgMjA0LjkyMSAxNTUuMDk5IDE4NS4yMTQgMTY3Ljg2OUMxNzQuNjE5IDE3NC44NjcgMTYxLjggMTc5LjA2NiAxNDYuNzU2IDE4MC40NjVDMTQ1LjI3MiAxODAuODE2IDE0NC41MzEgMTgxLjUxNSAxNDQuNTMxIDE4Mi41NjVDMTQ0LjUzMSAxODYuMDY0IDE0OC40NSAxOTIuNDQ5IDE1Ni4yOTEgMjAxLjcyMUMxNjQuMzQyIDIxMC44MTggMTc1LjA0NCAyMTkuOTE2IDE4OC4zOTMgMjI5LjAxM0MyMDEuOTU0IDIzNy45MzUgMjE0Ljc3NCAyNDIuODMzIDIyNi44NTIgMjQzLjcwOEMyMzQuNjkxIDI0My43MDggMjM4LjgwNyAyNDIuOTAyIDI0NC41IDIzOEMyNDYuNjE5IDIzNS45MDEgMjQ5LjQ1IDIzNS43MjUgMjUwIDIzNkMyNTIgMjM3IDI1NC41IDIzOS44NDMgMjU0LjUgMjQyQzI1NC41IDI0MyAyNTUuMzUxIDI0NC43NTggMjUwLjA1NCAyNDkuNDgyQzI0NC43NTYgMjU0LjAzIDIzOS42NzEgMjU3Ljc5MSAyMzQuNzk4IDI2MC43NjZDMjIzLjU2NyAyNjcuNTg5IDIxMC44NTMgMjcxIDE5Ni42NTcgMjcxQzE4Mi42NzIgMjcxIDE3MC41OTQgMjY3LjUwMSAxNjAuNDIzIDI2MC41MDNDMTUwLjQ2NCAyNTMuNTA2IDE0Mi44MzUgMjQ0LjMyMSAxMzcuNTM4IDIzMi45NDlDMTI3LjE1NSAyMTAuNzMxIDEyMS45NjQgMTg3LjI4OCAxMjEuOTY0IDE2Mi42MjFDMTIxLjk2NCAxNTkuOTk3IDEyMy4xMjkgMTU4LjY4NSAxMjUuNDYgMTU4LjY4NUMxMjYuMzA4IDE1OC44NTkgMTI3Ljc5MSAxNTkuNjQ3IDEyOS45MSAxNjEuMDQ2QzEzNi4wNTQgMTY1LjA3IDE0My4yNTkgMTY3LjQzMiAxNTEuNTIzIDE2OC4xMzJDMTYxLjA1OSAxNjguMTMyIDE2OC4yNjMgMTY0LjgwOCAxNzMuMTM2IDE1OC4xNkMxNzguMjIyIDE1MS4zMzcgMTgwLjc2NSAxNDIuNDE1IDE4MC43NjUgMTMxLjM5M0MxODAuNzY1IDEyMC4xOTcgMTc4LjMyNyAxMDguODI1IDE3My40NTQgOTcuMjc4NkMxNjguNTggODUuNTU3MyAxNjAuNjM0IDc1LjMyMjkgMTQ5LjYxNiA2Ni41NzU2QzEzOC41OTcgNTcuODI4MyAxMjUuODg0IDUzLjQ1NDcgMTExLjQ3NSA1My40NTQ3QzEwMC4yNDUgNTMuNDU0NyA4OC45MDg1IDYwLjM2NSA3Ny40NjYzIDc0LjE4NThDNjYuMjM1OCA4OC4wMDY1IDYwLjYyMDcgMTA0LjUzOSA2MC42MjA3IDEyMy43ODNDNjAuNjIwNyAxMzguNDc4IDY0LjExNjkgMTU0LjgzNiA3MS4xMDk0IDE3Mi44NTVDNzguMTAxOSAxOTAuNyA4OC4yNzI4IDIwNi43MDcgMTAxLjYyMiAyMjAuODc4SDEwMS45NEMxMDIuNTc2IDIyMC44NzggMTAyLjg5NCAyMjAuMTc4IDEwMi44OTQgMjE4Ljc3OUwxMDMuMjExIDIxMi4yMThaIiBmaWxsPSIjZmZmIi8%2BPC9zdmc%2B
[badge-free]: https://img.shields.io/badge/RSS-free-B84A00?style=flat-square&labelColor=0F1215&logo=rss&logoColor=white
[badge-feeds]: https://img.shields.io/badge/feeds-per%20category-B84A00?style=flat-square&labelColor=0F1215
[badge-docs]: https://img.shields.io/badge/docs-%2Frss-B84A00?style=flat-square&labelColor=0F1215
