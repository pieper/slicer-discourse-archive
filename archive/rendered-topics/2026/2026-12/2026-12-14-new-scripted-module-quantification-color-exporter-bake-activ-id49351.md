---
topic_id: 49351
title: "New Scripted Module: Quantification Color Exporter (Bake active LUT scalars to .GLB / .PLY in RAS coordinates)"
date: 2026-12-14
url: https://discourse.slicer.org/t/49351
last_bumped: 2026-12-14T14:48:07.098Z
---

# New Scripted Module: Quantification Color Exporter (Bake active LUT scalars to .GLB / .PLY in RAS coordinates)

**Topic ID**: 49351
**Date**: 2026-12-14
**URL**: https://discourse.slicer.org/t/new-scripted-module-quantification-color-exporter-bake-active-lut-scalars-to-glb-ply-in-ras-coordinates/49351

---

## Post #1 by @Esteban_Barreiro (2026-12-14 14:48 UTC)

<p>Hello Slicer community,</p>
<p>I would like to share a lightweight open-source scripted module called <strong>Quantification Color Exporter</strong>, designed to streamline the export of 3D surface models containing scalar quantification data (such as distance maps from <em>Model to Model Distance</em>, thickness analyses, or morphometric comparisons) into web-friendly formats while preserving their active Lookup Table (LUT) color mapping.</p>
<p><strong>Motivation and Background</strong><br>
This module was created to assist Dr. Álvaro Germaín Zapata Mora (Oral and Maxillofacial Radiology) in his clinical communication with fellow specialists and surgeons. During one of my personalized mentoring sessions, he was looking for a direct, user-friendly way to perform these exports straight from 3D Slicer with a clean and straightforward interface.</p>
<p>In surgical planning and 3D morphometric workflows, sharing quantitative surface maps with collaborators outside of 3D Slicer often presents practical hurdles, as standard mesh exporters typically discard active scalar color mappings or rely on decimation filters that alter vertex density and metric accuracy. This module bridges that gap by baking the active scalar color range directly into 8-bit <code>RGB</code> vertex colors at full resolution and in true anatomical coordinates.</p>
<p><strong>Key Features</strong></p>
<ul>
<li><strong>Explicit Model Selection (No Automatic Fallback):</strong> Uses a native <code>qMRMLNodeComboBox</code> (<code>noneEnabled = True</code>) inside the module interface so the user explicitly selects the target <code>vtkMRMLModelNode</code>, avoiding accidental exports of background or unintended scene nodes.</li>
<li><strong>Full-Resolution Vertex Color Baking:</strong> Extracts the active scalar array and current <code>vtkLookupTable</code> (respecting the <code>Displayed Scalar Range</code> configured in the <em>Models</em> module) and maps them into permanent 8-bit <code>RGB</code> vertex attributes (<code>vtkUnsignedCharArray</code>) without mesh decimation.</li>
<li><strong>True RAS Coordinate Preservation:</strong> Explicitly applies any parent <code>vtkMRMLTransformNode</code> (<code>GetTransformToWorld</code>) via <code>vtkTransformPolyDataFilter</code> so exported meshes maintain their exact anatomical alignment in RAS (<em>Right-Anterior-Superior</em>) world space.</li>
<li><strong>Multi-Format Export (.GLB and .PLY):</strong> Exports binary <code>.ply</code> files natively via <code>vtkPLYWriter</code> and packages <code>.glb</code> (glTF 2.0) containers using <code>trimesh</code> for direct interactive review in web browsers, mobile devices, or external 3D viewers.</li>
<li><strong>Explicit Dependency Consent:</strong> When exporting to <code>.glb</code> for the first time, the module prompts the user with a confirmation dialog before running <code>pip_install("trimesh")</code> inside 3D Slicer’s Python environment.</li>
</ul>
<p><strong>Repository, Installation, and Live 3D Example</strong><br>
The source code, installation instructions, and workflow screenshots are available on GitHub:</p>
<aside class="onebox githubrepo github-onebox" data-onebox-src="https://github.com/EstebanBarreiro/QuantificationColorExporter">
    <header class="source github-onebox__header">
  <span class="github-onebox__label" role="img" aria-label="Repository" title="Repository">
    <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path fill-rule="evenodd" d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1 0-1.5h1.75v-2h-8a1 1 0 0 0-.714 1.7.75.75 0 1 1-1.072 1.05A2.495 2.495 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.486 2.486 0 0 1 4.5 9h8ZM5 12.25a.25.25 0 0 1 .25-.25h3.5a.25.25 0 0 1 .25.25v3.25a.25.25 0 0 1-.4.2l-1.45-1.087a.249.249 0 0 0-.3 0L5.4 15.7a.25.25 0 0 1-.4-.2Z"></path></svg>
    <span>Repository</span>
  </span>
    <a class="github-onebox__repo" href="https://github.com/EstebanBarreiro/QuantificationColorExporter" target="_blank" rel="noopener nofollow ugc">
      <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path d="M6.766 11.328c-2.063-.25-3.516-1.734-3.516-3.656 0-.781.281-1.625.75-2.188-.203-.515-.172-1.609.063-2.062.625-.078 1.468.25 1.968.703.594-.187 1.219-.281 1.985-.281.765 0 1.39.094 1.953.265.484-.437 1.344-.765 1.969-.687.218.422.25 1.515.046 2.047.5.593.766 1.39.766 2.203 0 1.922-1.453 3.375-3.547 3.64.531.344.89 1.094.89 1.954v1.625c0 .468.391.734.86.547C13.781 14.359 16 11.53 16 8.03 16 3.61 12.406 0 7.984 0 3.563 0 0 3.61 0 8.031a7.88 7.88 0 0 0 5.172 7.422c.422.156.828-.125.828-.547v-1.25c-.219.094-.5.156-.75.156-1.031 0-1.64-.562-2.078-1.609-.172-.422-.36-.672-.719-.719-.187-.015-.25-.093-.25-.187 0-.188.313-.328.625-.328.453 0 .844.281 1.25.86.313.452.64.655 1.031.655s.641-.14 1-.5c.266-.265.47-.5.657-.656"></path></svg>
      <span>EstebanBarreiro/QuantificationColorExporter</span>
    </a>
