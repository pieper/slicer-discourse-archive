---
topic_id: 49178
title: "editing a copied heart segment in 3D Slicer"
date: 2026-11-29
url: https://discourse.slicer.org/t/49178
last_bumped: 2026-11-29T22:18:03.257Z
---

# editing a copied heart segment in 3D Slicer

**Topic ID**: 49178
**Date**: 2026-11-29
**URL**: https://discourse.slicer.org/t/editing-a-copied-heart-segment-in-3d-slicer/49178

---

## Post #1 by @zahra_jbz (2026-11-29 21:52 UTC)

<p>Hi everyone,</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/f/6/f6bd322a2839688fc1d69409fa6d69571ca3313b.png" data-download-href="/uploads/short-url/zcKO6HNcWO3kEg9zBk80L5vPJ4n.png?dl=1" title="Screenshot 2026-11-29 211608" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/6/f6bd322a2839688fc1d69409fa6d69571ca3313b_2_690x355.png" alt="Screenshot 2026-11-29 211608" data-base62-sha1="zcKO6HNcWO3kEg9zBk80L5vPJ4n" width="690" height="355" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/6/f6bd322a2839688fc1d69409fa6d69571ca3313b_2_690x355.png, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/6/f6bd322a2839688fc1d69409fa6d69571ca3313b_2_1035x532.png 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/6/f6bd322a2839688fc1d69409fa6d69571ca3313b_2_1380x710.png 2x" data-dominant-color="777474"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">Screenshot 2026-11-29 211608</span><span class="informations">1919×989 225 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>
<p>I’m working on a segmentation in 3D Slicer and need to create a separate segment containing only the upper part of the heart, while keeping the original Heart segment unchanged.</p>
<p>I created a new segmentation node called <code>upper-heart</code>, copied the original Heart segment into it using the Data module, and then tried to remove the unwanted lower part using the Erase effect in Segment Editor.</p>
<p>However, I’m unable to erase the selected region, even after setting the Editable Area to “Everywhere”.</p>
<p>Could anyone guide me on the correct way to edit the copied segment independently without affecting the original Heart segmentation?</p>
<p>I’d appreciate any suggestions. Thank you!</p>

---

## Post #2 by @pieper (2026-11-29 22:18 UTC)

<p>You might still be seeing the other segmentation you copied from; be sure to make it invisible (or show the outline only).</p>

---
