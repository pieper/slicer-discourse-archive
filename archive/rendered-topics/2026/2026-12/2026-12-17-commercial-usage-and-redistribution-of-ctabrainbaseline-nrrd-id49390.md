---
topic_id: 49390
title: "Commercial usage and redistribution of CTABrainBaseline.nrrd"
date: 2026-12-17
url: https://discourse.slicer.org/t/49390
last_bumped: 2026-12-22T00:38:53.029Z
---

# Commercial usage and redistribution of CTABrainBaseline.nrrd

**Topic ID**: 49390
**Date**: 2026-12-17
**URL**: https://discourse.slicer.org/t/commercial-usage-and-redistribution-of-ctabrainbaseline-nrrd/49390

---

## Post #1 by @RickBeddoe (2026-12-17 20:12 UTC)

<p>Hello,</p>
<p>I’m developing a non-clinical, interactive CT scanner simulator for demonstrating medical equipment operator interfaces.</p>
<p>I’ve located the CTABrainBaseline.nrrd dataset in the SlicerDataStore repository:</p>
<ul>
<li>
<p>Filename: CTABrainBaseline.nrrd</p>
</li>
<li>
<p>SHA256: dd3922fb4babe47c49d57674936aac93342296ee3551d2af5b2a9a3b7af916b1</p>
</li>
<li>
<p>Dimensions: 512 × 512 × 231</p>
</li>
</ul>
<p>Our intended use includes displaying cross-sectional images and a derived 3D anatomical mesh within a commercial, browser-based demonstration environment.</p>
<p>Could someone clarify:</p>
<ul>
<li>
<p>The original dataset source and applicable license.</p>
</li>
<li>
<p>Whether commercial use and redistribution of the volume and derived geometry are permitted.</p>
</li>
<li>
<p>Whether the dataset has been cleared for public redistribution, including any applicable patient privacy considerations.</p>
</li>
<li>
<p>Any required attribution.</p>
</li>
</ul>
<p>The simulator is strictly for engineering demonstrations and is not intended for clinical use.</p>
<p>Thank you!</p>
<p>Rick Beddoe<br>
med+AM</p>

---

## Post #2 by @pieper (2026-12-17 20:33 UTC)

<p>I’m not sure of the exact history of that file, but any data that was submitted to a Slicer repository would be covered by the Slicer license: <a href="https://github.com/Slicer/Slicer/blob/main/License.txt">https://github.com/Slicer/Slicer/blob/main/License.txt</a></p>

---

## Post #3 by @blenser4 (2026-12-22 00:38 UTC)

<p>For a commercial demo I would keep a copy of that license text with the 512 by 512 by 231 volume and note where the file came from, since the exact history of this dataset is still unclear. Does the Slicer license cover derived geometry like the mesh you plan to show, or only redistribution of the original file?</p>

---
