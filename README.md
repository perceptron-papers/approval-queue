# Approval queue

An approval queue: team members submit requests, approvers decide them with a comment, every decision leaves an audit trail, and API consumers hold scopes so only keys with the approvals.decide scope can decide.

The code behind the Perceptron Papers paper [Approval queue](https://perceptronpapers.com/posts/approval-queue), published here automatically when an editor approved the submission. What is in this repo is the validated tree from the submitted archive, not the raw archive: the exact files the desk's validation extracted, scanned and hashed.

- Article: https://perceptronpapers.com/posts/approval-queue
- Runs on: floo
- Perceptron submission 3e7e85e6-da16-48e7-a6d7-2651c8823bf1 (marker line: repo publishing checks for it, do not remove)

## Validation

Archive approval-queue.zip, sha256 b02146df3e880cdc..., validated 2026-12-07T07:27:41.165Z. 56 files in the validated tree.

- extract: passed. 56 files extracted under the size and path guards; 0 entries excluded.
- secret scan: passed. No known secret patterns or secret-bearing filenames in the extracted files.
- structure: passed. package.json found (approval-queue-template); scripts: build, db:generate, db:migrate, dev, seed, start, test.
- build smoke: skipped. Submitted code is never executed in the web service. Install, build and run checks belong to a sandbox runner, which is not wired in yet.

## Run it

This is a Node project. Install its dependencies, then use its declared scripts: `npm run build`, `npm run db:generate`, `npm run db:migrate`, `npm run dev`, `npm run seed`, `npm run start`, `npm run test`.
