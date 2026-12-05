# Release publication policy

## Public content

Publish only deliberately selected release documentation, tested application packages, complete matching source archives, required license/notices and package checksums. Do not upload a working directory recursively.

The public Git history, commit messages, tags, release titles, release notes, issues, asset names and package contents must not identify private troubleshooting documents or their contents. Exclude original documents, derived geometry/images, screenshots, customer/project names, document filenames, page excerpts, addresses, private paths, internal incident records, credentials, signed access URLs and private download links.

Independently authored synthetic test fixtures may be included in matching source when needed to reproduce tests. They must not be derived from confidential documents. Public third-party fixtures require an appropriate redistribution basis and notices.

## Notes

Write notes manually from verified error categories and tested behavior. Do not generate them from internal logs, support conversations or unreviewed development history.

Suitable examples:

- Fixed a PDF-opening failure involving supported compressed JPEG streams.
- Increased the supported CAD preview capacity within existing resource safeguards.
- Improved dimension placement at high zoom.

Do not describe the document, customer, project or drawing that motivated a fix. Remove identifiers from quoted error messages; retain only the generic error text when useful. Do not imply that one supported test class proves all PDFs or CAD drawings now open.

## Acceptance and integrity

1. Require the applicable functional, safety and independent-review gates for the exact candidate.
2. Audit both runtime and complete corresponding source for private content before either is uploaded, including draft-release assets.
3. Preserve the exact tested bytes; publish matching source, license/notices and checksums alongside the runtime. GitHub's automatic repository source snapshots are not the complete application source in this distribution-only repository.
4. Verify the remote repository/release metadata and download every published asset to confirm its full checksum. Check anonymous access separately from authenticated upload.
5. Distinguish pre-release testing, native target acceptance and stable release status. Disclose relevant untested boundaries without private examples.
6. Keep portable and installer readiness separate. Never publish a failed installer merely because the portable application passed.
7. Never overwrite an already published asset with different bytes under the same version. Issue a new version and preserve earlier release identity unless a privacy/security incident requires a specifically scoped response.

GitHub hosting does not enable an in-app updater, authorize new paid services, or waive existing review, privacy or native-acceptance requirements.
