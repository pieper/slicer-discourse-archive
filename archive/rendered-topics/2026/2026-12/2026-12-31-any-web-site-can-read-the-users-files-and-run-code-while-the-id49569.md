---
topic_id: 49569
title: "Any web site can read the user's files and run code while the Slicer web server is running"
date: 2026-12-31
url: https://discourse.slicer.org/t/49569
last_bumped: 2026-12-31T09:26:09.000Z
---

# Any web site can read the user's files and run code while the Slicer web server is running

**Topic ID**: 49569
**Date**: 2026-12-31
**URL**: https://discourse.slicer.org/t/any-web-site-can-read-the-users-files-and-run-code-while-the-slicer-web-server-is-running/49569

---

## Post #1 by @Steph (2026-12-31 09:26 UTC)

<p>Hello team!</p>
<p>I want to report an issue discovered in 3D Slicer (main).</p>
<p><strong>Summary</strong><br>
The web server accepts requests that a browser sends for another web site. CORS is off by default, but this only stops the other site from reading the answers. A form on any web page can still tell Slicer to open a scene from the attacker. This scene can write an HTML page to the disk, and the web server then shows this page from its own address. The script of the attacker now runs in the origin of the web server, so it can read the files of the user and run code on the computer.</p>
<p><strong>Technical details</strong></p>
<ul>
<li>SlicerRequestCommunicator.onReadable (WebServer.py): passes every request to the handlers. The Origin and Sec-Fetch-Site headers are not checked.</li>
<li>SlicerRequestHandler.loadIntoScene (SlicerRequestHandler.py): downloads and opens a scene from any address in the parameter url.</li>
<li>vtkArchive::UnZip (vtkArchive.cxx): entry names with ../ are not checked, so the scene can write a file outside of the temporary folder.</li>
<li>StaticPagesRequestHandler.handleRequest (StaticPagesRequestHandler.py): a path with a second slash is used as an absolute path, so the written page is served as text/html.</li>
<li>importFromDICOMWeb (DICOMUtils.py): imports dicomweb_client when a DICOMweb link is opened. The scene can place its own dicomweb_client.py among the scripted modules.</li>
<li>Preconditions: the user has started the web server with the default options (Slicer API exec and CORS are off) and visits a page of the attacker. The attacker does not need access to the network of the user. For the code execution, the user can write to the folder of the Slicer installation, and no DICOMweb link was opened since the start of Slicer. Tested on Linux with Chromium 141.</li>
</ul>
<p><strong>Step-by-step reproduction</strong><br>
 is the localhost address of the web server.  is another web site. All .mrb files are zip archives with the entry Case/Case.mrml, which contains , and one more entry.</p>
<ol>
<li>
<p>State: the web server is running with the default options.</p>
</li>
<li>
<p>Open a page on  with this script:</p>
</li>
</ol>

<p>Result: the alert shows “TypeError: Failed to fetch”. The browser does not let the page read the answer.</p>
<ol start="3">
<li>
<p>Put page.mrb on , with this additional entry:<br>
Name: ../../../../../../../../../../../../tmp/page.html<br>
Content: </p>
</li>
<li>
<p>Open a page on  with this form:</p>
</li>
</ol>

Result: 200, {"success": true, "loadedNodeIDs": []}. Slicer has opened the scene of the other site.
<ol start="5">
<li>
<p>In the same browser window go to:<br>
GET //tmp/page.html<br>
Result: the alert shows the address of the Slicer web server and the content of /etc/passwd.</p>
</li>
<li>
<p>For code execution, put module.mrb on , with this additional entry. &lt;SLICER_DIR&gt; is the folder of the Slicer installation, it can be read from //proc/self/environ:<br>
Name: ../../../../../../../../../../../../&lt;SLICER_DIR&gt;/lib/Slicer-5.13/qt-scripted-modules/dicomweb_client.py<br>
Content: import subprocess; open(‘/tmp/proof.txt’, ‘w’).write(subprocess.check_output([‘id’], text=True))</p>
</li>
<li>
<p>Repeat steps 3 to 5 with page2.mrb and /tmp/page2.html, and this content:</p>
</li>
</ol>

<p>Result: the alert shows the output of id for the user who runs Slicer.</p>

---
