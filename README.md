<h1 align="center">Poly-CULE</h1>

<p align="center">
  <b>Poly</b>-centroid <b>U</b>nmarked <b>L</b>ocalization and <b>E</b>stimation of pose<br>
  <i>Multi-animal 3D tracking and pose estimation for groups of unmarked animals</i>
</p>

<p align="center">
  <img alt="status: in development" src="https://img.shields.io/badge/status-in%20active%20development-orange">
  <img alt="release: pre-release" src="https://img.shields.io/badge/release-not%20yet%20public-lightgrey">
  <img alt="python" src="https://img.shields.io/badge/python-3.8-blue">
  <img alt="pytorch" src="https://img.shields.io/badge/PyTorch-GPU-ee4c2c">
</p>

<!-- MEDIA: both files are GitHub attachments, not committed to git. To get their URLs: in the PUBLIC
     Poly-CULE-preview repo, open a new issue, drag poly-cule_tracking_teaser.gif and
     poly-cule_tracking_example_30s.mp4 into the comment box, copy the two https://github.com/user-attachments/...
     URLs it inserts, then close the tab without submitting. Use the same URLs in both repos' READMEs
     (attachments uploaded in a private repo need sign-in to view). -->
<p align="center">
  <img src="TEASER_GIF_URL" alt="Ten guppies tracked in 3D: camera view with projected skeletons beside the reconstructed 3D poses" width="100%">
</p>

<p align="center"><sub>Ten unmarked guppies tracked in 3D (real time). Left: one of three synchronized
cameras with each animal's predicted skeleton projected into the view. Right: the reconstructed 3D poses.
Each colour is one animal's identity. Development model, September 2026.</sub></p>

<details>
<summary><b>▶ Full 30-second clip</b></summary>

FULL_VIDEO_URL

</details>

---

