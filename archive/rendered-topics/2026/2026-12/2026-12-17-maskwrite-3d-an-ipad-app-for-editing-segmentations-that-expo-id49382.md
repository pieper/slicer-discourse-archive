---
topic_id: 49382
title: "Maskwrite 3D: an iPad app for editing segmentations that exports a Slicer scene"
date: 2026-12-17
url: https://discourse.slicer.org/t/49382
last_bumped: 2026-12-28T18:21:54.346Z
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

## Post #7 by @Nose_Goes (2026-12-26 15:10 UTC)

<p>Thank you, that is exactly the case I want tested. Segment names and colors are written into the .seg.nrrd header the same way Slicer writes them (Segment_N_Name, Segment_N_Color and so on), and the .mrml references that file with a relative path, so when the scene opens in Slicer the names and colors come back as they were on the iPad. In my own testing the round trip has been clean, but my test files started life in the app. I have not yet pushed a segmentation that started as a Slicer export back through and compared it segment by segment, so I’ll do that this week with a gzip and an RLE encoded .seg.nrrd and report back here. If you try it before I do and anything comes across wrong, I’d like to see the file.</p>

---

## Post #8 by @Nose_Goes (2026-12-26 15:11 UTC)

<p>Thanks for the kind words. Painting is done on the full resolution voxel array, so brush strokes stay responsive on typical clinical CTs (512 x 512 by a few hundred slices). The cost is the 3D surface rebuild, not the painting, so the app only regenerates the 3D view when you ask for it rather than after every stroke. With that in place we tested an older generation iPad with several masks on a full head CT and it stayed smooth. Any Apple silicon iPad should handle it well. If you have a large micro-CT or a long-axis whole body scan and it starts to drag, let me know the dimensions and I’ll look at it.</p>

---

## Post #9 by @purrfan928 (2026-12-28 01:55 UTC)

<p>Thanks for the update on performance. It is helpful to know the 3D surface rebuild is the part that can slow things down, rather than painting itself. For someone trying this with a smaller scan first, would you recommend starting with one segment and checking the exported scene in Slicer before adding more masks, just to confirm the names and colors come across as expected?</p>

---

## Post #10 by @Nose_Goes (2026-12-28 18:21 UTC)

<p>Yes, that is how I’d start: one segment, export the Slicer folder, open it in Slicer and check name, color and alignment, then add more. We have been doing exactly this round trip on a sinus CT for a skull base project for several weeks and it has held up, including with several segments. I’ll still run the RLE encoded .seg.nrrd case as promised and post the result.</p>
<p>For transparency (this is not an advertisement): the free version is limited to one segment, and the Slicer export is part of the Pro unlock. If you’d like to see an exported scene in Slicer before deciding, email <a href="mailto:maskwrite3d@outlook.com">maskwrite3d@outlook.com</a> and I’ll send a sample folder from the demo CT.</p>
<p>One more thing coming in the next update: export as a plain DICOM series (image and masks, shared frame of reference), aimed at Mimics and other clinical packages that don’t read .seg.nrrd. I don’t have Mimics to verify it myself, so if anyone here uses it I’d be glad to hear whether it imports cleanly.</p>
<p>Thanks again for thinking this through with me.</p>

---
