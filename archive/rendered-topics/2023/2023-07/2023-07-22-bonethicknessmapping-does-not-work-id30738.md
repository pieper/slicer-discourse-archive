---
topic_id: 30738
title: "BoneThicknessMapping does not work"
date: 2023-07-22
url: https://discourse.slicer.org/t/30738
last_bumped: 2026-12-15T21:49:08.942Z
---

# BoneThicknessMapping does not work

**Topic ID**: 30738
**Date**: 2023-07-22
**URL**: https://discourse.slicer.org/t/bonethicknessmapping-does-not-work/30738

---

## Post #1 by @Yanglab (2023-07-22 03:03 UTC)

<p>Hi guys, I’m try to use bone thickness mapping on my own data and demo data (Predentalsurgery).<br>
But none of them worked.<br>
The status kept showing Initializing execution, and the process was permanantly 0%.<br>
When I checked the python console, it feeded back:</p>
<p>Initializing execution…<br>
Traceback (most recent call last):<br>
File “C:/Users/Administrator/Slicer 5.2.2/NA-MIC/Extensions-31382/BoneThicknessMapping/lib/Slicer-5.2/qt-scripted-modules/BoneThicknessMapping.py”, line 521, in click_execute<br>
BoneThicknessMappingLogic.set_scalar_colour_bar_state(0)<br>
File “C:/Users/Administrator/Slicer 5.2.2/NA-MIC/Extensions-31382/BoneThicknessMapping/lib/Slicer-5.2/qt-scripted-modules/BoneThicknessMapping.py”, line 936, in set_scalar_colour_bar_state<br>
ctkBar = slicer.util.findChildren(colorWidget, name=‘VTKScalarBar’)[0]<br>
IndexError: list index out of range<br>
[Qt] This function is deprecated. Use lookFromAxis(const ctkAxesWidget::Axis&amp; axis) instead.</p>
<p>Do anyone have any cues what it means? Thanks for you nice guys’ help.</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/f/a/fa9ac5155dc2809c461cc3bbc21942e2e9b2dae7.png" data-download-href="/uploads/short-url/zKWXyayX2ZdRh2f5szV4HRYbFUH.png?dl=1" title="problem1" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/a/fa9ac5155dc2809c461cc3bbc21942e2e9b2dae7_2_690x388.png" alt="problem1" data-base62-sha1="zKWXyayX2ZdRh2f5szV4HRYbFUH" width="690" height="388" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/a/fa9ac5155dc2809c461cc3bbc21942e2e9b2dae7_2_690x388.png, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/a/fa9ac5155dc2809c461cc3bbc21942e2e9b2dae7_2_1035x582.png 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/f/a/fa9ac5155dc2809c461cc3bbc21942e2e9b2dae7_2_1380x776.png 2x" data-dominant-color="E3DEE4"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">problem1</span><span class="informations">1920×1080 397 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>

---

## Post #2 by @JulianEG (2026-01-29 19:15 UTC)

<p>With this fix it should work in 3D slicer version 5.10. <a href="https://discourse.slicer.org/t/color-scalar-bar-reworked-and-upgraded-now-it-s-called-color-legend/21567/12" class="inline-onebox">"Color Scalar Bar" reworked and upgraded, now it’s called "Color Legend" - #12 by Mik</a> .</p>

---

## Post #3 by @Esteban_Barreiro (2026-12-15 21:49 UTC)

