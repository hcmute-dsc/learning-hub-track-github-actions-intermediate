## Ôn lại

- Track [GitHub Actions cơ bản](https://learn.hcmute-dsc.io.vn/tracks/github-actions-basics): workflow, CI, ruleset, Pages, biến, secrets, environment. Track này xây tiếp trên đó.
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) và [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts): tra cứu mọi khóa và biểu thức, kể cả `matrix`, `hashFiles`, `always()`.

## Theo chương

- [Chương 1](../modules/01-matrix-cache/lessons/01-matrix.md): [Running variations of jobs (matrix)](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations); [Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching); [Storing workflow data as artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data); [actions/cache](https://github.com/actions/cache), [actions/upload-artifact](https://github.com/actions/upload-artifact), [actions/download-artifact](https://github.com/actions/download-artifact).
- [Chương 2](../modules/02-reuse/lessons/01-reusable-workflow.md): [Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows); [Creating a composite action](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action); [Keeping your actions up to date with Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot).
- [Chương 3](../modules/03-workflow-security/lessons/01-permissions-token.md): [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) (permissions, secret, script injection, ghim SHA); [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token); [Script injections](https://docs.github.com/en/actions/concepts/security/script-injections).

## Công cụ

- [actionlint](https://github.com/rhysd/actionlint): kiểm tra file workflow trên máy, bắt cả một số lỗi bảo mật.
- [zizmor](https://github.com/zizmorcore/zizmor): công cụ quét lỗi bảo mật chuyên cho GitHub Actions, cho ai muốn đi sâu hơn [chương 3](../modules/03-workflow-security/lessons/01-permissions-token.md).

## Đọc thêm về bảo mật

- [GitHub Advisory GHSA-mrrh-fwg8-r2c3](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3): vụ `tj-actions/changed-files` năm 2025 nhắc ở [chương 2](../modules/02-reuse/lessons/03-marketplace-safely.md).
- [Keeping your GitHub Actions and workflows secure: Preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/) của GitHub Security Lab ([chương 3](../modules/03-workflow-security/lessons/02-fork-pull-requests.md)).

## Học tiếp

- [Docker: phát hành image](/tracks/docker-release): ghim digest, build nhiều nền tảng, đẩy image lên GHCR.
