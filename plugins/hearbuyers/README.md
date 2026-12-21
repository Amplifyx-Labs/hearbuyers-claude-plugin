# HearBuyers for Claude

HearBuyers finds people on Reddit and X who are asking for what you sell. This plugin connects Claude to your
HearBuyers project, so you can ask it to find new buyers, read a match in full, move matches between stages, mark
posts that aren't a fit, draft a reply, DM or email, manage what the project listens for, list your strongest leads,
and see brand mentions and an overview of the last days.

Nothing is posted or sent from Claude: drafts stay in HearBuyers until a person sends them.

## Install

In Claude Code:

```
/plugin install hearbuyers --marketplace Amplifyx-Labs/hearbuyers-claude-plugin
```

In Claude on the web, desktop or mobile, add the HearBuyers connector from the directory instead.

## Setup

Install the plugin, then connect: Claude opens hearbuyers.com, you sign in (email or Google) and approve access to
one project you own or administer. No key to copy. Claude gets a key named "MCP: <client>" in that project; revoke it
on the API page in HearBuyers to disconnect at any time. You need a HearBuyers plan or trial.

The plugin connects to `https://api.hearbuyers.com/mcp`.

## Skills

- `/hearbuyers:buyers` – the newest strong matches, read and triaged, with drafts for the best ones.
- `/hearbuyers:listen` – review and adjust what the project listens for.
- `/hearbuyers:report` – an overview of the last days and brand mentions.

## Tools

`find_buyers`, `get_match`, `update_match`, `draft_reply`, `list_listeners`, `add_listener`, `remove_listener`,
`list_leads`, `brand_signals`, `overview`.

## The people in your matches

How they are told: HearBuyers never contacts them. They hear about it only if you choose to answer, and then they
get a normal reply, DM or email that you send yourself from your own named account, in answer to their own public
post, so they see who is contacting them and why and can ignore or block you. HearBuyers never records calls,
meetings or private messages.

Where the data comes from: only public Reddit and X posts and the author's public profile (handle, name, bio,
website; an email address only if it is in the public bio). Our legal basis is legitimate interest (GDPR Art.
6(1)(f)), limited to what people chose to publish.

How to opt out: anyone can be removed by emailing hearbuyers@amplifyxlabs.com with the subject "Exclusion request"
and a link to their profile or a post. We delete everything about them for every team and never match them again,
within 7 days. Details: https://hearbuyers.com/privacy

## Support and policies

- Support: hearbuyers@amplifyxlabs.com
- Privacy policy: https://hearbuyers.com/privacy
- Terms: https://hearbuyers.com/terms
