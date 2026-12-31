# FinderLaunch skill

Launch a product on [FinderLaunch](https://finderlaunch.com) from your AI assistant, and look up what other launch platforms cost and ask for. It works with Claude Code and other assistants that read `SKILL.md` files.

FinderLaunch is a launch platform for indie products. We run it and publish this skill.

## What you can ask

- "Where can I launch my invoicing app for free?"
- "Launch my product on FinderLaunch for free. The website is example.com."
- "When does my FinderLaunch launch go live?"

Your assistant shows you the launch text, the plan and the date first. It sends nothing until you approve.

## Install

**Claude Code, as a plugin** (the skill and the read-only server):

```
/plugin marketplace add pushkarsingh32/finderlaunch-skill
/plugin install finderlaunch@finderlaunch-skill
```

**Only the skill:**

```bash
npx skills add pushkarsingh32/finderlaunch-skill
```

**Only the read-only server**, no account or key:

```bash
claude mcp add --transport http finderlaunch-public https://finderlaunch.com/api/mcp/public
```

## API key

Reading needs no key. To launch or check your own launches, create a key at https://finderlaunch.com/settings?tab=api-keys and set it in your terminal:

```bash
export FINDERLAUNCH_API_KEY="your-key"
```

Don't paste the key into a chat or commit it to a repository.

## What it costs

| Launch | Price | When it goes live |
| --- | --- | --- |
| Free | $0, no badge or link back needed | 65 or more days after you submit. The wait grows as more makers book. |
| Premium | $4.99 once | On a day you choose |

The API never charges you. For Premium it returns a checkout link that you open yourself. Adult products, gambling and random chats with strangers are not accepted.

## What is in the read-only server

| Tool | What it does |
| --- | --- |
| `list_launch_platforms` | Compares launch platforms: free option and its conditions, cheapest paid option, and the date each was checked |
| `start_launch` | Checks if a website is already listed and returns a link to a drafted launch page. It submits nothing. |
| `get_launches` | This week's launches |
| `search_products`, `get_product` | Finds launched products |
| `list_categories` | The categories a product can launch in |

The API reference is at https://finderlaunch.com/developers. FinderLaunch is part of its own platform comparison, so check the other platforms' pages before you decide.

## What it sends

- Everything goes to `https://finderlaunch.com` and nowhere else. The repository has no scripts, hooks or tracking of its own.
- Looking things up sends your search words or a website address.
- Launching sends the product details you approved, together with your API key. They become a public product page.
- The skill reads the key from `FINDERLAUNCH_API_KEY`. The read-only server never asks for it.

## Links

[Privacy](https://finderlaunch.com/privacy) · [Terms](https://finderlaunch.com/terms) · [Report a problem](SECURITY.md) · [MIT license](LICENSE)
