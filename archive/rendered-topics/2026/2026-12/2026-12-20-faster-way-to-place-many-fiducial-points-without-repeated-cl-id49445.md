---
topic_id: 49445
title: "Faster way to place many fiducial points without repeated clicking?"
date: 2026-12-20
url: https://discourse.slicer.org/t/49445
last_bumped: 2026-12-20T22:17:08.579Z
---

# Faster way to place many fiducial points without repeated clicking?

**Topic ID**: 49445
**Date**: 2026-12-20
**URL**: https://discourse.slicer.org/t/faster-way-to-place-many-fiducial-points-without-repeated-clicking/49445

---

## Post #1 by @map_learner311 (2026-12-20 21:53 UTC)

<p>Hi everyone,</p>
<p>When I need to place a lot of fiducial/control points in 3D Slicer, the repeated mouse clicking gets slow and tiring. Is there a faster built-in workflow for placing many points, or a way to import/generate them from a list instead?</p>
<p>Before considering a <a href="https://clicktester.net/auto-clickers-and-cps-tests/" rel="noopener nofollow ugc">speed auto clicker</a> for the repetitive clicking, I wanted to ask what experienced users recommend. Are markups, keyboard shortcuts, or a Python script the safer approach here?</p>
<p>Thanks for any guidance.</p>

---

## Post #2 by @muratmaga (2026-12-20 22:17 UTC)

<ol>
<li>Define keyboard shortcut for markup placement action (e.g., ‘p’, but make sure it is not used for something else)</li>
<li>Create a blank landmark template: <a href="https://github.com/SlicerMorph/Tutorials/blob/main/Markups_3/README.md" class="inline-onebox" rel="noopener nofollow ugc">Tutorials/Markups_3/README.md at main · SlicerMorph/Tutorials · GitHub</a></li>
<li>Load the model you want to landmark and the blank template into scene, activate plandmark placement and use your shortcut to place the markup. it will automatically proceed to the enxt one on the list and then stop when everyone of them is placed.</li>
</ol>

---
