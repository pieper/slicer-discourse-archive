---
topic_id: 49196
title: "Prevent Output selector from falling back to an existing model when deleting the result in Combine Models, Dynamic Modeler, and Surface Toolbox"
date: 2026-12-01
url: https://discourse.slicer.org/t/49196
last_bumped: 2026-12-02T16:05:23.718Z
---

# Prevent Output selector from falling back to an existing model when deleting the result in Combine Models, Dynamic Modeler, and Surface Toolbox

**Topic ID**: 49196
**Date**: 2026-12-01
**URL**: https://discourse.slicer.org/t/prevent-output-selector-from-falling-back-to-an-existing-model-when-deleting-the-result-in-combine-models-dynamic-modeler-and-surface-toolbox/49196

---

## Post #1 by @Esteban_Barreiro (2026-12-01 02:23 UTC)

<p>Hi everyone,</p>
<p>I wanted to bring up a UI behavior that can easily lead to accidental data loss during iterative mesh workflows in <strong>Combine Models</strong>, <strong>Dynamic Modeler</strong>, and <strong>Surface Toolbox</strong>.</p>
<p><strong>Current behavior:</strong> After running an operation in any of these modules, if the user deletes the newly generated <code>Output</code> model from the scene, the <code>Output</code> node selector automatically falls back to another existing model in the scene (typically the last one available). If the user runs another operation without noticing and manually changing the <code>Output</code> selector, an existing model they intended to keep gets overwritten.</p>
<p><strong>Proposed behavior:</strong> When the output model of an operation is deleted in these modules, the <code>Output</code> selector should not default to an existing model node:</p>
<ul>
<li>
<p><strong>Preferred option:</strong> Leave the <code>Output</code> selector empty (<code>None</code>) so the user explicitly selects or creates a destination node, or</p>
</li>
<li>
<p><strong>Alternative option:</strong> Automatically create a new model node with the next sequential index after the highest existing numbered model (for example, if <code>Model_1</code> and <code>Model_2</code> exist in the scene, automatically create <code>Model_3</code>), ensuring an existing model is never overwritten.</p>
</li>
</ul>
<p>How do you see this fitting into iterative mesh workflows? Would leaving <code>Output</code> as <code>None</code> or auto-creating the next sequential model be safer and more intuitive?</p>

---

## Post #2 by @muratmaga (2026-12-01 15:53 UTC)

<p>Yep, I have suffered from this problem. I can’t remember what else, but I have seen this behavior in other output selectors as well.</p>
<p>This (never default to overwriting an existing node) might actually be a useful AI agent direction/requirement for Slicer development. <a class="mention" href="/u/ebrahim">@ebrahim</a></p>

---

## Post #3 by @mau_igna_06 (2026-12-01 22:57 UTC)

<p>Any requirement from core-devs on how the PR should look like?</p>

---

## Post #4 by @Esteban_Barreiro (2026-12-02 12:43 UTC)

<p>I have filed two issues in the respective repositories to follow up on this:</p>
<ul>
<li><strong>Dynamic Modeler</strong> &amp; <strong>Surface Toolbox</strong>: <a href="https://github.com/Slicer/SlicerSurfaceToolbox/issues/90" rel="noopener nofollow ugc">Prevent output model selector from falling back to an existing node when deleting the result in Dynamic Modeler and Surface Toolbox · Issue #90 · Slicer/SlicerSurfaceToolbox</a></li>
<li><strong>Combine Models</strong>: <a href="https://github.com/PerkLab/SlicerSandbox/issues/56" class="inline-onebox" rel="noopener nofollow ugc">[CombineModels] Prevent output model selector from falling back to an existing node when deleting the result · Issue #56 · PerkLab/SlicerSandbox · GitHub</a></li>
</ul>

---

## Post #5 by @mikebind (2026-12-02 16:05 UTC)

<p>I am in favor of changing this behavior too. I would prefer dropping back to None rather than to a newly created blank node.</p>

---
