---
topic_id: 49317
title: "Endoscopy module: flythrough camera starts rotated 90° (view up = fitted-plane normal) — option for roll/up direction?"
date: 2026-12-09
url: https://discourse.slicer.org/t/49317
last_bumped: 2026-12-09T19:37:52.092Z
---

# Endoscopy module: flythrough camera starts rotated 90° (view up = fitted-plane normal) — option for roll/up direction?

**Topic ID**: 49317
**Date**: 2026-12-09
**URL**: https://discourse.slicer.org/t/endoscopy-module-flythrough-camera-starts-rotated-90-view-up-fitted-plane-normal-option-for-roll-up-direction/49317

---

## Post #1 by @ilguuu (2026-12-09 19:37 UTC)

<p>Hi,</p>
<p>When I draw an airway centerline (nose → larynx, points clicked in the sagittal view) and play the flythrough in the <strong>Endoscopy</strong> module, the virtual endoscopic view is rotated 90° sideways (the anterior wall appears on the left instead of the top). Changing <strong>View Angle</strong> only changes the field of view (it is <code>SetViewAngle</code>), and manually rotating the 3D view or editing the camera’s ViewUp gets overwritten on the next frame.</p>
<p><strong>Environment:</strong> 3D Slicer 5.13.0-2026-11-28 (preview), macOS.</p>
<p><strong>Steps</strong></p>
<ol>
<li>Load a head &amp; neck CT, segment/model the airway.</li>
<li>Create a Markups curve along the airway centerline in the sagittal view.</li>
<li>Endoscopy module → select Camera and the curve → Play flythrough.</li>
</ol>
<p><strong>Expected:</strong> the camera “up” is roughly anatomical (anterior/superior), like a real endoscope.<br>
<strong>Actual:</strong> the view is rolled by 90°.</p>
<p><strong>What I found in <code>Endoscopy.py</code></strong></p>
<ul>
<li><code>EndoscopyLogic</code> fits a plane to the resampled curve points (<code>planeFit</code>) and passes its normal as the default camera up vector (<code>getDefaultOrientation(curve, index, planeNormal)</code> → <code>buildCameraMatrix3x3(position, focalPoint, planeNormal)</code>).</li>
<li>An airway centerline lies in the sagittal plane, so the fitted-plane normal points left–right, and the camera’s “up” becomes patient left/right.</li>
<li><code>updateCameraFromOrientationAtIndex</code> re-applies <code>SetViewUp(...)</code> on every frame, so manual changes do not persist.</li>
<li>The same planeFit/planeNormal code exists in v5.6.2, v5.8.1 and v5.10.0, so it does not look specific to the preview build. (I only compared the source; I did not run those versions.)</li>
</ul>
<p><strong>Workaround that works for me:</strong> replacing the plane normal by “forward × normal” in <code>getDefaultOrientation</code> (i.e. treating the normal as the camera’s left axis) via <code>~/.slicerrc.py</code>. All 131 frames of my path then match a constant 90° roll.</p>
<pre data-code-wrap="python"><code class="lang-python">up = np.cross(foc - pos, np.array(planeNormal))   # instead of using planeNormal directly
</code></pre>
<p>I also tried “Save Keyframe Orientation” at the first and last frame (and every 10th frame). The roll stayed up to ~20° off in between and keyframed frames did not reproduce exactly, so I could not use it for a constant offset. I did not find out why.</p>
<p><strong>Request / question</strong></p>
<ul>
<li>Could the module offer an option for the up/roll reference (e.g. use patient anterior or superior as the up hint, or a roll offset), instead of the fitted-plane normal only?</li>
<li>Or is there an intended way to get an anatomically-upright flythrough for a planar (sagittal) path that I missed?</li>
</ul>
<p>Thanks!</p>

---