</header>


  <article class="onebox-body">
    <div class="github-row" data-github-private-repo="false">
  <img width="690" height="344" src="https://opengraph.githubassets.com/9b9129c41192f5d07465f876eb245dd8/EstebanBarreiro/QuantificationColorExporter" class="thumbnail">

  <h3><a href="https://github.com/EstebanBarreiro/QuantificationColorExporter" target="_blank" rel="noopener nofollow ugc">GitHub - EstebanBarreiro/QuantificationColorExporter: 3D Slicer scripted module to bake active LUT...</a></h3>

    <p><span class="github-repo-description">3D Slicer scripted module to bake active LUT scalar quantifications into 8-bit RGB vertex colors and export full-resolution .GLB and .PLY models in true RAS coordinates.</span></p>
</div>

  </article>

  <div class="onebox-metadata">
    
    
  </div>

  <div style="clear: both"></div>
</aside>

<p>You can also inspect an interactive <code>.glb</code> model exported directly with this module on Sketchfab:</p>
<p>          <iframe src="https://sketchfab.com/models/695436e4599446d0923851349ca641f1/embed?" width="695" height="521" scrolling="no" frameborder="0" allowfullscreen="" seamless="seamless" sandbox="allow-same-origin allow-scripts allow-forms allow-popups allow-popups-to-escape-sandbox allow-presentation"></iframe>
</p>
<p>To install it locally, download or clone the repository, add the folder path under <em>Edit &gt; Application Settings &gt; Modules &gt; Additional module paths</em>, and restart 3D Slicer. The module will appear under <em>Quantification Tools &gt; Quantification Color Exporter</em>.</p>
<p><strong>Credits</strong><br>
Developed by Esteban Barreiro (Ágora 3D Academy) using Google Gemini.</p>
<p>Feedback, suggestions, and pull requests from the community are very welcome.</p>
<p>Best regards.</p>

---
