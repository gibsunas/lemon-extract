# The plan — not shipped

This is the larger direction for `@lemon/extract`. It is a design note, not a
description of the published package and not a claim about the current source
checkout.

The published npm package is `@lemon/extract@0.2.11` (2021-10-01). It reports
`tsconfig` naming conventions and included-file counts. It does not scan
deployments, enforce dependency versions, create branches or open pull requests.
Those capabilities are not part of the published package or the documented
read-only source surface, and are not claimed as working here.

## The proposed tool

Build a self-configuring tool that prioritises safe changes across one or more
repositories, to make uniform code deploy faster.

### Dependency version floors

A project maintainer should be able to say that all projects must use a version
of a dependency no older than the last known security release.

- The tool should scan and identify projects using an older version.
- It should be able to create a pull request containing `package.json` /
  `package-lock.json` changes for every project in violation of the version floor.

### Deployment scans

A project maintainer should be able to request a scan of a deployment.

- The tool would need to know where the project is deployed (possibly through
  server boot announcements).
- It would need to know where the deployed code came from.
- It would need to relate that deployment to the changes in the repositories.

## Status

Not implemented. Not published. Do not cite this file as evidence that the
published CLI performs any of it.
