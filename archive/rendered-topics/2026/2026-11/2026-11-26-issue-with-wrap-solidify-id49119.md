---
topic_id: 49119
title: "Issue with Wrap Solidify"
date: 2026-11-26
url: https://discourse.slicer.org/t/49119
last_bumped: 2026-12-21T00:09:47.749Z
---

# Issue with Wrap Solidify

**Topic ID**: 49119
**Date**: 2026-11-26
**URL**: https://discourse.slicer.org/t/issue-with-wrap-solidify/49119

---

## Post #1 by @philippepellerin (2026-11-26 14:56 UTC)

<p>Hi, I am running the 5.13.0 2026-11-16 and got an issue with the extension Wrap Solidiy in the segment editor module. The checkbox for Split cavity under the Largest Cavity option doesn’t work. If I run the wrapping, anyway, it doesn’t get only the content of the wrapping, but the wrapping as well. It doesn’t create a new segment, even when the corresponding checkbox is ticked.</p>
<p><div class="lightbox-wrapper"><a class="lightbox" href="https://us1.discourse-cdn.com/flex002/uploads/slicer/original/3X/c/f/cf5744c225b5d18a016df155aacec03e64b7c4bb.png" data-download-href="/uploads/short-url/tAdO7KRvO2rLo9aGD5ZGM5yo1cf.png?dl=1" title="image" rel="noopener nofollow ugc"><img src="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/c/f/cf5744c225b5d18a016df155aacec03e64b7c4bb_2_408x500.png" alt="image" data-base62-sha1="tAdO7KRvO2rLo9aGD5ZGM5yo1cf" width="408" height="500" srcset="https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/c/f/cf5744c225b5d18a016df155aacec03e64b7c4bb_2_408x500.png, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/c/f/cf5744c225b5d18a016df155aacec03e64b7c4bb_2_612x750.png 1.5x, https://us1.discourse-cdn.com/flex002/uploads/slicer/optimized/3X/c/f/cf5744c225b5d18a016df155aacec03e64b7c4bb_2_816x1000.png 2x" data-dominant-color="F2F3F2"><div class="meta"><svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="#far-image"></use></svg><span class="filename">image</span><span class="informations">1328×1626 299 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="#discourse-expand"></use></svg></div></a></div></p>

---

## Post #2 by @ghalvorsen_hot (2026-11-26 16:00 UTC)

<p>My workstation still has 3D Slicer 5.8 on it for cast housing scans. Have you tried Everywhere under Editable area yet?</p>

---

## Post #3 by @philippepellerin (2026-11-26 16:15 UTC)

<p>Yes I did, then I got some weird issues…</p>
<p>philippe pellerin<br>
<a href="mailto:philippepellerin@me.com">philippepellerin@me.com</a></p>

---

## Post #4 by @philippepellerin (2026-11-27 14:31 UTC)

<p>I checked the previous releases of WrapSolidity down to 5.13.0 2026-11-09, they all have the inappropriate behaviour.</p>
<p>philippe pellerin<br>
<a href="mailto:philippepellerin@me.com">philippepellerin@me.com</a></p>

---

## Post #5 by @lassoan (2026-12-20 13:41 UTC)

<p>It was due to Qt6 deprecating a signal. I’ve pushed a fix here:</p>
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

## Post #6 by @philippepellerin (2026-12-20 13:50 UTC)

<p>Many thanks to Laossan for fixing the bug, and many thanks again for this great function that I use a lot. I tried several time the “segment Endocranium” from SlicerMorph/utilities but I got every time whatever the setting , much inapropriate results.<br>
Thus I use Warp Solidify instead and I am very happy with it. Greeting for the end of year celebrations.</p>

---

## Post #7 by @muratmaga (2026-12-20 17:18 UTC)

<aside class="quote no-group" data-username="philippepellerin" data-post="6" data-topic="49119">
<div class="title">
<div class="quote-controls"></div>
<img alt="" width="24" height="24" src="https://sea2.discourse-cdn.com/flex002/user_avatar/discourse.slicer.org/philippepellerin/48/16062_2.png" class="avatar"> philippepellerin:</div>
<blockquote>
<p>segment Endocranium” from SlicerMorph/utilities but I got every time whatever the setting</p>
</blockquote>
</aside>
<p>Actually SegmentEndocranium uses WrapSurfaceSolidify under the hood, but it exposes far fewer settings, and more importantly you don’t easily see the intermediate stages of the process, which will help adjusting the parameters. Yes, at this point I see no reason for using.</p>
<p>I put together a tutorial to extract watertight skulls using the WSS, a part of the process is actually extracting the endocranial space. <a href="https://github.com/SlicerMorph/Tutorials/tree/main/WaterTightModels" class="inline-onebox" rel="noopener nofollow ugc">Tutorials/WaterTightModels at main · SlicerMorph/Tutorials · GitHub</a></p>

---

## Post #8 by @blenser4 (2026-12-21 00:09 UTC)

<p>Thanks for tracking this down to the Qt6 signal change, that explains why the region and shell options looked ignored. Seeing the intermediate stages in Wrap Solidify also makes it much easier to tell whether a setting actually took effect.</p>

---
