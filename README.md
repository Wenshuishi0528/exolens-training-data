# ExoLens optional training data

This repository hosts the optional, checksum-verified Kepler DR25 research
cache used by ExoLens. The normal ExoLens catalog search, habitable-zone
estimate, and transit-screening interface run without these files. Download the
release only to retrain the bounded signal models or reproduce that experiment.

## Current release

`kepler-dr25-real-signal-sample-v1` contains 256 public Kepler DR25 Data
Validation time-series products selected by a frozen 256-host manifest. The
installed files total 5,124,993,024 bytes. Four release assets keep every file
below GitHub's 2 GiB release-asset limit. The accompanying
`optional_training_data_v1.json` records each archive and extracted member's
byte count and SHA-256.

The release retains the original per-product MAST download manifests, source
URIs, retrieval timestamps, ETags, byte counts, and content hashes. ExoLens
downloads the parts only after a user selects the optional action, checks free
space, verifies the pinned release manifest, validates every asset and member,
and then installs the files in its ignored local research cache.

## Source and acknowledgement

The products came from the Mikulski Archive for Space Telescopes (MAST) and
have `dataRights=PUBLIC`. They correspond to the final Kepler DR25 products
served by MAST. This repository does not assign a new license to upstream
mission files.

Publications using these data should include the current MAST and Kepler
acknowledgements. See the
[MAST data-use guidance](https://archive.stsci.edu/publishing/doi) and the
[Kepler archive documentation](https://archive.stsci.edu/missions-and-data/kepler/documents).

The canonical upstream archive remains MAST. This GitHub release is a
versioned convenience mirror for the exact ExoLens sample.
