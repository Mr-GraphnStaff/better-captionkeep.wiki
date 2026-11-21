# Better CaptionKeep 6.0.3 release status

Updated November 21, 2026. Chrome 6.0.3 was resubmitted on November 21 after the owner selected the approved icon file. The dashboard displayed Your extension was submitted for review and Pending review, with automatic publication after approval selected. Its approved DAF-TECH sphere and guided Microsoft 365/Intune launch description were saved, and stale permission explanations were corrected, including signed installer downloads and organization-owned Microsoft sign-in. Authentication handling is disclosed and the unsupported location-handling selection was removed to match the approved data table. Edge 6.0.3 was corrected and resubmitted on November 20; its In review state, saved launch description and DAF-TECH sphere were read back. These corrections did not change either frozen extension package. The last verified public Store package baseline is 6.0.0. Store approval, final public metadata/package parity and installed upgrades remain unverified. GitHub 6.0.3 and the signed Administrator Setup 6.0.3-r2 downloads are public; they are separate from Store approval.

## Current versions

| Component | Current version and status |
| --- | --- |
| Extension release | 6.0.3 — GitHub published; Chrome and Edge review state recorded above; Store approval and installed upgrade unverified |
| Signed Windows Administrator Setup | 6.0.3 — downloadable signed installer |
| Public Store baseline | Chrome and Edge publisher dashboards showed 6.0.0 live on November 20; no public 6.0.3 or installed upgrade is claimed |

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

Chrome 6.0.3 was resubmitted on November 21 after the owner selected the approved icon file. The dashboard displayed Your extension was submitted for review and Pending review, with automatic publication after approval selected. Its approved DAF-TECH sphere and guided Microsoft 365/Intune launch description were saved, and stale permission explanations were corrected, including signed installer downloads and organization-owned Microsoft sign-in. Authentication handling is disclosed and the unsupported location-handling selection was removed to match the approved data table. Edge 6.0.3 was corrected and resubmitted on November 20; its In review state, saved launch description and DAF-TECH sphere were read back. These corrections did not change either frozen extension package. The last verified public Store package baseline is 6.0.0. Store approval, final public metadata/package parity and installed upgrades remain unverified. GitHub 6.0.3 and the signed Administrator Setup 6.0.3-r2 downloads are public; they are separate from Store approval.

[GitHub 6.0.3](https://github.com/Mr-GraphnStaff/better-captionkeep/releases/tag/v6.0.3) contains the verified release files. Listing corrections do not change the frozen extension packages. Store approval, final public listing parity and installed upgrade remain separate acceptance outcomes. Tracking: [GitHub #240](https://github.com/Mr-GraphnStaff/better-captionkeep/issues/240), linked to Azure Bug 409.
