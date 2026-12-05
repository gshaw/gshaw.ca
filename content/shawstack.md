---
title: shawstack
description: Gerry's agent skills, from issue to production.
hide_header: true
hide_footer: true
---

<!-- cspell:ignore shawstack sarduty redline eli5 -->

<div class="ss">

<hgroup>
  <h1>shawstack</h1>
  <h2>Agent skills, from issue to production</h2>
</hgroup>

<div class="ss-map" role="img" aria-label="Steps each to command runs: to issue files an issue and stops. to spec runs issue, spec write, spec review. to pr runs pr build, pr review. to try adds try. to merge runs pr build, pr review, merge. to ship adds deploy. to issue ship files an issue first, with no spec. to spec try and to spec ship run to spec first. With quick, each skips pr review.">
  <span></span><span class="h"><code>issue</code></span><span class="h"><code>spec write</code></span><span class="h"><code>spec review</code></span><span class="h"><code>pr build</code></span><span class="h"><code>pr review</code></span><span class="h"><code>try</code></span><span class="h"><code>merge</code></span><span class="h"><code>deploy</code></span>
  <code>to issue</code><span class="c e"><span class="d"></span></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span>
  <code>to spec</code><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span>
  <code>to pr</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span><span class="c"></span><span class="c"></span><span class="c"></span>
  <code>to try</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span><span class="c"></span><span class="c"></span>
  <code>to merge</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"></span><span class="c l e"><span class="d"></span></span><span class="c"></span>
  <code>to ship</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span>
  <code>to issue ship</code><span class="c r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span>
  <code>to spec try</code><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span><span class="c"></span><span class="c"></span>
  <code>to spec ship</code><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span>
  <span class="g"></span>
  <code>to pr quick</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c e"><span class="d"></span></span><span class="c"></span><span class="c"></span><span class="c"></span><span class="c"></span>
  <code>to try quick</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l r"></span><span class="c l e"><span class="d"></span></span><span class="c"></span><span class="c"></span>
  <code>to ship quick</code><span class="c"></span><span class="c"></span><span class="c"></span><span class="c r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span>
  <code>to spec ship quick</code><span class="c r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"><span class="d"></span></span><span class="c l r"></span><span class="c l r"></span><span class="c l r"><span class="d"></span></span><span class="c l e"><span class="d"></span></span>
</div>

<dl class="ss-cmds">
  <dt><code>to ship 1131</code></dt><dd>From issue 1131, built from its spec if it has one</dd>
  <dt><code>to ship 1140</code></dt><dd>From PR 1140, review skipped if approved</dd>
  <dt><code>to ship: idea</code></dt><dd>From the idea typed here</dd>
  <dt><code>to spec 1131: note</code></dt><dd>Revise issue 1131's spec</dd>
  <dt><code>to ship quick</code></dt><dd>Skip PR review</dd>
</dl>

<p class="ss-note"><code>to</code> starts from this thread unless given a number or an idea. <code>issue</code> or <code>spec</code> goes before any later stop: <code>to issue pr</code>, <code>to spec ship</code>. Sol reviews, or Opus when Sol is out. <code>/name</code> in Claude Code, <code>$name</code> in Codex. A repo name runs it there: <code>to ship sarduty 1131</code>. Every skill takes <code>help</code>. Say <code>stop</code> to end a run at its next step.</p>

## Plan

<dl class="ss-cmds">
  <dt><code>issue</code></dt><dd>File an issue from this thread</dd>
  <dt><code>issue &lt;link&gt;</code></dt><dd>From another thread</dd>
  <dt><code>spec write 111</code></dt><dd>Write the spec, Sol reviews, pin it</dd>
  <dt><code>spec write 111 quick</code></dt><dd>No review</dd>
  <dt><code>spec write 111: note</code></dt><dd>Next version, changed as noted</dd>
  <dt><code>spec review 111</code></dt><dd>Review the pinned spec again</dd>
  <dt><code>next</code></dt><dd>What's in flight, what to start</dd>
  <dt><code>redline</code></dt><dd>Mockups and marked screenshots</dd>
</dl>

## Build

<dl class="ss-cmds">
  <dt><code>pr build 111</code></dt><dd>Build from the spec, Sol reviews the PR</dd>
  <dt><code>pr build 111 quick</code></dt><dd>No review</dd>
  <dt><code>pr review 1126</code></dt><dd>Sol finds, this thread fixes, 3 rounds max</dd>
  <dt><code>try 1126</code></dt><dd>Run it as built, list what to click</dd>
</dl>

## Review

<dl class="ss-cmds">
  <dt><code>vet 1126</code></dt><dd>Full review, posted to the PR</dd>
  <dt><code>vet</code></dt><dd>Only what changed since the last vet</dd>
  <dt><code>vet full</code></dt><dd>The whole PR again</dd>
  <dt><code>vet stack 1126</code></dt><dd>The stack ending at 1126</dd>
  <dt><code>vet 1126 dry</code></dt><dd>Chat only; <code>post</code> sends it later</dd>
  <dt><code>fix</code></dt><dd>Fix every open finding, re-vet</dd>
  <dt><code>fix 1, 4</code></dt><dd>Just those</dd>
  <dt><code>drop 4: why</code></dt><dd>Overrule a finding</dd>
  <dt><code>later 4</code></dt><dd>Move it to a follow-up issue</dd>
</dl>

<p class="ss-note">✅ Approved · ⚠️ Should fix · 🚨 Must fix</p>

## Land

<dl class="ss-cmds">
  <dt><code>rebase 1126</code></dt><dd>Onto main with its stack, wait for CI</dd>
  <dt><code>merge 1126</code></dt><dd>Squash-merge once vet approves</dd>
  <dt><code>merge 1126 anyway</code></dt><dd>Without vet's approval</dd>
  <dt><code>ship 1126</code></dt><dd><code>merge</code>, then <code>deploy</code></dd>
  <dt><code>ship 1126 anyway</code></dt><dd>Without vet's approval</dd>
  <dt><code>deploy</code></dt><dd>Deploy main: web, or TestFlight on iOS</dd>
</dl>

## Also

<dl class="ss-cmds">
  <dt><code>eli5</code></dt><dd>Say that again, plainly</dd>
  <dt><code>max</code></dt><dd>This turn at max effort</dd>
  <dt><code>am</code></dt><dd>Fetch forwarded mail into <code>Inbox/</code></dd>
  <dt><code>gpx-tour</code></dt><dd>Walking-tour GPX from a trip plan</dd>
  <dt><code>sd-chores</code></dt><dd>Chore lines from the day's merged PRs</dd>
  <dt><code>shawstack</code></dt><dd>This page, in the thread</dd>
</dl>

</div>
