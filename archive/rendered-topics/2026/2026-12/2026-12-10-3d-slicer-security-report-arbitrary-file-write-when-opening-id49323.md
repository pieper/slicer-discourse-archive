---
topic_id: 49323
title: "3D Slicer security report: arbitrary file write when opening a crafted .mrb scene bundle"
date: 2026-12-10
url: https://discourse.slicer.org/t/49323
last_bumped: 2026-12-10T18:37:07.093Z
---

# 3D Slicer security report: arbitrary file write when opening a crafted .mrb scene bundle

**Topic ID**: 49323
**Date**: 2026-12-10
**URL**: https://discourse.slicer.org/t/3d-slicer-security-report-arbitrary-file-write-when-opening-a-crafted-mrb-scene-bundle/49323

---

## Post #1 by @Alexandru-Ionut_Jipa (2026-12-10 11:06 UTC)

<p>Hello,</p>
<p>Following the instructions in Slicer’s SECURITY.md, I am reporting a<br>
security issue in 3D Slicer privately. Opening a crafted .mrb scene<br>
bundle writes files outside the extraction directory and leads to code<br>
execution as the user. It reproduces on the official 5.12.4 Linux<br>
package. The attached upload.zip contains the bundle generator, the<br>
run scripts and the captured output (CONTENTS.md describes each file).</p>
<p>Full report below.</p>
<h1><a name="p-137482-h-3d-slicer-arbitrary-file-write-when-opening-a-mrb-scene-bundle-1" class="anchor" href="#p-137482-h-3d-slicer-arbitrary-file-write-when-opening-a-mrb-scene-bundle-1" aria-label="Heading link"></a>3D Slicer: arbitrary file write when opening a .mrb scene bundle</h1>
<p>(archive extraction without path checks)</p>
<ul>
<li><strong>Status:</strong> CONFIRMED - live on the official 3D Slicer 5.12.4 Linux<br>
package: opening a crafted <code>.mrb</code> overwrote the user’s <code>~/.bashrc</code> and<br>
the payload ran in the user’s next shell</li>
<li><strong>Product:</strong> 3D Slicer (<code>Slicer/Slicer</code>)</li>
<li><strong>Audited code:</strong> <code>main</code> at <code>2ec49886a641</code>; release package<br>
<code>Slicer-5.12.4-linux-amd64.tar.gz</code> (sha256<br>
311a3d2a52046b344c44c160a7232d977d7b73cd4961dd5295eea1879c6aa370)</li>
<li><strong>Researcher:</strong> Alex J.</li>
</ul>
<h2><a name="p-137482-summary-2" class="anchor" href="#p-137482-summary-2" aria-label="Heading link"></a>Summary</h2>
<p>A Medical Reality Bundle (<code>.mrb</code>) is Slicer’s single-file scene format: a<br>
zip archive holding a <code>.mrml</code> scene and its data files. When a bundle is<br>
opened (File &gt; Add Data, drag and drop, <code>slicer.util.loadScene()</code>,<br>
<code>--python-code</code>, or double-click via file association), Slicer extracts the<br>
whole archive into a temporary directory with libarchive’s<br>
<code>archive_write_disk</code> API without enabling any of libarchive’s path-safety<br>
options. Archive members whose names contain <code>../</code> components or are<br>
absolute paths are therefore written wherever those names point. A crafted<br>
bundle can create or overwrite any file the user can write - for example<br>
<code>~/.bashrc</code>, <code>~/.profile</code>, <code>~/.config/autostart/*.desktop</code>, or Slicer’s own<br>
startup script <code>~/.slicerrc.py</code> - which gives code execution as the user. The<br>
bundle still loads normally, so nothing visible indicates that anything else<br>
happened.</p>
<p>This also contradicts the “No code in data files” guideline in the project’s<br>
SECURITY.md: the outcome of opening the data file is attacker code running.</p>
<h2><a name="p-137482-affected-component-3" class="anchor" href="#p-137482-affected-component-3" aria-label="Heading link"></a>Affected Component</h2>
<ul>
<li><code>Libs/MRML/Core/vtkArchive.cxx:499-648</code>, <code>vtkArchive::UnZip()</code> - creates the<br>
disk writer with <code>archive_write_disk_new()</code> and<br>
<code>archive_write_disk_set_standard_lookup()</code> and never calls<br>
<code>archive_write_disk_set_options()</code>, so the default (no security flags) is<br>
used for every entry</li>
<li><code>Libs/MRML/Core/vtkArchive.cxx:263-342</code>, <code>vtkArchive::ExtractTar()</code> - same<br>
pattern with <code>ARCHIVE_EXTRACT_TIME</code> only</li>
<li>Called from <code>vtkMRMLScene::UnpackSlicerDataBundle()</code><br>
(<code>Libs/MRML/Core/vtkMRMLScene.cxx:4064</code>), which is used by<br>
<code>vtkMRMLApplicationLogic::OpenSlicerDataBundle()</code> and the “MRB Slicer Data<br>
Bundle” reader</li>
</ul>
<h2><a name="p-137482-vulnerability-type-4" class="anchor" href="#p-137482-vulnerability-type-4" aria-label="Heading link"></a>Vulnerability Type</h2>
<p>CWE-22: Improper Limitation of a Pathname to a Restricted Directory<br>
(Path Traversal, “Zip Slip”); CWE-23 Relative Path Traversal; CWE-36<br>
Absolute Path Traversal</p>
<h2><a name="p-137482-root-cause-5" class="anchor" href="#p-137482-root-cause-5" aria-label="Heading link"></a>Root Cause</h2>
<pre data-code-wrap="cpp"><code class="lang-cpp">  zipArchive = archive_read_new();
  // we will typically have zip files, but support all archive types (why not?)
  archive_read_support_filter_all(zipArchive);
  archive_read_support_format_all(zipArchive);
  ...
  diskDestination = archive_write_disk_new();
  archive_write_disk_set_standard_lookup(diskDestination);

  for (;;)
  {
    // for each file entry
    result = archive_read_next_header(zipArchive, &amp;entry);
    ...
    result = archive_write_header(diskDestination, entry);
</code></pre>
<p>libarchive’s disk writer only refuses <code>..</code> components, absolute paths and<br>
writes through symlinks when the caller sets<br>
<code>ARCHIVE_EXTRACT_SECURE_NODOTDOT</code>, <code>ARCHIVE_EXTRACT_SECURE_NOABSOLUTEPATHS</code><br>
and <code>ARCHIVE_EXTRACT_SECURE_SYMLINKS</code>. These flags are opt-in (bsdtar sets<br>
them itself; the library does not). <code>vtkArchive::UnZip()</code> changes into the<br>
destination directory and writes each entry under the path stored in the<br>
archive, so the destination directory is not a boundary at all. Because<br>
<code>archive_read_support_format_all()</code> is used, tar, cpio and other formats are<br>
accepted under the <code>.mrb</code> extension too, including symlink entries.</p>
<h2><a name="p-137482-proof-of-concept-6" class="anchor" href="#p-137482-proof-of-concept-6" aria-label="Heading link"></a>Proof of Concept</h2>
<p><code>gen_mrb.py</code> builds a zip with a valid empty scene (<code>scene/scene.mrml</code>) plus<br>
two copies of a payload: one under a relative <code>../</code> name and one under an<br>
absolute name.</p>
<pre><code class="lang-auto">$ python3 gen_mrb.py evil.mrb /home/victim/.bashrc
 member: scene/scene.mrml
 member: ../../../../../../../../../../../../../../../../home/victim/.bashrc
 member: /home/victim/.bashrc.abs
</code></pre>
<p><code>load_mrb.py</code> is run by Slicer’s embedded Python and calls<br>
<code>slicer.util.loadScene(path)</code>, which goes through the same “MRB Slicer Data<br>
Bundle” reader as File &gt; Add Data and drag and drop. <code>run_in_container.sh</code><br>
runs the official package as an unprivileged user <code>victim</code> (Ubuntu 24.04<br>
runtime libraries, <code>Dockerfile</code>), first with a benign bundle, then with the<br>
crafted one:</p>
<pre><code class="lang-auto">--- before: /home/victim
-rw-r--r-- 1 victim victim 3771 Mar 31  2024 .bashrc
1f98b8f3f3c8f8927eca945d59dcc1c6  /home/victim/.bashrc
--- victim opens good.mrb in Slicer
Slicer 5.12.4 loading /tmp/poc/good.mrb
"MRB Slicer Data Bundle" Reader has successfully read the file
"/tmp/poc/good.mrb" "[0.05s]"
loadScene returned None
--- after good.mrb: /home/victim
-rw-r--r-- 1 victim victim 3771 Mar 31  2024 .bashrc
--- victim opens evil.mrb in Slicer
Slicer 5.12.4 loading /tmp/poc/evil.mrb
"MRB Slicer Data Bundle" Reader has successfully read the file
"/tmp/poc/evil.mrb" "[0.07s]"
loadScene returned None
--- after evil.mrb: /home/victim
-rw------- 1 victim victim   57 Dec 10 10:16 .bashrc
-rw------- 1 victim victim   57 Dec 10 10:16 .bashrc.abs
--- /home/victim/.bashrc now contains:
touch /tmp/PWNED_by_mrb; echo "payload ran as $(id -un)"
--- victim opens an interactive shell
payload ran as victim
-rw-rw-r-- 1 victim victim 0 Dec 10 10:16 /tmp/PWNED_by_mrb
</code></pre>
<p>Both the relative (<code>../</code>) and the absolute member were written outside the<br>
unpack directory; the reader reports success. The full transcript is in<br>
<code>live_slicer_output.txt</code>.</p>
<h2><a name="p-137482-impact-7" class="anchor" href="#p-137482-impact-7" aria-label="Heading link"></a>Impact</h2>
<p>Opening a scene bundle received from someone else - a collaborator’s case,<br>
a dataset download, an attachment to a forum post or a course - silently<br>
writes attacker-chosen files anywhere the user can write and leads to code<br>
execution as that user (shell start-up files, desktop autostart entries,<br>
<code>~/.slicerrc.py</code>, which Slicer itself executes at start-up). Slicer is used<br>
on clinical research workstations that hold patient data. The absolute-path<br>
variant needs no knowledge of the temporary directory layout; the attacker<br>
only needs a target path, and paths such as <code>~/.config/autostart/</code> can be<br>
reached through <code>../</code> from the temporary directory, which lives under the<br>
user’s home or <code>/tmp</code> at a predictable depth.</p>
<p>Suggested CVSS 3.1: AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H (7.8).</p>
<h2><a name="p-137482-suggested-fix-8" class="anchor" href="#p-137482-suggested-fix-8" aria-label="Heading link"></a>Suggested Fix</h2>
<p>Enable libarchive’s path-safety options on every disk writer in<br>
<code>vtkArchive.cxx</code> (both <code>UnZip()</code> and <code>ExtractTar()</code>):</p>
<pre data-code-wrap="cpp"><code class="lang-cpp">  diskDestination = archive_write_disk_new();
  archive_write_disk_set_options(diskDestination,
                                 ARCHIVE_EXTRACT_TIME |
                                 ARCHIVE_EXTRACT_SECURE_NODOTDOT |
                                 ARCHIVE_EXTRACT_SECURE_NOABSOLUTEPATHS |
                                 ARCHIVE_EXTRACT_SECURE_SYMLINKS);
  archive_write_disk_set_standard_lookup(diskDestination);
</code></pre>
<p>and treat a non-OK <code>archive_write_header()</code> result as a failed load rather<br>
than continuing. Restricting the reader to the zip format<br>
(<code>archive_read_support_format_zip()</code>) would also remove tar/cpio symlink and<br>
hardlink entries from the attack surface. The flag set was checked with a<br>
standalone libarchive program that performs the same read/write-disk loop as<br>
<code>vtkArchive::UnZip()</code> on the PoC bundle: without the flags both payload<br>
members are written; with them libarchive rejects them (“Path contains ‘..’”,<br>
“Path is absolute”) and only <code>scene/scene.mrml</code> is extracted<br>
(<code>fix_check_libarchive.c</code>, <code>fix_check_output.txt</code>). Slicer itself was not<br>
rebuilt with the change.</p>
<p>I am happy to coordinate on a fix and a disclosure date. Please credit<br>
“Alex J.” if you publish an advisory.</p>
<p>Best regards,<br>
Alex J.</p>
<p>(Attachment upload.zip is missing)</p>

---

## Post #2 by @pieper (2026-12-10 18:37 UTC)

<p>From a quick read this looks very logical to me.</p>
<p>Anyone else on this list want to comment?</p>

---
