---
topic_id: 49196
title: "Prevent Output selector from falling back to an existing model when deleting the result in Combine Models, Dynamic Modeler, and Surface Toolbox"
date: 2026-12-01
url: https://discourse.slicer.org/t/49196
last_bumped: 2026-12-05T10:18:18.598Z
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

## Post #6 by @mau_igna_06 (2026-12-04 20:34 UTC)

<p>Ok. I did the changes on these PRs:</p><aside class="onebox githubpullrequest github-onebox" data-onebox-src="https://github.com/Slicer/SlicerSurfaceToolbox/pull/91">
    <header class="source github-onebox__header">
  <span class="github-onebox__label" role="img" aria-label="Pull request" title="Pull request">
    <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path fill-rule="evenodd" d="M1.5 3.25a2.25 2.25 0 1 1 3 2.122v5.256a2.251 2.251 0 1 1-1.5 0V5.372A2.25 2.25 0 0 1 1.5 3.25Zm5.677-.177L9.573.677A.25.25 0 0 1 10 .854V2.5h1A2.5 2.5 0 0 1 13.5 5v5.628a2.251 2.251 0 1 1-1.5 0V5a1 1 0 0 0-1-1h-1v1.646a.25.25 0 0 1-.427.177L7.177 3.427a.25.25 0 0 1 0-.354ZM3.75 2.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm0 9.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm8.25.75a.75.75 0 1 0 1.5 0 .75.75 0 0 0-1.5 0Z"></path></svg>
    <span>Pull request</span>
  </span>
    <a class="github-onebox__repo" href="https://github.com/Slicer/SlicerSurfaceToolbox/pull/91" target="_blank" rel="noopener nofollow ugc">
      <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path d="M6.766 11.328c-2.063-.25-3.516-1.734-3.516-3.656 0-.781.281-1.625.75-2.188-.203-.515-.172-1.609.063-2.062.625-.078 1.468.25 1.968.703.594-.187 1.219-.281 1.985-.281.765 0 1.39.094 1.953.265.484-.437 1.344-.765 1.969-.687.218.422.25 1.515.046 2.047.5.593.766 1.39.766 2.203 0 1.922-1.453 3.375-3.547 3.64.531.344.89 1.094.89 1.954v1.625c0 .468.391.734.86.547C13.781 14.359 16 11.53 16 8.03 16 3.61 12.406 0 7.984 0 3.563 0 0 3.61 0 8.031a7.88 7.88 0 0 0 5.172 7.422c.422.156.828-.125.828-.547v-1.25c-.219.094-.5.156-.75.156-1.031 0-1.64-.562-2.078-1.609-.172-.422-.36-.672-.719-.719-.187-.015-.25-.093-.25-.187 0-.188.313-.328.625-.328.453 0 .844.281 1.25.86.313.452.64.655 1.031.655s.641-.14 1-.5c.266-.265.47-.5.657-.656"></path></svg>
      <span>Slicer/SlicerSurfaceToolbox</span>
    </a>
