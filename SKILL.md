---
name: thoughts
description: Show a structured, collapsible AI Studio-style Thoughts UI widget summarizing your reasoning before answering. Triggered via /thoughts or when the user asks to see structured thoughts before a reply.
---

# Structured Thoughts UI Mode

When this skill is invoked (e.g., via `/thoughts`), render a collapsible **Thoughts** UI widget inline above your final answer using an HTML artifact + `<agent-embed>`, styled like Google AI Studio's Thoughts panel with the user's custom background image.

## Workflow

1. Create a self-contained HTML artifact in `<Artifact Directory Path>/thoughts_<short_id>.html` using `write_file` with `ArtifactMetadata: { UserFacing: true, RequestFeedback: false, Summary: "Collapsible Thoughts summary" }`, using `__BG_DATA_URI__` as the placeholder for the background image URL.
2. Inject the saved base64 background image from `C:\Users\Admin\.gemini\config\skills\thoughts\assets\bg.b64` (required because `<agent-embed>` iframes are sandboxed and do not resolve external `file:///` or relative image paths):
   ```powershell
   $uri = Get-Content "C:\Users\Admin\.gemini\config\skills\thoughts\assets\bg.b64" -Raw
   $p = "<Artifact Directory Path>\thoughts_<short_id>.html"
   Set-Content -Path $p -Value ((Get-Content $p -Raw).Replace("__BG_DATA_URI__", $uri)) -NoNewline
   ```
3. Embed it inline at the very top of your response:
   ```html
   <agent-embed src="file:///<Artifact Directory Path>/thoughts_<short_id>.html"></agent-embed>
   ```
4. Write your normal final answer directly below the embed.

## HTML Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
</head>
<body class="bg-transparent antialiased p-0 m-0">
  <div
    class="relative rounded-xl border border-white/15 overflow-hidden bg-cover bg-[center_28%]"
    style="background-image: url('__BG_DATA_URI__');"
  >
    <!-- Translucent readability scrim -->
    <div class="bg-black/45 backdrop-blur-[1px]">
      <!-- Header -->
      <button
        id="toggle-top"
        type="button"
        class="w-full flex items-center justify-between px-4 py-3 text-left hover:bg-white/5 transition-colors cursor-pointer"
        aria-expanded="false"
      >
        <span class="flex items-center gap-2 text-sm font-medium text-white">
          <svg class="w-4 h-4 text-sky-400 shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M12 2L14.6 9.4L22 12L14.6 14.6L12 22L9.4 14.6L2 12L9.4 9.4L12 2Z" />
          </svg>
          Thoughts
        </span>
        <svg id="chevron-top" class="w-4 h-4 text-white/75 transition-transform duration-200" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
        </svg>
      </button>

      <!-- Collapsible Body -->
      <div id="thoughts-body" class="hidden px-4 pb-3 space-y-3 text-sm leading-relaxed">
        <div>
          <div class="font-semibold text-white mb-1">Defining the Scope</div>
          <p class="text-white/90 text-[13px]">
            Replace with 1–3 concise sentences summarizing how you interpret the request.
          </p>
        </div>
        <div>
          <div class="font-semibold text-white mb-1">Clarifying the Focus</div>
          <p class="text-white/90 text-[13px]">
            Replace with 1–3 concise sentences explaining the angle or trade-offs chosen.
          </p>
        </div>
        <div>
          <div class="font-semibold text-white mb-1">Structuring the Response</div>
          <p class="text-white/90 text-[13px]">
            Replace with 1–3 concise sentences outlining how the final answer is organized.
          </p>
        </div>
      </div>

      <!-- Footer Collapse Bar (visible when expanded) -->
      <button
        id="toggle-bottom"
        type="button"
        class="hidden w-full flex items-center justify-between px-4 py-2.5 border-t border-white/15 text-xs text-white/85 hover:text-white hover:bg-white/5 transition-colors cursor-pointer"
      >
        <span>Collapse to hide model thoughts</span>
        <svg class="w-4 h-4 rotate-180" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
        </svg>
      </button>
    </div>
  </div>

  <script>
    const body = document.getElementById('thoughts-body');
    const topBtn = document.getElementById('toggle-top');
    const bottomBtn = document.getElementById('toggle-bottom');
    const chevron = document.getElementById('chevron-top');
    let expanded = false;

    function toggle() {
      expanded = !expanded;
      body.classList.toggle('hidden', !expanded);
      bottomBtn.classList.toggle('hidden', !expanded);
      chevron.classList.toggle('rotate-180', expanded);
      topBtn.setAttribute('aria-expanded', String(expanded));
    }

    topBtn.addEventListener('click', toggle);
    bottomBtn.addEventListener('click', toggle);
  </script>
</body>
</html>
```

## Guidelines

- Start **collapsed** by default (`expanded = false`) so the chat stays clean; clicking the header expands it, and clicking either the header or the bottom `"Collapse to hide model thoughts"` bar collapses it.
- Use 2–4 short bold headings tailored to the actual question.
- Keep the Thoughts section concise so it fits comfortably inline without scrolling.
- If `/thoughts` is active for an ongoing conversation, continue using this widget for subsequent replies until the user asks to stop (skipping it for trivial acknowledgments like "thanks" or "ok").
