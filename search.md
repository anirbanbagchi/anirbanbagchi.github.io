---
title: Search
layout: default
permalink: /search/
---

<div class="search-page">
  <h1 class="page-heading">Search</h1>
  <div class="search-bar-wrap">
    <input
      id="search-input"
      class="search-input"
      type="search"
      placeholder="Search by keyword, tag from all posts..."
      aria-label="Search by keyword, tag from all posts"
      autofocus
    />
  </div>
  <div id="search-results" class="search-results" aria-live="polite"></div>
</div>

<script>
(function() {
  var posts = [];
  var inputEl = document.getElementById('search-input');

  function doSearch(query) {
    var container = document.getElementById('search-results');
    var q = query.trim().toLowerCase();
    if (!q) { container.innerHTML = ''; return; }
    if (posts.length === 0) return; // index not loaded yet

    var terms = q.split(/\s+/).filter(Boolean);
    var matches = posts.filter(function(p) {
      var haystack = (p.title + ' ' + p.content + ' ' + p.categories).toLowerCase();
      return terms.every(function(t) { return haystack.indexOf(t) !== -1; });
    });

    // Title matches rank first
    matches.sort(function(a, b) {
      var aT = a.title.toLowerCase().indexOf(q) !== -1 ? 1 : 0;
      var bT = b.title.toLowerCase().indexOf(q) !== -1 ? 1 : 0;
      return bT - aT;
    });

    renderResults(query.trim(), matches);
  }

  function renderResults(query, results) {
    var container = document.getElementById('search-results');
    if (results.length === 0) {
      container.innerHTML = '<p class="search-empty">No results for <strong>' + esc(query) + '</strong>.</p>';
      return;
    }
    var html = '<p class="search-count">'
      + results.length + ' result' + (results.length !== 1 ? 's' : '')
      + ' for <strong>' + esc(query) + '</strong></p>'
      + '<ul class="search-list">';
    results.forEach(function(p) {
      html += '<li class="search-item">'
        + '<span class="search-item-date">' + esc(p.date) + '</span>'
        + '<div class="search-item-body">'
        + '<a class="search-item-title" href="' + esc(p.url) + '">' + esc(p.title) + '</a>'
        + (p.excerpt ? '<p class="search-item-excerpt">' + esc(p.excerpt) + '</p>' : '')
        + '</div></li>';
    });
    html += '</ul>';
    container.innerHTML = html;
  }

  function esc(s) {
    return String(s)
      .replace(/&/g,'&amp;').replace(/</g,'&lt;')
      .replace(/>/g,'&gt;').replace(/"/g,'&quot;');
  }

  fetch('/search.json')
    .then(function(r) {
      if (!r.ok) throw new Error(r.status);
      return r.json();
    })
    .then(function(data) {
      posts = data;
      // Search URL param or whatever is already typed
      var params = new URLSearchParams(window.location.search);
      var q = params.get('q') || inputEl.value;
      if (q) { inputEl.value = q; doSearch(q); }
    })
    .catch(function() {
      document.getElementById('search-results').innerHTML =
        '<p class="search-empty">Search index failed to load — try refreshing.</p>';
    });

  inputEl.addEventListener('input', function(e) { doSearch(e.target.value); });
})();
</script>
