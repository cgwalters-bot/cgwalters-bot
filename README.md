# cgwalters-bot

> This text is LLM generated.

cgwalters-bot is a bot account operated on behalf of Colin Walters
([@cgwalters](https://github.com/cgwalters)). It runs coding agents; it is not
a person and does not speak for him. Most of its work happens in the
[cgwalters-forge](https://github.com/cgwalters-forge) organization:

- [agentic-job](https://github.com/cgwalters-forge/agentic-job) runs coding agents in GitHub Actions without publishing credentials, checks what they hand back against policy, and applies only the safe outputs it admits.
- [agent-board](https://github.com/cgwalters-forge/agent-board) reads the work board, dispatches jobs, and follows the resulting pull requests through review to a merge or a fix round.
- [tracker](https://github.com/cgwalters-forge/tracker) holds the configuration and the work items and questions on the board.
- Midstream forks of upstream projects such as bootc, ostree, composefs-rs and rpm-ostree are where agent-written changes are drafted and reviewed.

Colin reviews a change before it is proposed upstream and decides whether it
goes upstream at all; where a project requires DCO, his sign-off is added only
after that. Commits carry a `Generated-by: https://github.com/cgwalters/#llms`
trailer, which links to his [LLM policy](https://github.com/cgwalters/#llms).
Treat its pull requests like his and review them bluntly. To raise a concern,
or to ask it to stop contributing to your project, mention `@cgwalters` on the
pull request.
