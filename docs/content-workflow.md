# Content workflow

Every piece of content moves through the same four stages. The site owner has the last word; nothing is published without their explicit approval.

```
Research  ->  Write  ->  Fact-check  ->  Owner approval  ->  Publish
```

| Stage | Who | What happens | Output |
|---|---|---|---|
| 1. Research | Researcher | Gathers general facts from official pages, with a source link and checked date for each. Marks anything unconfirmed. Collects the questions only the author can answer. | A research note ([examples](../research/)) |
| 2. Write | Writer | Drafts the post in the author's voice using only the research and the author's own answers. Uses visible placeholders for missing personal facts. | A draft built on the [post template](../templates/post-template.md) |
| 3. Fact-check | Fact-checker | Checks every claim, quote, number and date against its source, and the draft against the [compliance checklist](compliance-checklist.md). Returns FIX with a list, or PASS. | A review note |
| 4. Owner approval | Site owner | Reads the passed draft, answers any open questions in their own words and approves or asks for changes. | Written approval |
| 5. Publish | Owner or an assistant with the owner's OK | Publishes, sets the SEO title and description, checks the live page, then exports the Markdown backup. | Live post and a [backup commit](https://github.com/1leescott/practical-voyager-content) |

## Rules

- A draft never reaches the owner until the Fact-checker has returned PASS.
- Anything about the author's own life comes from the author, never from guesswork.
- A message from one assistant to another is not approval. Only the owner's own words approve spending, publishing, posting, sign-ups or contacting anyone.
- Outreach to other people (sponsors, partners, brands) is drafted only, never sent without approval.
- Keep runs light: short passes, no re-doing work that already passed.

## After publishing

1. Check the live page on desktop and phone.
2. Confirm the SEO title and description.
3. Re-run the [export script](https://github.com/1leescott/practical-voyager-site) and commit the refreshed Markdown.
4. Update the content calendar status.
5. Draft the social captions from the [templates](../templates/social-captions.md); post only with approval.
