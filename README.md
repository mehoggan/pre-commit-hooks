# pre-commit-hooks
<br>
A place to store pre-commit hooks for git using the [pre-commit](https://pre-commit.com/) utility.

| hook | purpose | usage |
|---|---|---|
| clang-format | Formats C/C++ code with clang-format 21.1.6 and the project's `.clang-format`. If a file changes, the commit fails so you can review and re-stage it.| <pre>repos:<br>  - repo: https://github.com/mehoggan/pre-commit-hooks<br>    rev: v2.0.0<br>    hooks:<br>      - id: clang-format</pre>Then run <code>pre-commit install</code>|


## Development

Test a change without tagging:
```
pre-commit try-repo . clang-format --all-files`
```


### Release

1. Merge to `main`, then tag a new version (never move existing tags)
