---
topic_id: 49570
title: "Anyone on the network can read the user's files through the Slicer web server"
date: 2026-12-31
url: https://discourse.slicer.org/t/49570
last_bumped: 2026-12-31T09:26:20.000Z
---

# Anyone on the network can read the user's files through the Slicer web server

**Topic ID**: 49570
**Date**: 2026-12-31
**URL**: https://discourse.slicer.org/t/anyone-on-the-network-can-read-the-users-files-through-the-slicer-web-server/49570

---

## Post #1 by @Steph (2026-12-31 09:26 UTC)

<p>Hello team!</p>
<p>I want to report an issue discovered in 3D Slicer (main).</p>
<p><strong>Summary</strong><br>
The static pages handler of the web server does not check that the requested file is inside its public folder. A path with a second slash is used as an absolute path of the computer, and ../ works as well. If the path is a folder, the server returns a list of its files. So anyone who can reach the web server can browse the folders of the user and read the files that the user can read, without a login.</p>
<p><strong>Technical details</strong></p>
<ul>
<li>StaticPagesRequestHandler.handleRequest (StaticPagesRequestHandler.py): removes only the first slash of the path and calls os.path.join(self.docroot, uri). With an absolute path the result is outside of docroot. There is no check of the final path before it is opened.</li>
<li>The same method returns a list with links when the path is a folder.</li>
<li>Preconditions: the user has started the web server with the default options, and the attacker can reach it over the network. Tested on Linux.</li>
</ul>
<p><strong>Step-by-step reproduction</strong><br>
The paths must be sent as they are, without normalization by the client.</p>
<ol>
<li>
<p>State: the web server is running with the default options. The user has a private file in the Documents folder. The requests come from another computer.</p>
</li>
<li>
<p>A public page:<br>
GET /index.html<br>
Result: 200, the start page of the web server.</p>
</li>
<li>
<p>A file outside of the public folder, with one slash:<br>
GET /etc/passwd<br>
Result: 404.</p>
</li>
<li>
<p>The same file with two slashes:<br>
GET //etc/passwd<br>
Result: 200, the content of /etc/passwd.</p>
</li>
<li>
<p>Find the home folder of the user:<br>
GET //proc/self/environ<br>
Result: 200, the environment of the Slicer process, with HOME.</p>
</li>
<li>
<p>List the documents of the user:<br>
GET //home//Documents<br>
Result: 200, an HTML list with the names of the files.</p>
</li>
<li>
<p>Read a file from this list:<br>
GET //home//Documents/<br>
Result: 200, the content of the private file.</p>
</li>
<li>
<p>The same without the second slash:<br>
GET /../../../../../../../../../../../../etc/passwd<br>
Result: 200, the content of /etc/passwd.</p>
</li>
</ol>

---
