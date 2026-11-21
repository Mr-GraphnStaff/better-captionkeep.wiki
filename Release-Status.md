# Better CaptionKeep 6.0.3 release status

Updated November 20, 2026. **6.0.3 is published on GitHub. Microsoft accepted the Edge update for certification; the Chrome draft is uploaded but its review submission requires a dashboard metadata correction.** Store review and public availability must be confirmed separately; this page does not claim either is complete.

## Current versions

| Component | Current version and status |
| --- | --- |
| Extension release | 6.0.3 — GitHub published; Edge certification accepted; Chrome uploaded, submission blocked by metadata |
| Signed Windows Administrator Setup | 6.0.3 — downloadable signed installer |
| Public Store baseline | Chrome API confirmed published 6.0.0 on November 20; 6.0.3 Store availability is not confirmed |

<!-- captionkeep-6.0.3-status:start -->
> **6.0.3 delivery status:** 6.0.3 is candidate on `master`. Candidate frozen: yes.
> Live provider certification outstanding: chrome, edge, brave, firefox, opera.
> Open release gates: fullScopeAcceptance, accessibilityAndFailureUat, unchangedWindow, storeApproval, publicParity, installedUpgrade. Azure Boards epic: **#395**.
> Owner publication exception: David Farris; accepted unfinished gates: fullScopeAcceptance, accessibilityAndFailureUat, unchangedWindow; live certifications: chrome, edge, brave, firefox, opera. These checks remain unpassed.
> This development record does not change prior publication records or inherit prior owner exceptions.
<!-- captionkeep-6.0.3-status:end -->

## Guided Microsoft 365 setup. Deploy Better CaptionKeep with Intune.

Open **All Settings → Microsoft 365 → Open administrator setup**. If prompted to install, download and run the signed Windows installer once, then return to the extension. Downloading alone does not install or launch it. Sign in as an authorized administrator, choose Edge or Chrome and a pilot group, review proposed changes, then approve. Verify the pilot before expanding. Microsoft licensing and administrator authority apply; local caption capture does not require setup.

The QA identity omission and forbidden-host download loop are corrected in the r2 connector/source; installed launch acceptance and release promotion are tracked in [issue #221](https://github.com/Mr-GraphnStaff/better-captionkeep/issues/221). Production-ID end-to-end setup remains unverified. The owner directed publication with these gaps and incomplete acceptance recorded, not passed.

Use the [6.0.3 machine record](https://github.com/Mr-GraphnStaff/better-captionkeep/blob/master/docs/release-state/6.0.3.json), [release notes](https://github.com/Mr-GraphnStaff/better-captionkeep/blob/master/docs/RELEASE-6.0.3.md), and [publication decision](https://github.com/Mr-GraphnStaff/better-captionkeep/blob/master/docs/release-state/6.0.3-team-release-review-2026-11-20.md).

## Historical versions

6.0.1 and 6.0.2 were unpublished development labels, superseded by 6.0.3. [6.0.0](https://github.com/Mr-GraphnStaff/better-captionkeep/blob/master/docs/RELEASE-6.0.md) and [5.4](https://github.com/Mr-GraphnStaff/better-captionkeep/blob/master/docs/RELEASE-5.4.md) remain historical records, not current release instructions.

<details>
<summary>Historical 6.0.0 release record — superseded by 6.0.3 above</summary>

This retained October 24 record is historical; its pending states are not the current release status.

<!-- captionkeep-6.0-status:start -->
> **6.0 delivery status:** 6.0.0 is candidate on `master`. Candidate frozen: yes.
> Live provider certification outstanding: chrome, edge, brave, firefox, opera.
> Open release gates: fullScopeAcceptance, accessibilityAndFailureUat, unchangedWindow, storeApproval, publicParity, installedUpgrade. Azure Boards epic: **#335**.
> Owner publication exception: David Farris; accepted unfinished gates: fullScopeAcceptance, accessibilityAndFailureUat, unchangedWindow; live certifications: chrome, edge, brave, firefox, opera. These checks remain unpassed.
> This status does not change historical 5.4 publication records.
<!-- captionkeep-6.0-status:end -->

</details>

## November 20 distribution receipts

[GitHub 6.0.3](https://github.com/Mr-GraphnStaff/better-captionkeep/releases/tag/v6.0.3) contains the verified release files. Microsoft accepted the exact Edge package for certification. Google accepted the Chrome draft upload but rejected review submission with INVALID_ITEM_METADATA and directed correction in its Developer Dashboard; the missing field is not yet identified. No public 6.0.3 Store availability or installed upgrade is claimed. Revised storefront descriptions have not yet been saved in the publisher dashboards. The reviewed setup guide and release copy are published here and in the repository.
