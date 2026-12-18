---
topic_id: 49371
title: "3D volume either renders solid box or not at all"
date: 2026-12-16
url: https://discourse.slicer.org/t/49371
last_bumped: 2026-12-18T00:51:35.869Z
---

# 3D volume either renders solid box or not at all

**Topic ID**: 49371
**Date**: 2026-12-16
**URL**: https://discourse.slicer.org/t/3d-volume-either-renders-solid-box-or-not-at-all/49371

---

## Post #1 by @zechariahcrogers (2026-12-16 20:47 UTC)

<p>Hello!</p>
<p>I am just starting out with 3D Slicer and am using version 5.12.0. I tried looking for others with this issue but the proposed solutions don’t seem to fix my problem. I’m trying to render a volume from a TIFF stack with a scalar range of 0-65535 with pretty much anything under 4400 being background. I’ve tried using thresholds, shift, and the manual scalar opacity mapping functions and either get a solid box where the background renders or nothing at all. I’ve also tried RescaleIntensityImageFilter with the range of 0-5000 but the new volume doesn’t behave any differently. Please Help.</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/7/9/791b5adfac3407e8a18fabbc4eb13005628fe21f.jpeg" data-download-href="/uploads/short-url/hhmnFdaNDguMZxf51eijEv469X1.jpeg?dl=1" title="Screenshot (51)" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/7/9/791b5adfac3407e8a18fabbc4eb13005628fe21f_2_690x388.jpeg" alt="Screenshot (51)" data-base62-sha1="hhmnFdaNDguMZxf51eijEv469X1" width="690" height="388" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/7/9/791b5adfac3407e8a18fabbc4eb13005628fe21f_2_690x388.jpeg, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/7/9/791b5adfac3407e8a18fabbc4eb13005628fe21f_2_1035x582.jpeg 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/7/9/791b5adfac3407e8a18fabbc4eb13005628fe21f_2_1380x776.jpeg 2x" data-dominant-color="7B7A81"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">Screenshot (51)</span><span class="informations">1920×1080 230 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/8/7/876f165dc5ef1700d6e3ac64404c6f922f2a816b.jpeg" data-download-href="/uploads/short-url/jk6sEjibV90OAFeB0tLYfZBh7Pd.jpeg?dl=1" title="Screenshot (44)" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/8/7/876f165dc5ef1700d6e3ac64404c6f922f2a816b_2_690x388.jpeg" alt="Screenshot (44)" data-base62-sha1="jk6sEjibV90OAFeB0tLYfZBh7Pd" width="690" height="388" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/8/7/876f165dc5ef1700d6e3ac64404c6f922f2a816b_2_690x388.jpeg, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/8/7/876f165dc5ef1700d6e3ac64404c6f922f2a816b_2_1035x582.jpeg 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/8/7/876f165dc5ef1700d6e3ac64404c6f922f2a816b_2_1380x776.jpeg 2x" data-dominant-color="797980"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">Screenshot (44)</span><span class="informations">1920×1080 228 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>

---

## Post #2 by @muratmaga (2026-12-16 21:20 UTC)

<p>Please review <a href="https://github.com/SlicerMorph/Tutorials/tree/main/Slicer_Modules/Volume_Rendering" class="inline-onebox" rel="noopener nofollow ugc">Tutorials/Slicer_Modules/Volume_Rendering at main · SlicerMorph/Tutorials · GitHub</a></p>

---

## Post #3 by @Esteban_Barreiro (2026-12-17 00:23 UTC)

<p>Did you try (1) centering the 3d view, and (2) set it to Ortographic Projection?</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/f/8/f8bba905d399529387aa7c2ade26095f49290cbc.png" data-download-href="/uploads/short-url/zuotjNtXX4emkj7Kj6dJCl6dVPC.png?dl=1" title="Captura de pantalla 2026-12-16 212324" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/f/8/f8bba905d399529387aa7c2ade26095f49290cbc.png" alt="Captura de pantalla 2026-12-16 212324" data-base62-sha1="zuotjNtXX4emkj7Kj6dJCl6dVPC" width="532" height="416"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">Captura de pantalla 2026-12-16 212324</span><span class="informations">532×416 62 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>

---

## Post #4 by @blenser4 (2026-12-18 00:51 UTC)

<p>Centering the 3D view is a good first check, and I would also try a different volume rendering preset before changing other settings. A solid box often means the transfer function is making the background opaque, so a preset with more transparency can quickly confirm that.</p>

---
