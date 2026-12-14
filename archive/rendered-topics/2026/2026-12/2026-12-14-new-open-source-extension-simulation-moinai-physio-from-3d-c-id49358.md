---
topic_id: 49358
title: "[New Open-Source Extension: Simulation] MOINAI-Physio - From 3D CT to Cardiac/Respiratory Motion"
date: 2026-12-14
url: https://discourse.slicer.org/t/49358
last_bumped: 2026-12-14T17:04:55.116Z
---

# [New Open-Source Extension: Simulation] MOINAI-Physio - From 3D CT to Cardiac/Respiratory Motion

**Topic ID**: 49358
**Date**: 2026-12-14
**URL**: https://discourse.slicer.org/t/new-open-source-extension-simulation-moinai-physio-from-3d-ct-to-cardiac-respiratory-motion/49358

---

## Post #1 by @aylward (2026-12-14 17:04 UTC)

<p>MONAI-Physio is now available in 3D Slicer! The attached gif shows what the new simulation module can do with a single 3D chest CT.</p>
<p>The initial release includes two modules:<br>
• <strong>MONAI-Physio Simulation</strong> uses pretrained graph neural networks to estimate patient-specific cardiac motion, respiratory motion, or both together. You can play the estimated motion as a sequence directly in Slicer or export as a 4D CT or as an OpenUSD scene.<br>
• <strong>MONAI Physio USD Export</strong> exports Slicer models to OpenUSD, so you can bring them into NVIDIA Omniverse for visualization and simulation research.</p>
<p>To try it, install <strong>MONAIPhysio</strong> from Slicer’s <strong>Extensions Manager</strong>, restart Slicer, and look for both modules under <strong>Simulation</strong>.</p>
<p>Thanks to <strong><a href="https://www.linkedin.com/in/andraslasso/" rel="noopener nofollow ugc">Andras Lasso</a></strong> for his contributions to the Slicer integration.</p>
<p>Extension Source: <a href="https://github.com/Project-MONAI/monai-physio-slicer" class="inline-onebox" rel="noopener nofollow ugc">GitHub - Project-MONAI/monai-physio-slicer: Extensions for 3D Slicer based on MONAI-Physio for simulating physiological motion and integrating 3D Slicer with Omniverse. · GitHub</a></p>
<p>MONAI-Physio <a href="http://Github.IO" rel="noopener nofollow ugc">Github.IO</a>: <a href="https://project-monai.github.io/monai-physio/" class="inline-onebox" rel="noopener nofollow ugc">MONAI Physio Documentation — MONAI Physio 2026.12.0 documentation</a></p>
<p><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/c/1/c14ee62bf6d3df9559b1201a5fab411a3f8051e5.gif" alt="MONAI-Physio-Slicer" data-base62-sha1="rA5bVpYV3clFLnVcGLQJfXBK8sZ" width="384" height="208" class="animated"></p>

---
