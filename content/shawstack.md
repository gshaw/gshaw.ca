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

<ol class="ss-flow">
  <li><code>issue</code><small>file it</small></li>
  <li><code>spec</code><small>plan it</small></li>
  <li><code>pr</code><small>build it, Sol reviews</small></li>
  <li><code>try</code><small>click through it</small></li>
  <li><code>ship</code><small>merge and release</small></li>
</ol>

<dl class="ss-cmds">
  <dt><code>to spec</code></dt><dd>Issue, spec, spec review</dd>
  <dt><code>to try</code></dt><dd>PR, PR review, try</dd>
  <dt><code>to merge</code></dt><dd>PR, PR review, merge</dd>
  <dt><code>to ship</code></dt><dd>PR, PR review, merge, release</dd>
  <dt><code>to spec ship</code></dt><dd><code>to spec</code>, then <code>to ship</code></dd>
  <dt><code>to ship 1131</code></dt><dd>From an issue or PR</dd>
  <dt><code>to ship: idea</code></dt><dd>From the idea typed here</dd>
  <dt><code>to ship quick</code></dt><dd>Skip PR review</dd>
</dl>

<p class="ss-note"><code>/name</code> in Claude Code, <code>$name</code> in Codex. A repo name goes before the number: <code>vet sarduty 1126</code>. Every skill takes <code>help</code>. Say <code>stop</code> to end a run at its next step.</p>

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
  <dt><code>ship 1126</code></dt><dd>Merge, then deploy or TestFlight</dd>
  <dt><code>ship 1126 anyway</code></dt><dd>Without vet's approval</dd>
  <dt><code>ship main</code></dt><dd>Release main as it is</dd>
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
