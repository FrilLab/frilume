# Third-party notices and provenance

## Tistory Book Club skin

Frilume is a modified Tistory skin, not a wholly original implementation.

- Upstream: [Book Club](https://www.tistory.com/skin/BookClub)
- Author as identified by the official skin listing: TISTORY.
- Published license: MIT License (see [official skin listing](https://www.tistory.com/skin/BookClub) and [MIT license text](https://opensource.org/license/mit)).
- Evidence: the initial Frilume commit ([4374acc](https://github.com/FrilLab/frilume/commit/4374accc77ead2640c4a376a1d1c8303d491d221)) already contains the Book Club-style promotion variables, main-slider and sidebar/list-type structure. The original Book Club slider structure is also documented in [this independent reference](https://netware.tistory.com/216?category=917103). The identification is based on these code markers, not a byte-for-byte comparison with an original skin archive.

FrilLab licenses its original contributions under MIT and retains upstream attribution in [LICENSE](LICENSE). This does not transfer ownership of upstream code or grant rights to unrelated assets. The original archive, version and exact original copyright notice were not present in repository history reviewed on 2026-11-30. The upstream attribution uses the author name published by the official listing without guessing a copyright year. Before releasing a standalone skin archive, compare against the original exported Book Club package, restore any additional copyright/license notices verbatim, and resolve any separately sourced additions.

## External resources

The skin references resources not distributed as files in this repository:

- Tistory-hosted jQuery 1.12.4: [jQuery license](https://jquery.org/license/) (MIT); original jQuery copyright and license must accompany any future vendored copy.
- Tistory platform scripts, editor SVGs, thumbnail service, and sprite/icon references: their respective rights holders and terms apply. No independent redistribution permission for those assets was established by this review.
- Facebook SDK and X widgets: externally loaded services subject to their own terms; not relicensed by FrilLab.
- User-provided logos, photographs, post contents and external images: remain subject to their respective rights.
- `images/script.js` and `images/ico_package*.png` are referenced but not tracked here. Local test substitutes are not upstream asset distributions.

The npm development dependencies and their transitive dependencies retain their respective licenses. The repository does not vendor node_modules. Review the license notices for any future bundled distribution.

## Redistribution

Keep the MIT copyright and permission notices with copies or substantial portions of the MIT-licensed code. When copying the HTML or CSS separately into a blog or distributing a package, retain the applicable notices with those copies. Do not add unverified images, fonts, scripts or other assets to a release. This notice records evidence and limitations; it is not a clearance of unidentified third-party material or a claim of Tistory endorsement.
