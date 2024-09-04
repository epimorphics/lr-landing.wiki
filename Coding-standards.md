## Updating the code

This is a pretty standard, and quite small, Rails app.

Please keep the [changelog](CHANGELOG.md) up-to-date, and increment the
[`/app/lib/version.rb`](https://github.com/epimorphics/lr-landing/app/lib/version.rb)
identifier in line with semver principles.

### Running code linting

```sh
rubocop
```

Rubocop should always return no errors or warnings.

```sh
Inspecting 30 files
..............................

30 files inspected, no offenses detected
```

### Running integration tests

```sh
rails test
```

Tests should always return as passing:

```sh
Run options: --seed #####

# Running:
[...]

Finished in 1.050748s, 6.6619 runs/s, 8.5653 assertions/s.
7 runs, 9 assertions, 0 failures, 0 errors, 0 skips
```