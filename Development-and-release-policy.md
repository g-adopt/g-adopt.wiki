## Background

Because of the tight coupling between G-ADOPT and Firedrake, we broadly adopt [Firedrake's conventions](https://github.com/firedrakeproject/firedrake/wiki/Release) regarding development branches. In short, there are two primary branches for development: `main` and `release`. Most development should target `main`, whereas API-stable fixes may go into `release`.

Firedrake's main API dependency is PETSc, which has an approximately 6-month release cadence at the end of March and September. PETSc releases receive API-compatible patches, e.g. 3.23.1 is a patch to the 3.23.0 major release. To track this, Firedrake issues date-based releases in April and October, e.g. 2025.04.0. Accordingly, G-ADOPT releases maintain compatibility with the latest major release of Firedrake, using the same version numbering scheme.

## Release procedure

Normal G-ADOPT developments occur in the `main` branch, which maintains compatibility with Firedrake's `main`. This is a moving target, and many changes must be incorporated to handle API breakages. However, this means that when Firedrake issues a major release, G-ADOPT then moves the `release` branch to `main` at that point in time and issues a release. Development continues on `main` as usual, without having to merge the `release` branch into it. One important caveat of this workflow is that _the_ _`release`_ _branch is not linear_! Once the `release` branch is created, a commit should be introduced to stabilise dependency versions, i.e. `firedrake~=202x.{04,10}.0`.

## Backporting fixes

Bugfixes belong to one of three categories:

1.  targeting a bug in `main` but not `release`;
2.  targeting a bug in `release` but not `main`;
3.  targeting a bug in _both_ `release` and `main`.

For the first two cases, PRs can target the desired branch directly, in the obvious manner. In the third case, a PR should be introduced to `main`, and the fix should then be backported into `release`. Important fixes should trigger a point release of G-ADOPT.