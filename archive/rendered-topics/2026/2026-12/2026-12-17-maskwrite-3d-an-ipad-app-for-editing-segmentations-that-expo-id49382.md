---
topic_id: 49382
title: "Maskwrite 3D: an iPad app for editing segmentations that exports a Slicer scene"
date: 2026-12-17
url: https://discourse.slicer.org/t/49382
last_bumped: 2026-12-17T14:04:19.558Z
---

# Maskwrite 3D: an iPad app for editing segmentations that exports a Slicer scene

**Topic ID**: 49382
**Date**: 2026-12-17
**URL**: https://discourse.slicer.org/t/maskwrite-3d-an-ipad-app-for-editing-segmentations-that-exports-a-slicer-scene/49382

---

## Post #1 by @Nose_Goes (2026-12-17 14:04 UTC)

<p>Hi all. I’m a head and neck surgeon and I built an iPad and iPhone app for segmentation work away from the desk. It is built to round-trip with Slicer.</p>
<p>What it does:</p>
<ul>
<li>Opens NIfTI, NRRD, DICOM series (including RLE, lossless JPEG and JPEG 2000), Slicer .seg.nrrd files and TIFF stacks.</li>
<li>Paint, erase, lasso, threshold (limited to a mask or a drawn outline), grow, fill holes, islands, morphology, and slice interpolation, with Apple Pencil or a finger.</li>
<li>Live 3D surface view plus a ray-cast CT render with cut planes that follow the slices.</li>
<li>Import a label map from nnU-Net or any model and correct it by hand.</li>
<li>Export for 3D Slicer: one folder with the image, the segmentation and a .mrml scene, so it opens in Slicer with everything lined up. Also STL, NIfTI and NRRD.</li>
</ul>
<p>Everything runs on the device, no account and no upload. Free to try on your own scans; a one-time Pro purchase unlocks exports and the advanced tools. Pro is half price, $9.99, through the end of January.</p>
<p>App Store: <a href="https://apps.apple.com/us/app/maskwrite-3d/id6829152716" class="inline-onebox" rel="noopener nofollow ugc">‎Maskwrite 3D App - App Store</a><br>
Support and details: <a href="https://nosegoes.github.io/maskwrite3d/" class="inline-onebox" rel="noopener nofollow ugc">Image Segmentation Studio · Maskwrite 3D</a></p>
<p>Any feedback from the community is welcome, and I am grateful to be a part of it. Bug reports and requests for what would make it more useful alongside Slicer are appreciated. It is not for diagnosis or treatment.</p>

---

## Post #2 by @system (2026-12-18 00:14 UTC)



---
