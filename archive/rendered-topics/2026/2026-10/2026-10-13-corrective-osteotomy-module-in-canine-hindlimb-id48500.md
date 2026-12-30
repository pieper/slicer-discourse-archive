---
topic_id: 48500
title: "Corrective osteotomy module in canine hindlimb"
date: 2026-10-13
url: https://discourse.slicer.org/t/48500
last_bumped: 2026-12-29T20:48:52.439Z
---

# Corrective osteotomy module in canine hindlimb

**Topic ID**: 48500
**Date**: 2026-10-13
**URL**: https://discourse.slicer.org/t/corrective-osteotomy-module-in-canine-hindlimb/48500

---

## Post #1 by @doggydoc (2026-10-13 18:49 UTC)

<h2><a name="p-136351-doggybone-veterinary-corrective-osteotomy-tool-1" class="anchor" href="#p-136351-doggybone-veterinary-corrective-osteotomy-tool-1" aria-label="Heading link"></a><strong>DoggyBone – Veterinary Corrective Osteotomy Tool</strong></h2>
<p>Hi everyone,</p>
<p>first of all, I would like to thank the Slicer community for providing such a powerful platform and for all the knowledge and support available through this forum.</p>
<p>I would like to introduce <strong>DoggyBone</strong>, a veterinary 3D Slicer module intended for the planning of <strong>corrective osteotomies of the femur and tibia in dogs</strong>.</p>
<p>The project is based on an original 3D Slicer module developed by <strong>Dr. Juliette Burg at LMU Munich</strong> as part of her doctoral research. Her original work provided tools for the measurement and analysis of femoral and tibial axes.</p>
<p>Building on this foundation, I have modified and expanded the module considerably. In particular, I have worked on:</p>
<ul>
<li>adapting and improving the <strong>user interface and workflow</strong>,</li>
<li>extending the original bone-axis measurements into an <strong>interactive corrective osteotomy planning workflow</strong>,</li>
<li>implementing tools for planning corrections of the <strong>femur and tibia</strong>, and</li>
<li>adding functionality for the <strong>generation of patient-specific surgical guides</strong> based on the planned correction.</li>
</ul>
<p>The additional programming and development were carried out by me <strong>with the assistance of Claude</strong>, particularly for implementing and refining the Python code.</p>
<p>The module is currently still under development, and I am sure there are many aspects that could be improved—both from a programming perspective and regarding integration into the usual 3D Slicer workflow.</p>
<p>I would therefore be very grateful for <strong>feedback, suggestions, criticism, or technical input from experienced Slicer developers and users</strong>. In particular, I would appreciate advice regarding code structure, robustness, UI design, and the implementation of the osteotomy and patient-specific guide workflow.</p>
<p>My aim is to develop DoggyBone into a practical and reliable open tool for <strong>veterinary orthopedic planning</strong>, while keeping it well integrated with the philosophy and existing tools of 3D Slicer.</p>
<p>Thank you very much in advance for taking the time to have a look at the project and for any feedback you may have.</p>
<p>Best regards,<br>
<strong>Matthias</strong></p>
<aside class="onebox githubrepo" data-onebox-src="https://github.com/doggydoc/DoggyBone3D">
  <header class="source">

      <a href="https://github.com/doggydoc/DoggyBone3D" target="_blank" rel="noopener nofollow ugc">github.com</a>
  </header>

  <article class="onebox-body">
    <div class="github-row" data-github-private-repo="false">
  <img width="690" height="344" src="https://opengraph.githubassets.com/5a9d8ed95a07c5040d3f017aa732cef0/doggydoc/DoggyBone3D" class="thumbnail">

  <h3><a href="https://github.com/doggydoc/DoggyBone3D" target="_blank" rel="noopener nofollow ugc">GitHub - doggydoc/DoggyBone3D: 3D Slicer module for the canine hind limb: angle...</a></h3>

    <p><span class="github-repo-description">3D Slicer module for the canine hind limb: angle measurement, corrective osteotomy planning and patient-specific 3D-printable cutting guides. Based on BoneAngleMeter. For research use only.</span></p>
</div>

  </article>

  <div class="onebox-metadata">
    
    
  </div>

  <div style="clear: both"></div>
</aside>


---

## Post #2 by @vetlabmatch (2026-12-29 16:05 UTC)

<p>Thanks for sharing DoggyBone and building further on Dr. Burg’s axis analysis work. Having femoral and tibial axis planning packaged inside a dedicated 3D Slicer module is very useful for veterinary orthopedic teams, because most clinics otherwise bounce between generic DICOM viewers and manual caliper drawings on exported screenshots.</p>
<p>One practical question for testing across clinics: does the workflow keep patient/study metadata intact when importing CT scans exported from different veterinary PACS systems, or do users need to normalize orientation and spacing before placing landmarks? Documenting any expected DICOM series assumptions (like slice thickness or coordinate frame) in the module notes will save new surgical planners a lot of trial and error.</p>

---

## Post #3 by @doggydoc (2026-12-29 17:51 UTC)

<p>Thanks for the kind words, and for the practical question.</p>
<p>DoggyBone does not have its own DICOM importer. CT series are loaded through Slicer’s standard DICOM module, so spacing, origin and orientation come from Slicer’s reconstruction of the DICOM geometry (Image Position / Image Orientation Patient). The module works entirely in Slicer’s world (RAS) coordinates in millimetres. Landmarks, axes, cutting planes and guides therefore do not depend on how the limb was positioned in the scanner or on the voxel grid. No reorientation or resampling is needed before placing landmarks, and anisotropic voxels are fine.</p>
<p>The limb side is also not taken from the patient-position entry in the header, which is often inaccurate on veterinary scanners. It is derived from the handedness of the anatomical frame built from the placed landmarks. A wrong positioning entry can only rotate the limb, never mirror it, so it does not affect the measurements.</p>
<p>The original CT is never modified, and its DICOM metadata stays in Slicer’s subject hierarchy. The optional “Export corrected CT” writes a simulated post-correction CT as a new series in the same patient and study (same Study Instance UID and Frame of Reference UID), so it sorts next to the original in a PACS. STL exports carry no DICOM metadata, only the patient number entered in the module, which is printed on the guide label.</p>
<p>Assumptions worth knowing:</p>
<ul>
<li>The CT needs calibrated Hounsfield units, because segmentation and landmark snapping use a bone threshold in HU. Standard CT DICOM with rescale slope/intercept is fine.</li>
<li>Thin slices give better bone surfaces and therefore a better guide fit. This matters more for the patient-specific guides than for the angle measurements.</li>
<li>Gantry tilt or uneven slice spacing are handled by Slicer’s DICOM loader, which shows a warning and offers an acquisition transform. Accepting or hardening that transform is recommended before segmenting.</li>
</ul>
<p>Good point about documenting this. I’ll add a short “CT / DICOM requirements” section to the README.</p>
<p>kind regards</p>
<p>Matthias Frank</p>

---

## Post #4 by @vetlabmatch (2026-12-29 20:48 UTC)

<p>That is really helpful, thank you for breaking down the RAS coordinate handling and the DICOM export behavior. Deriving the limb side from the landmark frame instead of trusting the header entry is a smart call since veterinary scanners get that wrong surprisingly often. Adding a short note in the README about calibrated Hounsfield units and accepting the gantry tilt transform will definitely help new clinics get clean guide fits on their first pass.</p>

---
