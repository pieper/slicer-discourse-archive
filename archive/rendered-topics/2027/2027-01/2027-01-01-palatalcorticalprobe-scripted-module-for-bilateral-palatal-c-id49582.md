---
topic_id: 49582
title: "PalatalCorticalProbe: scripted module for bilateral palatal cortical thickness quantification in RAS coordinates (3D Slicer 5.12.4+)"
date: 2027-01-01
url: https://discourse.slicer.org/t/49582
last_bumped: 2027-01-01T21:28:26.954Z
---

# PalatalCorticalProbe: scripted module for bilateral palatal cortical thickness quantification in RAS coordinates (3D Slicer 5.12.4+)

**Topic ID**: 49582
**Date**: 2027-01-01
**URL**: https://discourse.slicer.org/t/palatalcorticalprobe-scripted-module-for-bilateral-palatal-cortical-thickness-quantification-in-ras-coordinates-3d-slicer-5-12-4/49582

---

## Post #1 by @Esteban_Barreiro (2027-01-01 21:28 UTC)

<p>Hi everyone,</p>
<p>I would like to share <strong>PalatalCorticalProbe</strong>, an open-source scripted module under the <strong>Quantification Tools</strong> category for <strong>3D Slicer 5.12.4+</strong>, developed as part of a master’s thesis collaboration with Dr. Maria Rojas (Universidad Peruana Cayetano Heredia) and published by <strong>Ágora 3D Academy</strong>.</p>
<p>The module is designed around bilateral palatal cortical evaluation in RAS coordinates—informed by posterior supraalveolar palatal insertion workflows (e.g., Nucera et al., <em>Progress in Orthodontics</em>, 2022)—with an emphasis on explicit model selection and organized outputs rather than automatic fallbacks.</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/0/9/092a9c573c4b59f7ed237ea0abb25ce8ba8f8ea3.jpeg" data-download-href="/uploads/short-url/1j5AAViJDFYW2L8BeOJx3ShiJ7Z.jpeg?dl=1" title="PalatalCorticalProbe_FourUpTable" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/0/9/092a9c573c4b59f7ed237ea0abb25ce8ba8f8ea3_2_690x357.jpeg" alt="PalatalCorticalProbe_FourUpTable" data-base62-sha1="1j5AAViJDFYW2L8BeOJx3ShiJ7Z" width="690" height="357" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/0/9/092a9c573c4b59f7ed237ea0abb25ce8ba8f8ea3_2_690x357.jpeg, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/0/9/092a9c573c4b59f7ed237ea0abb25ce8ba8f8ea3_2_1035x535.jpeg 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/0/9/092a9c573c4b59f7ed237ea0abb25ce8ba8f8ea3_2_1380x714.jpeg 2x" data-dominant-color="484640"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">PalatalCorticalProbe_FourUpTable</span><span class="informations">1917×994 371 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>
<h3><a name="p-137817-key-features-1" class="anchor" href="#p-137817-key-features-1" aria-label="Heading link"></a>Key Features</h3>
<ul>
<li><strong>Strict model selection (no fallback):</strong> Requires explicit selection of a <code>vtkMRMLModelNode</code> before execution.</li>
<li><strong>RAS slice-guided reference planes:</strong> Builds reference planes from the active Red (Axial), Green (Coronal), and Yellow (Sagittal) slices.</li>
<li><strong>Bilateral coronal evaluation:</strong> Projects a 90° anchor plus 45°, 60°, and 75° trajectories bilaterally.</li>
<li><strong>Cortical thickness rulers:</strong> Generates ruler markups from ray–mesh intersections with toggleable label visibility.</li>
<li><strong>Four-Up Table integration:</strong> Switches to <code>Four-Up Table</code> layout with quick <strong>Show Right Table</strong> and <strong>Show Left Table</strong> controls.</li>
<li><strong>Subject Hierarchy organization:</strong> Groups generated planes, markups, rulers, and tables under <code>Palate_MiniScrew_Right</code> and <code>Palate_MiniScrew_Left</code> in the Data module, with residual cleanup keyed by <code>PrototypeRunTag</code>.</li>
</ul>
<h3><a name="p-137817-workflow-export-2" class="anchor" href="#p-137817-workflow-export-2" aria-label="Heading link"></a>Workflow &amp; Export</h3>
<ol>
<li>Load/register the CBCT study (ideally isotropic ~0.2 mm bone/high-resolution reconstruction, RAS alignment, and 1:1 resampling in real-world studies).</li>
<li>Segment and generate the maxillary model (e.g., via <code>DentalSegmentator</code> and model export in <code>Data</code>).</li>
<li>Run <strong>PalatalCorticalProbe</strong> under <strong>Quantification Tools</strong>.</li>
<li>Save <code>Thickness_Summary_Right</code> / <code>Thickness_Summary_Left</code> (CSV) and the model mesh (STL if needed for additive manufacturing/review) via <strong>File → Save</strong>.</li>
</ol>
<h3><a name="p-137817-links-validation-note-3" class="anchor" href="#p-137817-links-validation-note-3" aria-label="Heading link"></a>Links &amp; Validation Note</h3>
<ul>
<li><strong>Repository (MIT):</strong> <a href="https://github.com/EstebanBarreiro/PalatalCorticalProbe" class="inline-onebox" rel="noopener nofollow ugc">GitHub - EstebanBarreiro/PalatalCorticalProbe: 3D Slicer 5.12+ scripted module for bilateral palatal cortical bone evaluation in RAS coordinates (Quantification Tools). · GitHub</a></li>
<li><strong>Project page:</strong> <a href="https://agora3dstudio.com" rel="noopener nofollow ugc">https://agora3dstudio.com</a></li>
<li><strong>Disclaimer:</strong> Validation screenshots and walkthroughs use the <code>PreDentalSurgery</code> sample dataset (<code>modelo 3d</code>) for geometric verification only, not clinical diagnosis. Prior CBCT registration, orientation, and anatomical review remain the clinician’s responsibility.</li>
</ul>
<h3><a name="p-137817-feedback-requested-4" class="anchor" href="#p-137817-feedback-requested-4" aria-label="Heading link"></a>Feedback Requested</h3>
<p>Before sharing this more broadly, I would appreciate feedback from the community on:</p>
<ol>
<li>Edge cases with complex or cleft palatal vaults and anchor snapping (<code>Snap anchor to nearest mesh vertex</code>).</li>
<li>Markup/ruler label clutter in coronal and 3D views.</li>
<li>Ergonomics of <code>Four-Up Table</code> switching and upcoming <code>v0.2.0</code> batch/CSV export plans.</li>
</ol>
<p>Created by Esteban Barreiro with Google Gemini; clinical thesis context and testing collaboration with Dr. Maria Rojas (Universidad Peruana Cayetano Heredia).</p>

---
