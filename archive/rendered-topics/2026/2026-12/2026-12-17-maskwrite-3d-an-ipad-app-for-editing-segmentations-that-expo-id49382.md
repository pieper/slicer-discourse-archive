---
topic_id: 49382
title: "Maskwrite 3D: an iPad app for editing segmentations that exports a Slicer scene"
date: 2026-12-17
url: https://discourse.slicer.org/t/49382
last_bumped: 2026-12-25T03:01:17.787Z
---

# Maskwrite 3D: an iPad app for editing segmentations that exports a Slicer scene

**Topic ID**: 49382
**Date**: 2026-12-17
**URL**: https://discourse.slicer.org/t/maskwrite-3d-an-ipad-app-for-editing-segmentations-that-exports-a-slicer-scene/49382

---

## Post #1 by @Nose_Goes (2026-12-17 14:04 UTC)

<p>Hi all. I’m a head and neck surgeon and I built an iPad and iPhone app for segmentation work away from the desk. Slicer is where I finish most of my models, so the app is built to hand work back and forth with it.</p>
<p>How it works with Slicer:</p>
<ul>
<li>Opens Slicer segmentation files (.seg.nrrd) along with NIfTI, NRRD and DICOM series, including RLE, lossless JPEG and JPEG 2000 transfer syntaxes.</li>
<li>“Export for 3D Slicer” writes one folder with the image, the segmentation and a .mrml scene file. Dropping the .mrml onto Slicer opens everything already aligned, with segment names and colors carried over.</li>
<li>Plain STL, NIfTI and NRRD export as well.</li>
</ul>
<p>Editing tools: paint, erase and lasso with Apple Pencil or a finger, threshold limited to a mask or to a drawn outline, region grow, fill holes, island removal, morphology, and slice interpolation. There is a live 3D surface view and a ray-cast CT render with cut planes that follow the slices. It also imports label maps from nnU-Net or any other model so they can be corrected by hand and sent back to Slicer.</p>
<p>Everything runs on the device with no account and no upload.</p>
<p>App Store: <a href="https://apps.apple.com/us/app/maskwrite-3d/id6829152716" class="inline-onebox" rel="noopener nofollow ugc">‎Maskwrite 3D App - App Store</a><br>
Support and details: <a href="https://nosegoes.github.io/maskwrite3d/" class="inline-onebox" rel="noopener nofollow ugc">Image Segmentation Studio · Maskwrite 3D</a></p>
<p>I’d appreciate feedback from this community, especially on the Slicer hand-off: anything that does not load cleanly, or anything you’d want carried across in the scene file. Bug reports welcome. Not for diagnosis or treatment, and I am grateful to be part of this community.</p>

---

## Post #2 by @system (2026-12-18 00:14 UTC)



---

## Post #3 by @system (2026-12-18 18:41 UTC)



---

## Post #4 by @simplyetchedsite (2026-12-22 00:42 UTC)

<p>The single folder with the image, segmentation, and .mrml scene sounds like the right hand-off, since relative paths are usually where these round trips break. When you reopen that scene in Slicer, do segment names and colors come back exactly as they were on the iPad? I would also test a segmentation that started as RLE compressed .seg.nrrd, because that is the case most likely to expose a mismatch.</p>

---

## Post #5 by @ffname627 (2026-12-25 02:34 UTC)

<p>Thanks for sharing this here. The pencil editing with threshold limited to a mask sounds very practical for quick corrections away from a workstation. I also like that everything stays on the device with no upload. How large a volume can it handle comfortably before painting starts to feel slow?</p>

---

## Post #6 by @stylefan627 (2026-12-25 03:01 UTC)

<p>This looks like a thoughtful way to make quick edits away from a desk.  Exporting back to a Slicer scene is the key part for me, because it keeps the tablet work connected to the full workflow instead of turning it into a separate copy.</p>

---
