---
title: "Electron Webview Mouse Events: Sidebar Hover, Race Conditions & XSS"
problem_type: ui-bug
component: Sidebar (Electron renderer, index.html)
symptoms:
  - Sidebar hover-open stops working after a page is loaded in a webview
  - Sidebar freezes open after unpinning while open
  - Rapid pin/unpin causes sidebar to close unexpectedly
  - CSS transition stutters on rapid edge-scrubbing
  - Tab titles with HTML characters could inject into the renderer
  - getBoundingClientRect called at 60-125 Hz on every mousemove
root_cause: |
  Electron webviews are out-of-process frames that swallow all pointer events —
  mousemove on parent elements stops firing once a page loads. Secondary issues
  were race conditions from an unguarded close timer, missing state resets on
  unpin, an innerHTML XSS vector via webview page-title-updated, and a missing
  open/close boolean guard causing redundant class toggling mid-transition.
tags:
  - electron
  - webview
  - pointer-events
  - race-condition
  - xss
  - performance
  - css-transitions
  - state-management
date: 2026-03-17
difficulty: medium
time_to_solve: 2h
---

## Problem

Building a hover-triggered collapsible sidebar in an Electron app that uses
`<webview>` tags for tab content. The sidebar worked on the home screen (no
webview loaded) but completely stopped responding to mouse hover once any page
was navigated to.

## Root Causes

### 1. Webview swallows all mouse events
Electron `<webview>` elements are out-of-process frames. Once a page loads,
they capture all pointer events and nothing bubbles to parent DOM elements.
A `mousemove` listener on `#main` is invisible to the mouse when the cursor
is over any loaded webview.

### 2. Missing clearTimeout on pin toggle
The `pinBtn` click handler toggled state and called `applyPinState()` but never
cancelled `hoverCloseTimer`. A rapid hover-away → pin sequence would still fire
the close callback 150ms later, potentially closing the now-pinned sidebar.

### 3. Unpin-while-open left sidebar floating
`applyPinState()` added the `unpinned` CSS class but did not remove `open` or
reset the `sidebarOpen` flag. The sidebar remained visually open with no trigger
to close it until the user manually wiggled the mouse over it.

### 4. XSS via innerHTML with page title
`renderTabs()` set `div.innerHTML` using `meta.title`, which is sourced from the
webview's `page-title-updated` event. A page with a crafted `<title>` could
inject arbitrary HTML into the privileged Electron renderer process.

### 5. getBoundingClientRect on every mousemove
`mainEl.getBoundingClientRect()` was called inside the `mousemove` handler,
which fires at 60–125 Hz. This forces a synchronous layout recalculation on
every mouse event.

### 6. No open/close state guard
`openSidebar()` called `classList.add('open')` unconditionally. Rapid
edge-scrubbing while the 0.2s CSS transition was in-flight triggered
alternating add/remove cycles, causing visible stuttering.

---

## Solution

### Fix 1: Edge-trigger overlay strip (webview event bypass)
Add an 8px invisible div inside `#content` that sits at `z-index: 200` above
the webview. Use `mouseenter` (fires once per crossing, not continuously) to
open the sidebar. Use `mouseleave` on the sidebar element itself to close —
this event fires reliably regardless of what is adjacent.

```html
<!-- inside #content, before webview wrappers -->
<div id="edge-trigger"></div>
```

```css
#edge-trigger {
  position: absolute;
  top: 0; left: 0; bottom: 0;
  width: 8px;
  z-index: 200;
  pointer-events: all;
}
```

```js
// fires once on entry — no mousemove spam
document.getElementById('edge-trigger').addEventListener('mouseenter', () => {
  if (pinned) return
  clearTimeout(hoverCloseTimer)
  openSidebar()
})

// fires reliably even with webview loaded
sidebar.addEventListener('mouseleave', () => {
  if (pinned) return
  clearTimeout(hoverCloseTimer)
  hoverCloseTimer = setTimeout(closeSidebar, 150)
})

sidebar.addEventListener('mouseenter', () => {
  clearTimeout(hoverCloseTimer)
})
```

