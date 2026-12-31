---
topic_id: 49568
title: "Opening a scene file (.mrb) from someone else runs their code on the user's computer"
date: 2026-12-31
url: https://discourse.slicer.org/t/49568
last_bumped: 2026-12-31T09:25:57.000Z
---

# Opening a scene file (.mrb) from someone else runs their code on the user's computer

**Topic ID**: 49568
**Date**: 2026-12-31
**URL**: https://discourse.slicer.org/t/opening-a-scene-file-mrb-from-someone-else-runs-their-code-on-the-users-computer/49568

---

## Post #1 by @Steph (2026-12-31 09:25 UTC)

<p>Hello team!</p>
<p>I want to report an issue discovered in 3D Slicer (main).</p>
<p><strong>Summary</strong><br>
When Slicer opens a .mrb file, it unpacks it into a temporary folder. The names of the entries in the archive are not checked, so an entry with ../ in its name is written outside of this folder. An attacker can use this to write .slicerrc.py into the home folder of the user, and Slicer runs this file at start. The path is relative, so the attacker does not need to know the user name. The attacker gets code execution as the user who opens the scene.</p>
<p><strong>Technical details</strong></p>
<ul>
<li>vtkArchive::UnZip (vtkArchive.cxx): the entry name goes to archive_write_header as it is. There is no check for ../ and no ARCHIVE_EXTRACT_SECURE_* option is set.</li>
<li>vtkMRMLScene::UnpackSlicerDataBundle (vtkMRMLScene.cxx): calls UnZip for every .mrb file.</li>
<li>loadSlicerRCFile (slicerqt.py): runs .slicerrc.py from the home folder.</li>
<li>qSlicerCoreApplication::handleCommandLineArguments (qSlicerCoreApplication.cxx): the start-up script runs after the file from the command line is loaded. So the code runs at once when Slicer is started with the scene file.</li>
<li>Preconditions: the user opens a scene file from the attacker. Default settings, tested on Linux.</li>
</ul>
<p><strong>Step-by-step reproduction</strong></p>
<ol>
<li>
<p>State: there is no .slicerrc.py in the home folder of the user.</p>
</li>
<li>
<p>Create ordinary.mrb, a zip archive with one entry:<br>
Case/Case.mrml with the content <br>
Start Slicer with this file.<br>
Result: the scene opens. No file is created in the home folder.</p>
</li>
<li>
<p>Create case.mrb, the same archive with one more entry:<br>
Name: ../../../../../.slicerrc.py<br>
Content: import subprocess; open(‘/tmp/proof.txt’, ‘w’).write(subprocess.check_output([‘id’], text=True))</p>
</li>
<li>
<p>Start Slicer with case.mrb.<br>
Result: the scene opens as before. ~/.slicerrc.py now exists, and /tmp/proof.txt contains the output of id for the user.</p>
</li>
<li>
<p>Delete both files, start Slicer without a file and open case.mrb in the running application.<br>
Result: ~/.slicerrc.py exists again. /tmp/proof.txt does not exist yet.</p>
</li>
<li>
<p>Close Slicer and start it again without a file.<br>
Result: /tmp/proof.txt contains the output of id.</p>
</li>
</ol>

---
