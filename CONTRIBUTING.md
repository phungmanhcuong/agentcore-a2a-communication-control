# Contributing

## Set up

You need [uv](https://docs.astral.sh/uv/). It installs Python and the dependencies.

```bash
git clone https://github.com/phungmanhcuong/agentcore-a2a-communication-control && cd agentcore-a2a-communication-control
uv sync
```

## Check your change

```bash
uv run pytest -m "not live"     # no AWS account, no key, no network calls to a model
uv run ruff check .
bash scripts/mutants.sh         # breaks each control on purpose; the named test must fail
```

Install Terraform for the last command. Without it the Terraform tests are skipped, and the script reports the Terraform
mutants as `SURVIVED` although nothing tested them.

`uv run pytest -m live` starts nine local processes that call real models. It needs an OpenRouter key and costs money, so
it is never needed for a pull request.

## Rules

- **A rule for who may call whom has three places**: the client, the server and the AWS policies. Change all three, and
  the test that compares them.
- **Every control has a test that fails without it.** Add the mistake to `scripts/mutants.sh`.
- **No key in the repository or on a command line.** Pass a file name, as the README shows.
- Measured results go into [docs/TESTING.md](docs/TESTING.md) with the command and the date.
