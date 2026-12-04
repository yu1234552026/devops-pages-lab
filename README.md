# Hi, I'm yu1234552026

DevOps · GitHub Pages · Continuous delivery

This site turns my GitHub activity into a published page. Every release is built with Jekyll and checked before deployment.

## Recent activity
<!--START_SECTION:activity-->
1. 📝 Committed to feat/sqlite-persistence in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/commit/16ea2826d37a1abedc91f5ab500b542e0e671e1e)
2. 🎉 Created a new branch feat/sqlite-persistence in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/tree/feat/sqlite-persistence)
3. 🗣 Commented on a review of PR #23 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/pull/23#pullrequestreviewcomment-4779201605)
4. 📝 Committed to feat/sqlite-persistence in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/commit/7e946fdb8cda5afdd8eb934e71d27830b5a6bac9)
5. 🔎 Created PR #26 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/pull/26#pullrequestreview-6163262653)
6. 🗣 Commented on PR #23 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/issues/23#issuecomment-7365963033)
7. 🔎 Created PR #21 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/pull/21#pullrequestreview-6163064746)
8. 🗣 Commented on PR #23 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/issues/23#issuecomment-7366022205)
9. ❌ Closed issue #22 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/issues/22)
10. 🔀 Merged PR #23 in [hambur0427/a10-leakguard](https://github.com/hambur0427/a10-leakguard/pull/23)
<!--END_SECTION:activity-->

## Release safety

The pipeline builds the site, validates the README markers and generated HTML, and checks local links. Deployment depends on a successful validation job. A broken local link is used to demonstrate that the gate blocks an unsafe release.

## Project links

- [Source repository](https://github.com/yu1234552026/devops-pages-lab)
- [Workflow runs](https://github.com/yu1234552026/devops-pages-lab/actions)
- [Release safety notes](release-safety.html)

## Reproduce the demonstration

Run **Build, validate and deploy** manually with `demonstrate_failure` enabled. The build adds a link to a nonexistent local page. Validation must fail and deployment must be skipped. Run again with the option disabled to deploy a valid build. The demonstration never commits a broken link to the source.