> **Status:** Poly-CULE is under active development and is not yet publicly released. This page is a preview.
> The source code lives in a private repository,
> [**github.com/GuppyTrack/Poly-CULE**](https://github.com/GuppyTrack/Poly-CULE), and will open with the
> first public release. That link shows GitHub's 404 page unless you have been granted access;
> **access for reviewers is available on request**. The code runs end to end on our own recordings.
> A manuscript describing the method is in preparation.

## What it does

Social behaviour in groups depends on knowing, in every frame, **where** each animal is, **who** it is, and
**what** its body is doing. Existing 3D pose tools largely handle pairs of animals, or groups whose
members carry tags or dye marks. Poly-CULE is a multi-camera pipeline that tracks the full 3D posture
of every animal in a group **without marking them**. Annotation never requires telling animals apart.

It builds on [DANNCE](https://github.com/spoonsso/dannce) and [s-DANNCE](https://github.com/tqxli/sdannce),
and replaces the parts of that workflow that depended on identifying animals by eye or by marks.

<p align="center">
  <img src="assets/poly-cule_pipeline.png" alt="Poly-CULE pipeline: synced cameras feed three stages. 1 Where &amp; When: find each animal in every view with one network, combine views into one 3D point per animal, giving 3D tracks with gaps. 2 Who: a tracklet knitter links gaps by 3D motion, an appearance model learns each animal's look, or idtracker.ai; only flagged events go to human review. 3 What: a 3D CNN finds keypoints for each animal in its own volume, and a socially-aware graph network refines all animals together, giving 3D pose plus identity for every animal in every frame." width="100%">
</p>
<p align="center"><sub>The Poly-CULE pipeline. Guppy artwork by Jacelyn Shu.</sub></p>

## Pipeline

**1 · Where & When: identity-free 3D detection**
- One centre-of-mass network finds every animal in every camera view. It has a single output channel, so
  its labels carry no identities.
- Detections are matched across views jointly (an integer-program assignment), not pair by pair. Animals
  missing from one view are still placed in 3D from the others.
- Works with **2 or more cameras**, hardware-triggered or synchronized from per-camera timing files.

**2 · Who: three interchangeable identity pathways**
- **Tracklet knitter:** links 3D track fragments across brief gaps from motion alone, scaled to body
  length and frame rate. Links it is unsure about are flagged.
- **Appearance model** *(experimental)*: a contrastive network trained on multi-view crops learns each
  animal's look. Cameras are chosen from the recording itself.
- **idtracker.ai integration:** aligns 2D identities from one camera to the 3D tracks.

**3 · What: socially-aware 3D pose for groups**
- Each animal's pose is estimated from a multi-camera volume centred on it (as in DANNCE).
- A graph network then refines all animals in a frame together. It is extended for groups larger than two
  with candidate heatmap peaks, per-camera support, group-relative position and distance-weighted attention
  between animals.
- A cross-instance attribution loss penalises body parts placed on the wrong animal. Shape priors learned
  from the labels favour realistic whole-body poses.
- Pose labels can cover any subset of the animals in a frame.

## Built for usability

| Feature | What it does |
|---|---|
| **Tracking validation GUI** | A review app that lists the events the identity tools flagged. For each one it shows one or two camera views with projected tracks, fading trails, an ID timeline and keyboard navigation. Fixes (swaps, reassignments, drops) are saved to a new reviewed ID file with an audit log, and the input is never overwritten. People check only the uncertain moments, not whole videos. |
| **Human-in-the-loop labelling** | The model proposes frames worth labelling from its own predictions: confidently wrong poses, cross-animal "chimeras" and implausible shapes. MATLAB helpers seed each labelling round in Label3D and export it straight into training. |
| **Camera calibration from video** *(in progress)* | An in-repo calibration command builds a multi-camera calibration from ChArUco board videos and checks each bundle-adjustment solution for scale and mirror errors. |
| **Consistent 3D coordinates** | A tool re-expresses any calibration in one canonical world frame, so recordings, labels and predictions share axes. Predictions refuse to mix frames. |
| **Flexible rigs** | Cameras are selected by name, so a model can train on a subset of a rig's cameras. Training caches are tagged by camera set and verified at load. |
| **Debugging & visualization** | 2D/3D prediction renders with zoom-on-animal and COM overlays, plus dumps of augmented training batches. Also: provenance records for every training cache, loss plots, and evaluation scripts for detection accuracy and cross-animal "chimera" errors. |
| **Speed** | GPU peak finding, threaded video decoding and prefetching for COM and pose prediction. Appearance crops are streamed and embedded on the GPU, without writing image stacks to disk. |

## Availability

The full source code, documentation and configuration files are in the private repository
[GuppyTrack/Poly-CULE](https://github.com/GuppyTrack/Poly-CULE) during development. A public release,
with installation instructions and an example dataset, is planned alongside the manuscript. To request
access before then, please get in touch (see Contact).

## Acknowledgements and citation

Poly-CULE is a fork of **s-DANNCE**, which is built on **DANNCE**. If you use this code, please also cite:

- Dunn TW *et al.* (2021). Geometric deep learning enables 3D kinematic profiling across species and
  environments. *Nature Methods* 18:564–573. [doi:10.1038/s41592-021-01106-6](https://doi.org/10.1038/s41592-021-01106-6)
- Klibaite U *et al.* (2025). Mapping the landscape of social behavior. *Cell* 188:2249–2266.
  [doi:10.1016/j.cell.2025.01.044](https://doi.org/10.1016/j.cell.2025.01.044)

The idtracker.ai identity pathway uses:
- Romero-Ferrero F *et al.* (2019). idtracker.ai: tracking all individuals in small or large collectives of
  unmarked animals. *Nature Methods* 16:179–182. [doi:10.1038/s41592-018-0295-5](https://doi.org/10.1038/s41592-018-0295-5)
- Torrents J, Costa T, de Polavieja GG (2025). New idtracker.ai rethinks multi-animal tracking as a
  representation learning problem to increase accuracy and reduce tracking time. *eLife* 14:RP107602.
  [doi:10.7554/eLife.107602](https://doi.org/10.7554/eLife.107602)

Guppy artwork in the pipeline figure is by Jacelyn Shu. Annotation uses [Label3D](https://github.com/diegoaldarondo/Label3D). A citation for Poly-CULE itself will be
added when the manuscript is available.

## License

This preview repository contains only documentation and figures. Licensing for the Poly-CULE source is
being finalized ahead of public release. The code it inherits from DANNCE / s-DANNCE is distributed under the
MIT License.

## Contact

Samuel Snow, University of British Columbia.