Keep the `mousemove` fallback on `#main` for the home screen (no webview),
but the `edge-trigger` handles the webview case.

### Fix 2: Cancel timer and reset state in applyPinState

```js
function applyPinState() {
  clearTimeout(hoverCloseTimer)          // always cancel inflight timer
  sidebar.classList.toggle('unpinned', !pinned)
  pinBtn.classList.toggle('pinned', pinned)
  if (pinned) {
    sidebarOpen = false
    sidebar.classList.remove('open')     // close if floating when pinned
  }
}
```

### Fix 3: Boolean state guard to prevent transition stutter

```js
let sidebarOpen = false

function openSidebar() {
  if (pinned || sidebarOpen) return      // no-op if already open
  sidebarOpen = true
  sidebar.classList.add('open')
}

function closeSidebar() {
  if (pinned || !sidebarOpen) return     // no-op if already closed
  sidebarOpen = false
  sidebar.classList.remove('open')
}
```

### Fix 4: XSS — replace innerHTML with textContent

```js
// BEFORE (vulnerable)
div.innerHTML = `<span class="tab-title">${meta.title}</span>`

// AFTER (safe)
const titleSpan = document.createElement('span')
titleSpan.className = 'tab-title'
titleSpan.textContent = meta.title      // never interprets HTML
div.appendChild(titleSpan)
```

### Fix 5: Cache getBoundingClientRect

```js
let cachedRect = null
window.addEventListener('resize', () => { cachedRect = null })

mainEl.addEventListener('mousemove', e => {
  if (pinned) return
  if (!cachedRect) cachedRect = mainEl.getBoundingClientRect()
  if (e.clientX - cachedRect.left <= EDGE_THRESHOLD) {
    clearTimeout(hoverCloseTimer)
    openSidebar()
  }
})
```

### Fix 6: Move SVG icon toggle to CSS

```css
#pin-btn #pin-icon-pinned            { display: none; }
#pin-btn.pinned #pin-icon-unpinned   { display: none; }
#pin-btn.pinned #pin-icon-pinned     { display: block; }
```

The JS `applyPinState` only needs to toggle `.pinned` on the button — CSS
handles which icon is visible.

---

## Prevention

### Rules for hover interactions in Electron

1. **Webview boundaries are hard event walls.** Never rely on `mousemove` or
   `mouseenter` on elements that will be covered by a webview. Use a thin
   absolutely-positioned overlay strip with `pointer-events: all` at a higher
   `z-index` at the boundary instead.

2. **Always `clearTimeout` before setting a new timer.** Any state-change
   handler that might be called while a hover timer is in-flight must cancel it
   first.

3. **Sync open/close state resets with class mutations.** If you add/remove a
   class that represents open/closed state, update the corresponding boolean at
   the same time in the same function.

4. **Never use `innerHTML` with data from webview events.** Page titles, URLs,
   and metadata from `page-title-updated`, `did-navigate`, etc. are untrusted.
   Always use `textContent`.

5. **Cache `getBoundingClientRect()`.** Invalidate on `resize`. Never call it
   inside a `mousemove` handler.

6. **Guard open/close functions with a state boolean.** CSS transitions take
   time; adding and removing the same class mid-transition causes visual jank.
   A simple `if (alreadyOpen) return` prevents this entirely.

### How to detect these early
- Test hover behavior with a loaded page, not just the empty home screen
- Rapidly toggle pin state and observe if sidebar closes unexpectedly after
- Search for `innerHTML` usages that receive data from webview events
- Profile with DevTools Performance tab — look for forced reflows on `mousemove`
- Check for rapid `classList.add/remove` cycles in the Animations timeline

---

## Related
- PR: https://github.com/shashpicious/BR0WSR/pull/1
- Electron webview docs: https://www.electronjs.org/docs/latest/api/webview-tag
