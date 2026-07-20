# Hula platform integration record — Privacy site

## Role

This repository is the public privacy-policy surface for Hula. It is not an
application runtime, source repository, or knowledge index.

## Boundary with the Hula platform

- The central architecture and data classification are controlled in
  `CommonWisdomAI/Hula`.
- A production change to data collection, retention, third-party processing,
  or user rights requires a corresponding approved privacy-policy update here.
- Policy updates must be reviewed for the specific rollout they describe; a
  future curated knowledge integration must not launch publicly before its
  applicable privacy disclosure is approved.

## Publication rule

This public repository contains only approved public policy text and assets.
Never add user conversations, personal information, credentials, internal
source-review records, or private operational details.

## Release coordination

Link the policy version and publication date in the Hula Platform work item for
any user-visible data-practice change. Retain a rollback path to the prior
published policy version when a release is delayed or cancelled.
