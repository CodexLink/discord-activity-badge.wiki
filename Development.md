## What it can do and what does it contain?

* Containerized with Docker and Cached with Buildx (in Github Actions)
* Contains Discord Client Handler
* Contains Custom Async Rewrite based on PyGithub
* It can run locally and Remote with Github Actions (ONLY)
* Python Code Annotated and Typed, Implemented under Async
* String Manipulation and Logic for Badge Construction
* Customizable Badge Output and others
* With Dependency Management, Poetry
* Utility functions that can be reusable, and etc.

### Rate Limits

As this script performs changes to the badge by static, we know that we might potentially abuse the API. We need to know some limitations and conclude the best minimum time update so that we won't get flagged.

As I further check some limitations from any of the APIs, here are the following restrictions upon request.

- 5000 Requests per hour (Github API).
- 50 Requests per Second (Discord API).

### Method

This method (describes the script) shows the very cheap way to bridge our Discord to Github. There are many other ways that can made this quite easier but I don't want to spend some money (if I have a money). Plus, this is a pet project with the practice of committing to the development + practice of design patterns and formality (even when I'm alone).

### Constraints

The following sub-topics pinpoints some things to consider before attempting to use this script.



> There are no rate-limitations declared in badgen.net so far. Will further investigate.ecause


Some activities won't be displayed properly due to encoding.

[![(Script) Discord Activity Badge](https://badgen.net/badge/Listening%20to/Spotify%2C%20%E3%83%86%E3%82%99%E3%83%AC%E5%8C%96%E7%8F%BE%E8%B1%A1100%25%20by%20LamazeP%20%7C%200%3A02%3A49%20of%200%3A05%3A24?color=61d800&labelColor=1db954&icon=discord)](https://github.com/CodexLink/CodexLink)

(Get picture when we document this, on the folder that we have in ShareX)
