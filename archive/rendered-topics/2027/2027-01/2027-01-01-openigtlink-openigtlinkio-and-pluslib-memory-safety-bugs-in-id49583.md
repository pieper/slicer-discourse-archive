---
topic_id: 49583
title: "OpenIGTLink, OpenIGTLinkIO and PlusLib: memory safety bugs in message receiving (not public)"
date: 2027-01-01
url: https://discourse.slicer.org/t/49583
last_bumped: 2027-01-01T21:43:07.000Z
---

# OpenIGTLink, OpenIGTLinkIO and PlusLib: memory safety bugs in message receiving (not public)

**Topic ID**: 49583
**Date**: 2027-01-01
**URL**: https://discourse.slicer.org/t/openigtlink-openigtlinkio-and-pluslib-memory-safety-bugs-in-message-receiving-not-public/49583

---

## Post #1 by @Fatih_Serdar_Cakmak (2027-01-01 21:43 UTC)

<p>Hello,</p>
<p>I am reporting memory safety bugs in the OpenIGTLink receive path that 3D Slicer uses (OpenIGTLink, OpenIGTLinkIO) and in PlusLib. I am writing here because none of the three repositories has a private reporting channel and the Slicer security policy asks for mail. If this is not the right place for the OpenIGTLink and PLUS parts, please forward it to their maintainers or tell me whom to write to.</p>
<p>Nothing here is public. I will not publish or open public issues until you say how you want to handle it.</p>
<p>What I tested</p>
<ul>
<li>OpenIGTLink master 94244fe, OpenIGTLinkIO d7f6aef, PlusLib 2f3e077, unmodified, on Linux x86-64, in a container without network.</li>
<li>Receivers: the OpenIGTLink example programs, an igtlioConnector application (as server and as client), and PlusServer (as server, and as client of a hostile upstream server). Plain TCP on loopback, no sanitizer unless stated.</li>
<li>I did not test 3D Slicer itself, Windows, or real devices.</li>
</ul>
<p>In every case the sender is an unauthenticated peer on the OpenIGTLink connection. I know the protocol has no authentication and that Slicer assumes a trusted network. I still think these are worth fixing, because one malformed message from any connected device or from a host that can reach the port is enough.</p>
<p>Most serious</p>
<ol>
<li>OpenIGTLinkIO, IMAGE sub-volume (finding 20). igtlioImageConverter::IGTLToVTKImageData copies the sub-volume into the image buffer without checking it against the image size. Heap write; the peer chooses offset, length and content. Crashes the igtlio application in both roles.</li>
<li>OpenIGTLink, body size wrap (finding 01). The 64-bit body size from the header is used before any CRC check. Heap write with peer-chosen length and content at a fixed offset. Crashes every receiver I tried.</li>
<li>PlusLib, TRACKEDFRAME (finding 25). PlusTrackedFrameMessage::UnpackContent copies a peer-sized block into a small buffer. Heap write of peer-chosen length and content. PlusServer as a client of a hostile server.</li>
<li>PlusLib, partial IMAGE (finding 26). A one-byte image body is forwarded as a 120000-byte image. A second client of PlusServer receives heap contents, including pointer-like values.</li>
<li>PlusLib, SaveConfig (finding 29). The command writes the configuration to any path the process can write, for any connected client. Filename is a documented parameter, so you may see this as a feature; I list it because no authentication is involved.</li>
</ol>
<p>Others that crash a real consumer without a sanitizer</p>
<ul>
<li>02 extended header sizes, 03 header version 3 use after free, 04 metadata size wrap, 06 COMMAND length, 07 short body, 09 POLYDATA attribute (heap write), 10 POLYDATA cells (memory exhaustion).</li>
<li>21 OpenIGTLinkIO POLYDATA vertices (heap write), 24 OpenIGTLinkIO VIDEO size.</li>
<li>27 PlusLib STRING command (NULL read and uncaught exception), 28 PlusLib GET_POINT and GET_POLYDATA (uncaught exception; reads VTK files at any path).</li>
</ul>
<p>The archive has 30 numbered directories. Each has report.md (code location, trigger, what I saw, what the sender controls), fix.patch, the exact message bytes, and repro.sh, which builds the unmodified tree, runs the inputs, applies the patch, and runs them again with a valid message as a control. The files under verify/ are my last runs of findings 01 to 10, 20, 21 and 24 to 29. Findings 11 to 19, 22 and 23 are not in that last pass; they affect only example programs or non-default builds, and their output.txt files are from earlier runs. Finding 08 showed no difference in the example receiver in my last run, and 30 did not complete there, so treat those two as unconfirmed.</p>
<p>Relation to public issues in OpenIGTLink: findings 09 and 10 are in the same function as issue 282 but in other fields, 11 is near issue 280, 19 near issue 281, and 18 is at the same place as issue 271 with another trigger. None of them is the same bug.</p>
<p>The patches are minimal bounds checks. With the OpenIGTLink patches applied the unit tests pass (63 of 63). I did not run the PlusLib or OpenIGTLinkIO test suites.</p>
<p>I can split this into separate reports, rebase the patches, or open pull requests when you want them public.</p>
<p>Regards,<br>
Fatih Serdar Cakmak</p>
<p>(Attachment openigtlink-reports.tar.gz is missing)</p>

---