<p>Hi everyone,</p>
<p>It is a pity that such an interesting tool with so many applications—which can still be downloaded directly from the official Extensions Catalog—is not working in current versions of 3D Slicer.</p>
<p>I recently looked into why <code>BoneThicknessMapping</code> fails in <strong>3D Slicer 5.12.4</strong> and put together a working version. The refactoring work was entirely developed by <strong>Google Gemini</strong> based on the source code of the extension currently non-functional when downloaded directly from the Extensions Manager.</p>
<h3><a name="p-137532-why-it-was-failing-in-slicer-5x-512-1" class="anchor" href="#p-137532-why-it-was-failing-in-slicer-5x-512-1" aria-label="Heading link"></a>Why it was failing in Slicer 5.x / 5.12</h3>
<ul>
<li><code>reset_view()</code> called <code>threeDView().lookFromAxis(axis)</code>, which fails in current Slicer versions (<code>lookFromViewAxis(axis)</code> is required).</li>
<li><code>set_scalar_colour_bar_state()</code> had an attribute typo (<code>UseColorNamesForLables</code>) and color legend node API mismatches that raised an unhandled exception at the end of <code>click_execute()</code>, freezing the UI after the first run.</li>
<li><code>rainfall_quad_cast()</code> used <code>numpy.linalg.solve()</code> to estimate surface normals (which can raise <code>LinAlgError</code>) and had an inverted depth-increment condition for the <strong>Anterior</strong> / <strong>Posterior</strong> cast directions, causing rays along Anterior to start inside the mesh.</li>
<li>Temporary <code>SegmentEditor</code> widgets/nodes were not cleaned up after segmentation.</li>
</ul>
<h3><a name="p-137532-what-was-fixed-and-added-2" class="anchor" href="#p-137532-what-was-fixed-and-added-2" aria-label="Heading link"></a>What was fixed and added</h3>
<ul>
<li>Updated 3D view orientation (<code>lookFromViewAxis</code>) and cleaned up <code>SegmentEditor</code> resources after execution.</li>
<li>Fixed the normal vector calculation using the normalized cross product of quad edges.</li>
<li>Fixed the Anterior/Posterior ray-casting start/end bounds so full-surface mapping works across all 6 anatomical axes (<code>R</code>, <code>L</code>, <code>A</code>, <code>P</code>, <code>S</code>, <code>I</code>).</li>
<li>Fixed the <code>vtkMRMLColorLegendDisplayNode</code> configuration so scalar values are stored directly in millimeters and displayed cleanly with <code>%.1f mm</code> formatting and the model name as title.</li>
<li>Added proper <code>try / except / finally</code> handling so the module automatically returns to <code>READY</code> after each run, allowing multiple consecutive analyses.</li>
<li>Added an <strong>Input Model (<code>vtkMRMLModelNode</code>)</strong> mode alongside <strong>Input Volume</strong>, so you can also compute thickness maps directly on pre-segmented closed 3D meshes (e.g., palate or isolated anatomical regions) without running threshold auto-segmentation.</li>
</ul>
<h3><a name="p-137532-links-quick-installation-3" class="anchor" href="#p-137532-links-quick-installation-3" aria-label="Heading link"></a>Links &amp; Quick Installation</h3>
<ul>
<li><strong>Upstream Pull Request (<span class="hashtag-raw">#9</span>):</strong> <a href="https://github.com/Auditory-Biophysics-Lab/Slicer-BoneThicknessMapping/pull/9" class="inline-onebox" rel="noopener nofollow ugc">Fix 3D Slicer 5.12 compatibility, Color Legend, Anterior/Posterior ra… by EstebanBarreiro · Pull Request #9 · Auditory-Biophysics-Lab/Slicer-BoneThicknessMapping · GitHub</a></li>
<li><strong>Ready-to-use Release (<code>v1.2-slicer5.12</code>):</strong> <a href="https://github.com/EstebanBarreiro/Slicer-BoneThicknessMapping/releases/tag/v1.2-slicer5.12" class="inline-onebox" rel="noopener nofollow ugc">Release BoneThicknessMapping for 3D Slicer 5.12+ (Volume &amp; Model input) · EstebanBarreiro/Slicer-BoneThicknessMapping · GitHub</a></li>
</ul>
<p>While the upstream PR is under review, anyone who wants to use it right away on <strong>3D Slicer 5.12+</strong> can:</p>
<ol>
<li>Download <strong>Source code (zip)</strong> from the <code>v1.2-slicer5.12</code> release and extract it locally.</li>
<li>In 3D Slicer, go to <strong>Edit → Application Settings → Modules → Additional module paths</strong>, click <strong>Add</strong>, and select the <code>BoneThicknessMapping</code> folder (containing <code>BoneThicknessMapping.py</code> and <code>Resources/</code>).</li>
<li>Restart 3D Slicer and open <strong>Bone Thickness Mapping</strong>.</li>
</ol>

---
