# BEAM: A Brain-Enhanced Alignment Model

**BEAM: A Brain-Enhanced Alignment Model for Target-Response-Inspired Defect Detection**

## Overview

BEAM is a brain-enhanced alignment model that formulates unseen industrial defect detection as a cross-modal image–EEG alignment problem. The key insight is that a defect image presented in a rapid serial visual presentation (RSVP) stream simultaneously yields a visual feature representation and a cognitive target-response representation in the inspector's EEG signal. By explicitly aligning these two representations through contrastive learning, BEAM exploits brain-derived anomaly cues that are independent of defect category, improving generalization to unseen defect patterns.

BEAM consists of:

- an **image branch** with a Gaze-inspired Visual Attention Mapping (GVAM) module for edge-aware image feature extraction;
- an **EEG branch** with an EEG Spatial Topographic Mapping (ESTM) module for spatially structured EEG topographic representation;
- a **contrastive image–EEG alignment** mechanism that learns a shared embedding space; and
- a **dual-branch fusion head** trained via a decoupled two-stage strategy.

We further build a brain-computer collaborative defect detection system that integrates UAV imaging, IoT cloud transmission, defect-evoked EEG acquisition, and target response detection.

## Status

This repository accompanies our paper currently under review.

**The source code will be released here after the paper is accepted.**

Please stay tuned for updates.

## Citation

If you find this work useful, citation information will be provided here upon publication.
