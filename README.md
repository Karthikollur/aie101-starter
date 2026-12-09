# AIE-101 starter

Tests and fixtures for the AIE-101 problem sets, one folder per problem, laid out like your own
`aie101-<your-name>` repository.

For each problem, copy its `tests/` folder (and `fixtures/` or `docs/` when there is one) into the same
folder of your repository, then run this from that folder:

    python -m pytest tests/ -v

traces (Week 8), Project A, Project B and the capstone have no tests here: your mentor checks them
against the handbook.

## Work in the browser instead

If you can't install Python on your computer, use GitHub Codespaces: VS Code and a terminal in your
browser, free up to a monthly limit on a personal GitHub account.

1. Copy this repository's `.devcontainer/` folder into the root of your repository, then push it.
2. On your repository's GitHub page, choose **Code**, then **Codespaces**, then **Create codespace on
   main**. The first start takes a few minutes: it sets up Python 3.12 and pytest.
3. Run the tests in the codespace's terminal, as above.

A codespace has no GPU, so install PyTorch's CPU build there; the default one adds several GB of GPU
libraries:

    pip install torch --index-url https://download.pytorch.org/whl/cpu

A codespace stops itself after 30 minutes without use. Delete the ones you no longer need at
https://github.com/codespaces: a stopped codespace still uses your free storage.
