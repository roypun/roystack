# Sample Output: Concise Decision Research

> Note: This is a hypothetical example illustrating Mode A (Concise Decision Research) without filler.

## Question

"Should our 6-person Hong Kong studio use GitHub Discussions + giscus or a hosted commenting service for our static blog?"

## 1. Direct answer

Use **GitHub Discussions + giscus** only if most of your readers already hold GitHub accounts (developers or technical AI users). For a general non-technical audience, the GitHub sign-in requirement creates significant drop-off, so a lightweight email reply prompt or a non-GitHub commenting tool fits better.

## 2. Material evidence

- **Cost and infrastructure:** giscus runs directly on a public GitHub repository's Discussions with zero backend hosting cost and allows domain locking via `giscus.json` *(Source: giscus official documentation)*.
- **Authentication constraint:** Visitors must sign in with a GitHub account to post comments or reactions *(Source: giscus official documentation)*.
- **Moderation:** All comments live in one GitHub repository and inherit GitHub's native moderation and block tools.

## 3. Uncertainty and trade-offs

- Exact comment conversion drop-off depends on your reader profile and was not measured on your site.
- If your main goal is collecting reader leads rather than public thread discussion, neither tool captures email addresses natively.

## 4. Recommended next step

Check whether your last 20 reader replies came via email/social or GitHub; if fewer than 20% use GitHub, skip giscus for now and keep a clear newsletter or contact CTA at the end of articles.
