---
topic_id: 49342
title: "[New Open-Source Extension] CondyleWorkflow: Step-by-Step 3D Condylar Positional Change Analysis (PRE-POST) for 3D Slicer 5.12+"
date: 2026-12-13
url: https://discourse.slicer.org/t/49342
last_bumped: 2026-12-13T06:19:13.694Z
---

# [New Open-Source Extension] CondyleWorkflow: Step-by-Step 3D Condylar Positional Change Analysis (PRE-POST) for 3D Slicer 5.12+

**Topic ID**: 49342
**Date**: 2026-12-13
**URL**: https://discourse.slicer.org/t/new-open-source-extension-condyleworkflow-step-by-step-3d-condylar-positional-change-analysis-pre-post-for-3d-slicer-5-12/49342

---

## Post #1 by @Esteban_Barreiro (2026-12-13 06:19 UTC)

<p>Hi everyone,</p>
<p>I would like to share a new open-source scripted module for <strong>3D Slicer 5.12+</strong> called <strong>CondyleWorkflow</strong> (<code>SlicerCondylarAnalysis</code>), developed to quantify 3D mandibular condylar positional changes (anteroposterior, vertical, and transverse) following orthognathic surgery:</p>
<ul>
<li><strong>GitHub Repository:</strong> <a href="https://github.com/EstebanBarreiro/SlicerCondylarAnalysis" class="inline-onebox" rel="noopener nofollow ugc">GitHub - EstebanBarreiro/SlicerCondylarAnalysis: Open-source 3D Slicer (5.12.4+) scripted extension for 3D quantitative evaluation of mandibular condylar positional changes (AP, vertical, transverse) after orthognathic surgery. Created by Esteban Barreiro (Ágora 3D Academy) using Google Gemini, in collaboration with Thalia Elizabeth Pizarro Alzamora (UPCH). · GitHub</a></li>
</ul>
<h4><a name="p-137507-clinical-research-context-1" class="anchor" href="#p-137507-clinical-research-context-1" aria-label="Heading link"></a>Clinical &amp; Research Context</h4>
<p>This tool was developed in collaboration with <strong>Thalia Elizabeth Pizarro Alzamora</strong> as part of her Master’s thesis research in Oral and Maxillofacial Surgery at <em>Universidad Peruana Cayetano Heredia</em> (Lima, Peru), evaluating pre- ($T_0$) and post-operative ($T_1$) CBCT-derived condylar displacements in skeletal Class III patients.</p>
<h4><a name="p-137507-upstream-3d-slicer-ecosystem-workflow-2" class="anchor" href="#p-137507-upstream-3d-slicer-ecosystem-workflow-2" aria-label="Heading link"></a>Upstream 3D Slicer Ecosystem Workflow</h4>
<p>Rather than reinventing registration or segmentation, the workflow builds directly on established 3D Slicer extensions:</p>
<ol>
<li>
<p><strong>Voxel-based cranial base registration:</strong> <code>SlicerElastix</code> (aligning $T_0$ and $T_1$ CBCT volumes on stable anterior/middle cranial base structures).</p>
</li>
<li>
<p><strong>Automated mandibular segmentation:</strong> <code>DentalSegmentator</code> (<code>nnU-Net</code>-based segmentation).</p>
</li>
<li>
<p><strong>Model export:</strong> Exporting visible segments to closed surface models via the <strong>Data</strong> module.</p>
</li>
</ol>
<h4><a name="p-137507-key-features-of-condyleworkflow-20-step-guided-pipeline-3" class="anchor" href="#p-137507-key-features-of-condyleworkflow-20-step-guided-pipeline-3" aria-label="Heading link"></a>Key Features of <code>CondyleWorkflow</code> (20-Step Guided Pipeline)</h4>
<ul>
<li>
<p><strong>Anatomical Landmarks &amp; Oriented ROIs (Steps 1–5):</strong> Automatic condylar head center detection via cross-sectional area profiling, ramus axis estimation, sigmoid notch localization, and anatomically oriented <code>vtkMRMLMarkupsROINode</code> generation.</p>
</li>
<li>
<p><strong>Closed Clipping, Normals &amp; Uniform Remeshing (Steps 6–9):</strong> Watertight ROI clipping via <code>vtkClipClosedSurface</code> with isolated artificial clip-cap nodes (<code>CAPS_QC</code>) for downstream exclusion, normal consistency checks, and triangle-only preprocessing wrapped around <code>SurfaceToolbox</code> (<code>pyacvd</code>).</p>
</li>
<li>
<p><strong>5-Pole Correspondence &amp; Distance Color Maps (Steps 10–19):</strong> Extracts five condylar poles (<em>Anterior, Posterior, Lateral, Medial, Superior</em>) while excluding the artificial clip-cap region, performs auxiliary trimmed rigid ICP correspondence (<code>SciPy cKDTree</code> with <code>vtkStaticPointLocator</code> fallback) without altering original $T_1$ coordinates, computes $\Delta X$, $\Delta Y$, $\Delta Z$, and 3D Euclidean displacements, and generates Absolute (<code>0–5 mm</code>) and Signed (<code>-3 to +3 mm</code>) surface distance maps.</p>
</li>
<li>
<p><strong>Quality Control &amp; Reporting (Step 20):</strong> Generates MRML tables (<code>Table_Comparison_PRE_POST</code>, <code>Table_Coordinates_PRE_POST</code>, <code>Table_ColorMap_Summary</code>, <code>Table_Quality_Control</code>) and exports a multi-sheet <code>.xlsx</code> report (asking explicit user confirmation if <code>openpyxl</code> needs to be installed).</p>
</li>
</ul>
<h4><a name="p-137507-feedback-collaboration-welcome-4" class="anchor" href="#p-137507-feedback-collaboration-welcome-4" aria-label="Heading link"></a>Feedback &amp; Collaboration Welcome</h4>
<p>We recently refactored the prototype into a modular Python package (<code>CondyleWorkflowLib/</code>) targeting <strong>3D Slicer 5.12.4+</strong> and enforced explicit model selection (<code>noneEnabled=True</code> without silent node-name fallbacks).</p>
<p>Any feedback from the Slicer CMF / morphology community on the modular architecture, VTK clipping/normal handling, or future multi-core remeshing strategies is very welcome!</p>
<p><strong>Credits:</strong> Created by <strong>Esteban Barreiro</strong> (<strong>Ágora 3D Academy</strong> — <a href="https://agora3dstudio.com/" rel="noopener nofollow ugc">https://agora3dstudio.com</a>) using Google Gemini, in collaboration with <strong>Thalia Elizabeth Pizarro Alzamora</strong> (UPCH)<sup></sup>.</p>

---
