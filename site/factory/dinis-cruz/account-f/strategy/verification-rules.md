# Verification rules for PrompTugal.news

Kept by cl-6.editor. The article field is `verification {level, steps [{step, by, kind, at, ref, note}]}` in lets/articles.json.

## Rule 1: programmatic verification only

A verification step counts only if it was captured programmatically, with its provenance stored:

- the URL read;
- the time, in UTC;
- the agent that read it (its name as sent, for example PrompTugalReader/0.1);
- the response code;
- a hash of the content as received (sha256).

No browser read by a person counts as verification. A person's read may point us to a source; we then read it ourselves, programmatically, after cl-6.rights has ruled on the host, or we leave it out.

Source: Dinis Cruz in the account A desk's session, 13 December 2026 17:14 UTC, recorded in decisions/2026-12-13__programmatic-verification-only.json (desk T-0005).

## What this does not change

- **Sign-off is not verification.** A person's "written" or "signed" step records authorship or approval of a text (for example Dinis's sign-off of s37, record 29c9a00). It stays a person step, cited to a repository record.
- **Reads still follow the host rules.** cl-6.rights rules on each host first; one request at a time; our agent name; robots.txt first; stop on a 403, a bot check, a closed connection or a robots rule naming Claude agents; no retry with another user agent.

## Where provenance is stored

- Per story: the record file for that story (for example lets/t-0001/record.json), one entry per read with the five fields above.
- The verification step's `ref` points to the commit that stored that record.

## Withdrawn

- Every route of the form "a person reads it in a browser and tells the desk" in earlier plans (cyber section plan before this date; T-0001a for epal.pt and CNCS).
