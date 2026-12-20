---
topic_id: 49433
title: "Warp solidify does not work"
date: 2026-12-19
url: https://discourse.slicer.org/t/49433
last_bumped: 2026-12-20T01:41:01.926Z
---

# Warp solidify does not work

**Topic ID**: 49433
**Date**: 2026-12-19
**URL**: https://discourse.slicer.org/t/warp-solidify-does-not-work/49433

---

## Post #1 by @philippepellerin (2026-12-19 10:03 UTC)

<p>After having failed to operate warp solidify with the first release of Slicer running under Mac Silicone arm64, (for endocranial volume segmentation, I tried again with the  5.13.0-2026-12-13. I still have an issue.</p>
<p>I use  Warp Solidify on the skull segment ; I set it to the largest quality, set split cavities to 18 to avoid getting the orbital cavity at the same time as the endocranial, and I tick the new segment box; then I get a perfect segment. I have done a lot of it in my research.</p>
<p>With the new releases, the option to set the “split cavities” is not available; it stays grey and does not work. Even after selecting the “new segment” option, the result is an overwritten skull segment that includes the skull and orbital cavities.</p>
<p>It is a problem for me since I am writing a publication where I describe the steps to calculate the endocranial volume with 3DSlicer.</p>
<p>At the same time the last stable release works perfectly.</p>
<p>Merry Christmas.</p>

---

## Post #2 by @ambersutton4 (2026-12-19 14:00 UTC)

<p>One thing worth checking: in Wrap Solidify, the “split cavities” option only becomes active when the region is set to “Largest cavity”. If the new build resets the region to “Outer surface” by default, that would explain the greyed-out control, and also why it overwrites the skull segment instead of creating the cavity. If it stays grey even with “Largest cavity” selected, that sounds like a regression in the preview build, and it’d be worth opening an issue on the SurfaceWrapSolidify GitHub with both version numbers. For the publication, I’d stick with the stable release and cite its exact version anyway, since preview builds change quickly. Merry Christmas! <img src="https://emoji.discourse-cdn.com/twitter/christmas_tree.png?v=16" title=":christmas_tree:" class="emoji" alt=":christmas_tree:" loading="lazy" width="20" height="20"></p>

---

## Post #3 by @philippepellerin (2026-12-19 14:53 UTC)

<p>Thanks for trying. I did select the “largest cavity” option and it stay gray. I am using the warp solidity from the very beginning. It is one of my preferate and I bless Andreas every day I use it, when it works.<br>
Thus, it is an issue tthat need some fixing.<br>
Best.</p>
<p>philippe pellerin<br>
<a href="mailto:philippepellerin@me.com">philippepellerin@me.com</a></p>

---

## Post #4 by @simplyetchedsite (2026-12-20 01:41 UTC)

<p>That extra detail helps, especially since the same workflow works in the last stable release. A regression between versions sounds more likely than a settings issue when the option stays greyed out after selecting largest cavity.</p>

---
