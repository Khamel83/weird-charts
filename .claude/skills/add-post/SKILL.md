---
name: add-post
description: Submit charts to Weird Charts from Reddit posts, X or Twitter status links, or direct image URLs. Use when asked to add or submit a chart. Accept one or more links in the same request.
---

# Submit a Weird Charts post

## Find the chart

- **Reddit post:** Open the post. Find the chart's original image from the post's media link or gallery, preferably a direct `i.redd.it` URL. Fetch the image and inspect it. Use the Reddit post as the citation and name the author when available. If a gallery has several unambiguous charts, include the charts the user requested. Ask which image to use only when the choice affects the submission.
- **Direct image:** Fetch and inspect it. Link to the original source page when you can identify it. Use the image URL as the citation if it is the only verified source.
- **X or Twitter status:** Extract the username and numeric status ID. Ignore any photo suffix or query string. Run `node scripts/cache_tweets.mjs <status-id>` and verify that it creates `data/tweets/<status-id>.json` and downloads the referenced files under `static/tweet-media/<status-id>/`. Include both in the submission. Inspect the downloaded chart.

Check the response body or image decoder to confirm that the media URL serves an image. If the URL serves HTML or the source is inaccessible, try the original post's media link. If the image still cannot be verified, identify the blocked source and ask for the image.

## Write the posts

Read the repository's contribution guide and follow its checkout rules. Fetch the official default branch before picking numbers. Search the posts for each source URL, post ID, or image URL to avoid duplicates. Use the next five-digit number after the highest post number. Give each source its own Markdown file under `content/posts/`.

Set the current date with its UTC offset. Use the owner's stated contributor name or the local Git user name for a fork. Use Andy in the canonical repository. Choose two or three short, lowercase tags that fit the chart. Tell the user the tags before you commit and apply any corrections they give.

Use this pattern for Reddit and direct images:

```markdown
---
date: <current timestamp with UTC offset>
contributor: "<contributor>"
tags:
- tag one
- tag two
---

{{< rawhtml >}}
  <img src="DIRECT_IMAGE_URL" alt="Brief description of what the chart shows.">
{{< /rawhtml >}}

[Source author or site](SOURCE_PAGE_URL)
```

For X or Twitter, use the same front matter followed by:

```markdown
{{< tweet-simple "STATUS_ID" >}}
<!-- {< tweet user="USERNAME" id="STATUS_ID" >}} -->
```

Keep the citation and any caption accurate. If a chart is satire, identify it as such or explain the joke.

## Submit and verify

1. Build with the Hugo version in the Pages workflow, when available. Check each generated post for the chart, credit, contributor, and tags. Confirm that the diff contains only the submitted posts and any required tweet cache files.
2. **Fork:** Commit to a short topic branch and push the branch to the fork. Open a pull request to the default branch of `almartin82/weird-charts`. Put the source links, tags, and verification result in the PR. If GitHub CLI cannot open the PR, report the blocker and give the fork compare link. The maintainer owns the merge.
3. **Canonical repository:** Use the canonical publish path only with a verified canonical remote and maintainer authority. Follow its checkout rules. Confirm the Pages deployment and check the published post.
4. Return the PR link and its verified state, or the live post link after publication. A fork submission is complete when GitHub shows the PR. Report publication only after you check the live page.

Use a short lowercase commit subject. Keep commit and PR text free of agent attribution.
