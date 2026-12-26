---
title: "搜索"
description: "全站中文全文检索"
layout: "search"
---

<div class="meili-search-wrap">
  <div class="meili-search-box">
    <svg class="meili-search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <circle cx="11" cy="11" r="8"></circle>
      <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
    </svg>
    <input id="meili-input" type="search" placeholder="输入关键词搜索文章…" autocomplete="off" autofocus />
    <button id="meili-clear" type="button" class="meili-clear-btn" aria-label="清空搜索" hidden>×</button>
  </div>

  <div class="meili-filters" id="meili-filters" role="group" aria-label="按专栏筛选">
    <button type="button" class="meili-chip active" data-cat="">全部专栏</button>
    <button type="button" class="meili-chip" data-cat="切今之事">切今之事</button>
    <button type="button" class="meili-chip" data-cat="思辨随笔">思辨随笔</button>
  </div>

  <div id="meili-status" class="meili-status"></div>
  <div id="meili-results" class="meili-results"></div>
  <div class="meili-more-wrap">
    <button id="meili-more" type="button" class="meili-more-btn" hidden>加载更多结果</button>
  </div>
</div>

<script>
(function () {
  const input = document.getElementById("meili-input");
  const clearBtn = document.getElementById("meili-clear");
  const filtersEl = document.getElementById("meili-filters");
  const statusEl = document.getElementById("meili-status");
  const resultsEl = document.getElementById("meili-results");
  const moreBtn = document.getElementById("meili-more");

  const PAGE_SIZE = 15;
  let activeCategory = "";
  let currentOffset = 0;
  let isComposing = false;
  let debounceTimer = null;
  let reqSeq = 0;

  function escapeHtml(s) {
    return String(s || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
  }
  function sanitizeHighlight(html) {
    return escapeHtml(html).replace(/&lt;mark&gt;/g, "<mark>").replace(/&lt;\/mark&gt;/g, "</mark>");
  }
  function renderHit(hit) {
    const fmt = hit._formatted || hit;
    const titleHtml = sanitizeHighlight(fmt.title || hit.title || "");
    const snippetRaw = fmt.content && fmt.content.includes("<mark>") ? fmt.content : (fmt.description || fmt.content || "");
    const snippetHtml = sanitizeHighlight(snippetRaw);
    const cats = (hit.categories || []).slice(0, 2).map(c => `<span class="meili-badge">${escapeHtml(c)}</span>`).join("");
    const tags = (hit.tags || []).slice(0, 4).map(t => `<span class="meili-tag">#${escapeHtml(t)}</span>`).join("");
    const date = hit.date ? `<span class="meili-date">${escapeHtml(hit.date)}</span>` : "";
    return `<article class="meili-hit"><a class="meili-hit-link" href="${escapeHtml(hit.url)}"><div class="meili-hit-meta">${cats}${date}</div><h3 class="meili-hit-title">${titleHtml}</h3>${snippetHtml ? `<p class="meili-hit-snippet">${snippetHtml}</p>` : ""}${tags ? `<div class="meili-hit-tags">${tags}</div>` : ""}</a></article>`;
  }

  async function runSearch(append) {
    const q = input.value.trim();
    clearBtn.hidden = !q;
    if (!append) {
      currentOffset = 0;
      const url = new URL(window.location.href);
      if (q) url.searchParams.set("q", q); else url.searchParams.delete("q");
      window.history.replaceState(null, "", url.toString());
    }
    if (!q && !activeCategory) {
      statusEl.textContent = "";
      resultsEl.innerHTML = "";
      moreBtn.hidden = true;
      return;
    }
    const mySeq = ++reqSeq;
    const body = {
      q, limit: PAGE_SIZE, offset: currentOffset,
      attributesToHighlight: ["title", "description", "content"],
      highlightPreTag: "<mark>", highlightPostTag: "</mark>",
      attributesToCrop: ["content"], cropLength: 90, cropMarker: "…"
    };
    if (activeCategory) body.filter = `categories = "${activeCategory.replace(/"/g, '\\"')}"`;
    if (!q) body.sort = ["date_ts:desc"];
    try {
      const res = await fetch("/api/search", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(body) });
      if (!res.ok) throw new Error("HTTP " + res.status);
      const data = await res.json();
      if (mySeq !== reqSeq) return;
      const hits = data.hits || [];
      const total = data.estimatedTotalHits ?? hits.length;
      const ms = data.processingTimeMs ?? 0;
      if (!append) resultsEl.innerHTML = "";
      if (hits.length === 0 && !append) {
        statusEl.textContent = "未找到匹配的文章，试试更换关键词。";
        moreBtn.hidden = true;
        return;
      }
      statusEl.textContent = `找到约 ${total} 篇相关文章（耗时 ${ms} ms）`;
      resultsEl.insertAdjacentHTML("beforeend", hits.map(renderHit).join(""));
      currentOffset += hits.length;
      moreBtn.hidden = currentOffset >= total || hits.length < PAGE_SIZE;
    } catch (err) {
      if (mySeq !== reqSeq) return;
      statusEl.textContent = "搜索服务暂时不可用，请稍后重试。";
      moreBtn.hidden = true;
    }
  }

  function scheduleSearch() { clearTimeout(debounceTimer); debounceTimer = setTimeout(() => runSearch(false), 160); }
  input.addEventListener("compositionstart", () => { isComposing = true; });
  input.addEventListener("compositionend", () => { isComposing = false; scheduleSearch(); });
  input.addEventListener("input", () => { if (!isComposing) scheduleSearch(); });
  clearBtn.addEventListener("click", () => { input.value = ""; input.focus(); runSearch(false); });
  filtersEl.addEventListener("click", (e) => {
    const btn = e.target.closest(".meili-chip");
    if (!btn) return;
    filtersEl.querySelectorAll(".meili-chip").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    activeCategory = btn.dataset.cat || "";
    runSearch(false);
  });
  moreBtn.addEventListener("click", () => runSearch(true));
  const initQ = new URLSearchParams(window.location.search).get("q");
  if (initQ) { input.value = initQ; runSearch(false); }
})();
</script>
