---
topic_id: 49433
title: "Warp solidify does not work"
date: 2026-12-19
url: https://discourse.slicer.org/t/49433
last_bumped: 2026-12-21T18:01:02.581Z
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

## Post #5 by @lassoan (2026-12-20 13:36 UTC)

<p>Thanks for reporting. It was due to Qt6 deprecating a signal. I’ve pushed a fix here:</p>
<aside class="onebox githubpullrequest github-onebox" data-onebox-src="https://github.com/sebastianandress/Slicer-SurfaceWrapSolidify/pull/11">
    <header class="source github-onebox__header">
  <span class="github-onebox__label" role="img" aria-label="Pull request" title="Pull request">
    <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path fill-rule="evenodd" d="M1.5 3.25a2.25 2.25 0 1 1 3 2.122v5.256a2.251 2.251 0 1 1-1.5 0V5.372A2.25 2.25 0 0 1 1.5 3.25Zm5.677-.177L9.573.677A.25.25 0 0 1 10 .854V2.5h1A2.5 2.5 0 0 1 13.5 5v5.628a2.251 2.251 0 1 1-1.5 0V5a1 1 0 0 0-1-1h-1v1.646a.25.25 0 0 1-.427.177L7.177 3.427a.25.25 0 0 1 0-.354ZM3.75 2.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm0 9.5a.75.75 0 1 0 0 1.5.75.75 0 0 0 0-1.5Zm8.25.75a.75.75 0 1 0 1.5 0 .75.75 0 0 0-1.5 0Z"></path></svg>
    <span>Pull request</span>
  </span>
    <a class="github-onebox__repo" href="https://github.com/sebastianandress/Slicer-SurfaceWrapSolidify/pull/11" target="_blank" rel="noopener">
      <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path d="M6.766 11.328c-2.063-.25-3.516-1.734-3.516-3.656 0-.781.281-1.625.75-2.188-.203-.515-.172-1.609.063-2.062.625-.078 1.468.25 1.968.703.594-.187 1.219-.281 1.985-.281.765 0 1.39.094 1.953.265.484-.437 1.344-.765 1.969-.687.218.422.25 1.515.046 2.047.5.593.766 1.39.766 2.203 0 1.922-1.453 3.375-3.547 3.64.531.344.89 1.094.89 1.954v1.625c0 .468.391.734.86.547C13.781 14.359 16 11.53 16 8.03 16 3.61 12.406 0 7.984 0 3.563 0 0 3.61 0 8.031a7.88 7.88 0 0 0 5.172 7.422c.422.156.828-.125.828-.547v-1.25c-.219.094-.5.156-.75.156-1.031 0-1.64-.562-2.078-1.609-.172-.422-.36-.672-.719-.719-.187-.015-.25-.093-.25-.187 0-.188.313-.328.625-.328.453 0 .844.281 1.25.86.313.452.64.655 1.031.655s.641-.14 1-.5c.266-.265.47-.5.657-.656"></path></svg>
      <span>sebastianandress/Slicer-SurfaceWrapSolidify</span>
    </a>
</header>


  <article class="onebox-body">
    <div class="github-row" data-github-private-repo="false">
  <div class="github-info-container">



      <h4>
        <a class="github-pull-request__title" href="https://github.com/sebastianandress/Slicer-SurfaceWrapSolidify/pull/11" title="Fix qt6 radio buttons (#11)" target="_blank" rel="noopener">Fix qt6 radio buttons (#11)</a>
      </h4>

    <div class="branches">
      <code title="master">master</code> ← <code title="lassoan:fix-qt6-radio-buttons">lassoan:fix-qt6-radio-buttons</code>
    </div>

      <div class="github-info">
        <div class="user">
          <a href="https://github.com/lassoan" target="_blank" rel="noopener">
            <img alt="" src="https://avatars.githubusercontent.com/u/307929?v=4" class="onebox-avatar-inline" width="20" height="20">
            lassoan
          </a>
        </div>

        <div class="date">
          opened <span class="discourse-local-date" data-format="ll" data-date="2026-12-20" data-time="13:34:29" data-timezone="UTC">01:34PM - 20 Dec 26 UTC</span>
        </div>

        <div class="lines" title="2 commits changed 3 files with 474 additions and 136 deletions">
          <a href="https://github.com/sebastianandress/Slicer-SurfaceWrapSolidify/pull/11/files" target="_blank" rel="noopener">
            <span class="added">+474</span>
            <span class="removed">-136</span>
          </a>
        </div>
      </div>
  </div>
</div>

  <div class="github-row">
    <p class="github-body-container">## Fix region, output and shell offset options ignored with Qt6

Reported in htt<span class="show-more-container"><a href="https://github.com/sebastianandress/Slicer-SurfaceWrapSolidify/pull/11" target="_blank" rel="noopener" class="show-more">…</a></span><span class="excerpt hidden">ps://discourse.slicer.org/t/warp-solidify-does-not-work/49433

### Problem

In Qt6-based Slicer (current preview releases), the radio buttons of the effect have no effect:

- "Split cavities" stays disabled even when "Largest cavity" is selected.
- The result always overwrites the selected segment, even when "New segment" or "Model" output is selected.
- The shell offset direction is always "inside".

The radio button groups were connected using `QButtonGroup::buttonClicked(int)`, which was deprecated in Qt 5.15 and removed in Qt6. The connection failed silently (`signal 'buttonClicked(int)' does not exist on QButtonGroup`), so the selection never reached the effect parameters and the defaults were always used.

### Changes

- **BUG:** Use `QButtonGroup::idClicked(int)`, which is available in both Qt 5.15 and Qt6.
- **ENH:** Replace the outdated, disabled self-test with tests that use synthetic phantoms (no data download, about 40 seconds in total) and enable them in CTest:
  - user interface: every radio button and checkbox updates the effect parameters and enables/disables dependent widgets (regression test for this bug)
  - region: outer surface, carve holes, largest cavity, split cavities, custom segment
  - shell: inside/outside offset, preserve cracks
  - output: selected segment, new segment, model

### Testing

Tested on Windows with Slicer built from source:

| | Without fix | With fix |
|---|---|---|
| Qt 6.12 | user interface test fails | all 9 tests pass |
| Qt 5.15 | all 9 tests pass | all 9 tests pass</span></p>
  </div>

  </article>

  <div class="onebox-metadata">
    
    
  </div>

  <div style="clear: both"></div>
</aside>


---

## Post #6 by @sandress (2026-12-21 18:01 UTC)

<p>Thank you <a class="mention" href="/u/lassoan">@lassoan</a>, the pr is merged.</p>

---