</header>


  <article class="onebox-body">
    <div class="github-row" data-github-private-repo="false">
  <div class="github-info-container">



      <h4>
        <a class="github-pull-request__title" href="https://github.com/Slicer/SlicerSurfaceToolbox/pull/91" title="Default output selectors to none when node removed (#91)" target="_blank" rel="noopener nofollow ugc">Default output selectors to none when node removed (#91)</a>
      </h4>

    <div class="branches">
      <code title="master">master</code> ← <code title="mauigna06:default-output-selectors-to-none-when-node-removed">mauigna06:default-output-selectors-to-none-when-node-removed</code>
    </div>

      <div class="github-info">
        <div class="user">
          <a href="https://github.com/mauigna06" target="_blank" rel="noopener nofollow ugc">
            <img alt="" src="https://avatars.githubusercontent.com/u/19158307?v=4" class="onebox-avatar-inline" width="20" height="20">
            mauigna06
          </a>
        </div>

        <div class="date">
          opened <span class="discourse-local-date" data-format="ll" data-date="2026-12-04" data-time="20:32:27" data-timezone="UTC">08:32PM - 04 Dec 26 UTC</span>
        </div>

        <div class="lines" title="2 commits changed 6 files with 247 additions and 0 deletions">
          <a href="https://github.com/Slicer/SlicerSurfaceToolbox/pull/91/files" target="_blank" rel="noopener nofollow ugc">
            <span class="added">+247</span>
            <span class="removed">-0</span>
          </a>
        </div>
      </div>
  </div>
</div>

  <div class="github-row">
    <p class="github-body-container">See https://discourse.slicer.org/t/prevent-output-selector-from-falling-back-to-<span class="show-more-container"><a href="https://github.com/Slicer/SlicerSurfaceToolbox/pull/91" target="_blank" rel="noopener nofollow ugc" class="show-more">…</a></span><span class="excerpt hidden">an-existing-model-when-deleting-the-result-in-combine-models-dynamic-modeler-and-surface-toolbox/</span></p>
  </div>

  </article>

  <div class="onebox-metadata">
    
    
  </div>

  <div style="clear: both"></div>
</aside>
<aside class="onebox githubpullrequest github-onebox" data-onebox-src="https://github.com/PerkLab/SlicerSandbox/pull/57">
    <header class="source github-onebox__header">
  <span class="github-onebox__label" role="img" aria-label="Pull request" title="Pull request">
    <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path fill-rule="evenodd" d="M1.5 3.25a2.25 2.25 0 1 1 3 2.122v5.256a2.251 2.251 0 1 1-1.5 0V5.372A2.25 2.25 0 0 1 1.5 3.25Zm5.677-.177L9.573.677A.25.25 0 0 1 10 .854V2.5h1A2.5 2.5 0 0 1 13.5 5v5.628a2.251 2.251 0 1 1-1.5 0V5a1 1 0 0 0-1-1h-1v1.646a.25.25 0 0 1-.427.177L7.177 3.427a.25.25 0 0 1 0-.354ZM3.75 2.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm0 9.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm8.25.75a.75.75 0 1 0 1.5 0 .75.75 0 0 0-1.5 0Z"></path></svg>
    <span>Pull request</span>
  </span>
    <a class="github-onebox__repo" href="https://github.com/PerkLab/SlicerSandbox/pull/57" target="_blank" rel="noopener nofollow ugc">
      <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path d="M6.766 11.328c-2.063-.25-3.516-1.734-3.516-3.656 0-.781.281-1.625.75-2.188-.203-.515-.172-1.609.063-2.062.625-.078 1.468.25 1.968.703.594-.187 1.219-.281 1.985-.281.765 0 1.39.094 1.953.265.484-.437 1.344-.765 1.969-.687.218.422.25 1.515.046 2.047.5.593.766 1.39.766 2.203 0 1.922-1.453 3.375-3.547 3.64.531.344.89 1.094.89 1.954v1.625c0 .468.391.734.86.547C13.781 14.359 16 11.53 16 8.03 16 3.61 12.406 0 7.984 0 3.563 0 0 3.61 0 8.031a7.88 7.88 0 0 0 5.172 7.422c.422.156.828-.125.828-.547v-1.25c-.219.094-.5.156-.75.156-1.031 0-1.64-.562-2.078-1.609-.172-.422-.36-.672-.719-.719-.187-.015-.25-.093-.25-.187 0-.188.313-.328.625-.328.453 0 .844.281 1.25.86.313.452.64.655 1.031.655s.641-.14 1-.5c.266-.265.47-.5.657-.656"></path></svg>
      <span>PerkLab/SlicerSandbox</span>
    </a>
</header>


  <article class="onebox-body">
    <div class="github-row" data-github-private-repo="false">
  <div class="github-info-container">



      <h4>
        <a class="github-pull-request__title" href="https://github.com/PerkLab/SlicerSandbox/pull/57" title="Default CombineModels selector to none when node removed (#57)" target="_blank" rel="noopener nofollow ugc">Default CombineModels selector to none when node removed (#57)</a>
      </h4>

    <div class="branches">
      <code title="master">master</code> ← <code title="mauigna06:fix_combine_models_deleted_output_selection">mauigna06:fix_combine_models_deleted_output_selection</code>
    </div>

      <div class="github-info">
        <div class="user">
          <a href="https://github.com/mauigna06" target="_blank" rel="noopener nofollow ugc">
            <img alt="" src="https://avatars.githubusercontent.com/u/19158307?v=4" class="onebox-avatar-inline" width="20" height="20">
            mauigna06
          </a>
        </div>

        <div class="date">
          opened <span class="discourse-local-date" data-format="ll" data-date="2026-12-04" data-time="20:34:18" data-timezone="UTC">08:34PM - 04 Dec 26 UTC</span>
        </div>

        <div class="lines" title="1 commits changed 1 files with 106 additions and 0 deletions">
          <a href="https://github.com/PerkLab/SlicerSandbox/pull/57/files" target="_blank" rel="noopener nofollow ugc">
            <span class="added">+106</span>
            <span class="removed">-0</span>
          </a>
        </div>
      </div>
  </div>
</div>

  <div class="github-row">
    <p class="github-body-container">See https://discourse.slicer.org/t/prevent-output-selector-from-falling-back-to-<span class="show-more-container"><a href="https://github.com/PerkLab/SlicerSandbox/pull/57" target="_blank" rel="noopener nofollow ugc" class="show-more">…</a></span><span class="excerpt hidden">an-existing-model-when-deleting-the-result-in-combine-models-dynamic-modeler-and-surface-toolbox/</span></p>
  </div>

  </article>

  <div class="onebox-metadata">
    
    
  </div>

  <div style="clear: both"></div>
</aside>


---

## Post #7 by @Thibault_Pelletier (2026-12-05 05:08 UTC)

<p><a class="mention" href="/u/mau_igna_06">@mau_igna_06</a> I took a quick glance at your PR and it feels like this should be an option / property of the qMRMLNodeComboBox directly in CTK.</p>
<p>This way UI can toggle the flag when needed with one line of code (and the default can be changed for all comboboxes at once)</p>

---

## Post #8 by @lassoan (2026-12-05 05:11 UTC)

<p>I agree that if <code>None</code> option is available in the node selector then it would be reasonable to switch to that when the currently selected node is removed.</p>
<p>This behavior should not be specific to a few selected modules, but it should be consistent across all node selectors in all modules, so it should be modified in Slicer core.</p>
<p>For backward compatibility, it could be made optional, keeping the current behavior by default. But probably most users would expect the new behavior, so maybe we can just change the current behavior.</p>

---

## Post #9 by @Esteban_Barreiro (2026-12-05 10:18 UTC)

<p>Sounds great!<br>
By the way, TotalSegmentator does the same when the user delete the last segmentation created wih the extension.</p>

---
