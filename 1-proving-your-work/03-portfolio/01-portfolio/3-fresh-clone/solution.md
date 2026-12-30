Typical findings, and fixes:

| What happened | Fix |
|---|---|
| `docker compose up` failed: port 5432 was already in use by a local PostgreSQL | Map to an unusual host port (`55432:5432`), or say in the README how to change it |
| The API started before PostgreSQL was ready and exited | Add a healthcheck to the database service and `depends_on: condition: service_healthy` |
| `submit.sh` needed `jq`, which wasn't installed | Remove the dependency, or list it under prerequisites |
| The build downloaded dependencies for several minutes with no warning | Say "the first build takes a few minutes" in the quick start |
| The README said Java 21; the `pom.xml` needs 25 | Make them agree, and check the README in CI if you can |
| An environment variable was set in your shell profile, not in the repository | Add `.env.example` and load it in Compose |

Most of these are invisible from your own machine because your machine already has what's missing. That's why the test needs a clean environment, and why a colleague's run, with you silently watching, is even better.
