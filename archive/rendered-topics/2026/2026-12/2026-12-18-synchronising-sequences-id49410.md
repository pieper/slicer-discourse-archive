---
topic_id: 49410
title: "Synchronising Sequences"
date: 2026-12-18
url: https://discourse.slicer.org/t/49410
last_bumped: 2026-12-19T01:40:56.001Z
---

# Synchronising Sequences

**Topic ID**: 49410
**Date**: 2026-12-18
**URL**: https://discourse.slicer.org/t/synchronising-sequences/49410

---

## Post #1 by @coffee (2026-12-18 11:21 UTC)

<p>Hello!</p>
<p>I have loaded in a DICOM image as a Volume Sequence and made two segmentation nodes. When I saved the whole scene, it created the following list of files:</p>
<p>scene.mrml<br>
image_FFS4.nrrd (*not sure what this is)<br>
image.seq.nrrd<br>
Sequence1.seg.nrrd<br>
Sequence1.mrb<br>
Sequence2.seg.nrrd<br>
Sequence2.mrb</p>
<p>The issue is when try to load back in some of these without using the full scene.mrml file. When Sequence1.mrb and Sequence2.mrb are loaded in from the Data dialogue, they end up creating separate Sequence browsers and I am unable to play both segmentations at the same time.</p>
<p>How can I synchronise these Sequences back together?</p>
<p>Thank you.</p>

---

## Post #2 by @lassoan (2026-12-18 18:44 UTC)

<p>You can add all <em>sequence</em> nodes to one <em>sequence browser</em> node. Those will be all replayed in sync. You can remove the other sequence browser node.</p>

---

## Post #3 by @coffee (2026-12-18 19:29 UTC)

<p>Thank you for the response. I’ve spent quite some time trying to do exactly that before writing, but have been held back by the menu interface. I have figured it out now, below are the steps if anyone is looking for the answer:</p>
<ol>
<li>
<p>Go to the Sequence module</p>
</li>
<li>
<p>Under the Sequence Browser pull-down menu, create a new browser (let’s call it SequenceBrowser)</p>
</li>
<li>
<p>Under the Synchronised nodes tab, use the pull-down menu to select each individual browser in turn, clicking the + button after each</p>
<p>Now I have a follow-up question. When I returned to the Data module to delete the individual Sequence browsers I wasn’t able to remove them completely. It seems to leave behind the first frame (?) – I thought it was because the ‘save’ box wasn’t ticked in the browser setting, but even when I corrected for this it leaves behind a browser that appears and disappears through the time steps. What am I doing wrong?</p>
</li>
</ol>

---

## Post #4 by @mikebind (2026-12-19 01:05 UTC)

<p>I expect what you are seeing is that the proxy node remains in the scene after the sequence browser node is removed.  The behavior of sequence nodes, browser nodes, and proxy nodes can be confusing in a MRML scene.  A browser node copies the data from a frame of a sequence node into a proxy node.  When the current frame index of the browser node is changed, then the corresponding data is copied from the sequence node into the proxy node.  The proxy node is a normal (non-sequence) node that you can interact with just like any other node in the scene, but the data inside that node is changed when the browser current index changes (for example, during playback). The proxy node shows up in the normal subject hierarchy list in the Data module.  If you try to delete a proxy node while the sequence and browser node still exist, it may appear like you can’t delete it, because a new proxy node will be created to replace it (otherwise there is no way to see the image or data from the sequence node). If you delete the browser node, sequences become unreachable and there is no way to see what is inside them anymore. If you load a saved sequence from a file, a browser node and then proxy node are automatically created for that reason.  If you want to remove a sequence and everything associated with it from the scene (but don’t want to clear the whole scene), the order of deletion which works is: 1) Delete the sequence node, 2) Delete the sequence browser (optional, OK to leave it if there are other sequences linked to it which you are not deleting, harmless in any case), and 3) Delete the proxy node.  Since the associated sequence node no longer exists, the proxy node will not reappear when you delete it this time.</p>

---

## Post #5 by @blenser4 (2026-12-19 01:40 UTC)

<p>Once you have the single browser set up, I would save the whole thing as a scene bundle (.mrb) so those relationships reload together instead of rebuilding them from the separate files. It is worth reopening that saved copy and checking playback before deleting the originals, just to be sure nothing was missed.</p>

---
