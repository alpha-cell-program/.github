# Contributing

These guidelines apply across the Alpha Cell organisation.

## Reporting a problem

Open an issue on the repository it concerns. Say what you ran, what you expected and
what happened, with the versions and the machine involved. For anything touching
measurement, include the numbers.

## Proposing a change

Fork, branch, open a pull request against `main`. Keep the pull request to one change.

Describe what the change does and how you know it works. "I ran it and it looked right"
is an acceptable answer when it is the true one, and far better than an unverified
claim that it is correct.

## What we care about in review

- **Say what is measured and what is assumed.** A number derived from data and a number
  somebody picked should not look alike in the code or the prose.
- **State what a thing cannot do.** Documentation that lists only capabilities sends the
  next person down dead ends.
- **Keep machine-specific assumptions visible.** Schedulers, queue names and filesystem
  paths differ across the machines this programme runs on.
- **Do not quietly widen scope.** A fix and a refactor are two pull requests.

## Data

Do not commit data, model weights or imaging volumes. Reference them by their canonical
location, with the version or date you used.

## Licensing

Content, documentation and data are CC BY 4.0. Code is licensed per repository; check
the `LICENSE` file. By contributing you agree your contribution is released under that
repository's licence.
