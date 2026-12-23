# MouthCare intraoral photograph benchmark: protocol deposit

This repository is a **dated public deposit**. It holds the evaluation protocol of the MouthCare benchmark on intraoral photographs and the registry of what was frozen, both deposited **before any measurement on the hidden test set**.

| File | Content |
|---|---|
| `PROTOCOL_v1.0.md` | The protocol: tasks, reference standard, metrics, statistics, comparisons, governance of the hidden test, limits. |
| `FROZEN_ENTRIES.md` | Hashes of the model weights, of the settings and of the predictions computed on the hidden test, and the hash of the list of the 200 patients drawn for independent annotation. |
| `SHA256SUMS` | SHA-256 of the two files above. |

## What this deposit establishes

- The rules of the evaluation were written and made public before the hidden test was scored.
- The predictions of the entries registered at this date were computed and hashed before any human annotation of the hidden test existed.
- The 200 patients to be annotated independently by two external dentists were drawn before that annotation started.

The date that counts is the date of the commit of this deposit, as recorded by the hosting platform.

## What this deposit does not contain

- No photograph, no annotation, no patient list, no prediction and no result.
- Not the scoring code, which is published with the results.
- Not the annotation guidelines nor the rubric of the report task, which are still drafts. They are deposited by amendment before the step that uses them.

## Changes

The protocol is not edited in place. Any change is an amendment: a new dated file in this repository, stating what changes, why, and whether it was decided before or after the data it concerns were seen (protocol, section 14).

## Verify

```
shasum -a 256 -c SHA256SUMS
```

## Contact

contact@mouthcare.fr
