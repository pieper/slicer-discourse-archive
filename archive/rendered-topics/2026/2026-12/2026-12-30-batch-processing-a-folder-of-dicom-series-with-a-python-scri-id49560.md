---
topic_id: 49560
title: "Batch-processing a folder of DICOM series with a Python scripted module without blocking the Slicer GUI"
date: 2026-12-30
url: https://discourse.slicer.org/t/49560
last_bumped: 2026-12-30T22:09:53.689Z
---

# Batch-processing a folder of DICOM series with a Python scripted module without blocking the Slicer GUI

**Topic ID**: 49560
**Date**: 2026-12-30
**URL**: https://discourse.slicer.org/t/batch-processing-a-folder-of-dicom-series-with-a-python-scripted-module-without-blocking-the-slicer-gui/49560

---

## Post #1 by @sjaintech (2026-12-30 17:09 UTC)

<p>We are writing a small Python scripted module for 3D Slicer that loads a folder of DICOM series one by one, runs a segmentation step, exports the result, and moves on to the next series. With a few hundred series, the GUI stays frozen until the whole loop finishes.</p>
<p>Two questions for people who have built similar batch tools:</p>
<ol>
<li>Is it better to run the batch through Slicer’s command-line mode (no main window, using --python-script), or keep the GUI and process each series with qt.QTimer.singleShot so the event loop can update the progress bar between cases?</li>
<li>To keep memory flat over long runs, what is the cleanest way to clear each loaded series afterwards: slicer.mrmlScene.Clear(0), removing specific nodes, or closing the DICOM database connection between cases?</li>
</ol>
<p>Any patterns that have worked well in practice would be very helpful.</p>

---

## Post #2 by @Madame_Papillon (2026-12-30 22:09 UTC)

<p>Hi,</p>
<p>I have worked in both ways, in a batch and one by one, so I can share what I do.</p>
<p>Large batch: I keep the main window open, but the heavy step runs as a background CLI module. A QTimer.singleShot checks the output files every 30 seconds, writes the progress to a small log file, and starts the next group when the current one is finished.</p>
<p>One by one: when I need to check each result in 3D, I run a single case, look at it, and then go to the next one.</p>
<p>For your questions:</p>
<ol>
<li>Both options can work. If your segmentation runs as normal Python code, QTimer.singleShot can update the progress bar between cases, but the GUI will still freeze during each case. If it runs as a background CLI module, the GUI stays free. If you do not need to see anything during the run, you can also work without the main window:</li>
</ol>
<p>Slicer.exe --python-script “myscript.py” --no-splash --no-main-window</p>
<ol start="2">
<li>I would call slicer.mrmlScene.Clear() at the start of each case, after the previous result has been saved. Removing specific nodes makes sense if something must stay in the scene, such as a template, but related nodes (display nodes, for example) can be left behind. Closing the DICOM database should not help much with memory, because it stores file paths and header information, not the loaded images.</li>
</ol>
<p>Best wishes,<br>
Kevser</p>

---
