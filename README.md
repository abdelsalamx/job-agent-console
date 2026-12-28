# job-agent-console

Static admin console shell for the private repo [abdelsalamx/job-agent](https://github.com/abdelsalamx/job-agent).

Open **https://abdelsalamx.github.io/job-agent-console/** and paste a fine-grained GitHub token
(repo `abdelsalamx/job-agent`, permissions: Contents read + Actions read/write).

This repository holds no job data, no tokens and no personal information — the page
reads the private `state` branch through the GitHub API with the token you paste in
the browser, and every button dispatches the `admin.yml` workflow on the private repo.
