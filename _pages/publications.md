---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<!-- Cards come from _layouts/pubcard.liquid. Topic tabs are built from the `category` field in _bibliography/papers.bib. -->

<div class="pub-page">
  <div class="pub-filters" hidden>
    <div class="pub-tabs" role="group" aria-label="Filter by topic"></div>
    <div class="pub-controls">
      <input type="search" id="pub-search" autocomplete="off" spellcheck="false" placeholder="Search by title, author, journal, year, or DOI…" aria-label="Search publications">
      <select id="pub-year" aria-label="Filter by year"><option value="">All Years</option></select>
      <button type="button" id="pub-first" aria-pressed="false">First author</button>
      <button type="button" id="pub-group" aria-pressed="true">Group by Year</button>
      <button type="button" id="pub-sort" aria-label="Sort order: newest first">Newest ↓</button>
    </div>
    <p class="pub-status" role="status"></p>
  </div>

  <div id="pub-list">
{% bibliography --template pubcard --query @* --sort_by year,month --group_by year --group_order descending %}
  </div>
</div>

<script>
(function () {
  function init() {
    var root = document.querySelector('.pub-page');
    var list = document.getElementById('pub-list');
    var tabs = root.querySelector('.pub-tabs');
    var search = document.getElementById('pub-search');
    var year = document.getElementById('pub-year');
    var first = document.getElementById('pub-first');
    var group = document.getElementById('pub-group');
    var sort = document.getElementById('pub-sort');
    var status = root.querySelector('.pub-status');
    var topic = '';
    var newestFirst = true;

    function make(tag, cls, text) {
      var el = document.createElement(tag);
      if (cls) el.className = cls;
      if (text !== undefined) el.textContent = text;
      return el;
    }
    function norm(s) {
      return s.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/[\u2018\u2019]/g, "'").toLowerCase();
    }
    function papers(n) { return n + (n === 1 ? ' paper' : ' papers'); }

    /* The page is built newest first; number so that 1 is always the oldest paper. */
    var cards = Array.from(list.querySelectorAll('.pub-card'));
    var topicCount = {}, yearCount = {};
    var items = cards.map(function (el, i) {
      var topics = el.dataset.category.split(',').map(function (t) { return t.trim(); }).filter(Boolean);
      el.querySelector('.pub-num').textContent = '#' + (cards.length - i);
      topics.forEach(function (t) {
        topicCount[t] = (topicCount[t] || 0) + 1;
        var tag = make('button', 'pub-tag', t);
        tag.type = 'button';
        tag.addEventListener('click', function () { setTopic(t); });
        el.querySelector('.pub-tags').appendChild(tag);
      });
      yearCount[el.dataset.year] = (yearCount[el.dataset.year] || 0) + 1;
      var text = ['.pub-title', '.pub-authors', '.pub-venue'].map(function (q) { return el.querySelector(q).textContent; });
      return {
        el: el,
        topics: topics,
        year: el.dataset.year,
        first: el.dataset.first === 'true',
        text: norm(text.concat(topics, el.dataset.doi).join(' ').replace(/\s+/g, ' '))
      };
    });

    function addTab(value, label, count) {
      var b = make('button', 'pub-tab', label + ' ');
      b.type = 'button';
      b.dataset.topic = value;
      b.appendChild(make('span', 'pub-count', count));
      b.addEventListener('click', function () { setTopic(value); });
      tabs.appendChild(b);
    }
    addTab('', 'All', cards.length);
    Object.keys(topicCount)
      .sort(function (a, b) { return topicCount[b] - topicCount[a] || a.localeCompare(b); })
      .forEach(function (t) { addTab(t, t, topicCount[t]); });

    var years = Object.keys(yearCount).sort().reverse();
    years.forEach(function (y) {
      var o = make('option', '', y + ' (' + yearCount[y] + ')');
      o.value = y;
      year.appendChild(o);
    });

    function setTopic(t) { topic = t; render(); }
    function pressed(b) { return b.getAttribute('aria-pressed') === 'true'; }

    function render() {
      var words = norm(search.value).split(/\s+/).filter(Boolean);
      var shown = items.filter(function (it) {
        return (!topic || it.topics.indexOf(topic) !== -1) &&
          (!year.value || it.year === year.value) &&
          (!pressed(first) || it.first) &&
          words.every(function (w) { return it.text.indexOf(w) !== -1; });
      });
      if (!newestFirst) shown.reverse();

      tabs.querySelectorAll('.pub-tab').forEach(function (b) {
        b.setAttribute('aria-pressed', String(b.dataset.topic === topic));
      });

      list.textContent = '';
      var ol = null, current = null;
      shown.forEach(function (it) {
        if (!ol || (pressed(group) && it.year !== current)) {
          if (pressed(group)) {
            var h = make('h2', 'bibliography', it.year);
            var n = shown.filter(function (s) { return s.year === it.year; }).length;
            h.appendChild(make('span', 'pub-year-count', papers(n)));
            list.appendChild(h);
          }
          ol = make('ol', 'bibliography');
          list.appendChild(ol);
          current = it.year;
        }
        var li = make('li');
        li.appendChild(it.el);
        ol.appendChild(li);
      });

      status.textContent = shown.length === items.length
        ? 'Showing all ' + items.length + ' publications (' + years[years.length - 1] + '–' + years[0] + ')'
        : 'Showing ' + shown.length + ' of ' + items.length + ' publications';
      if (shown.length < items.length) {
        var clear = make('button', 'pub-clear', 'Clear filters');
        clear.type = 'button';
        clear.addEventListener('click', function () {
          search.value = '';
          year.value = '';
          first.setAttribute('aria-pressed', 'false');
          setTopic('');
        });
        status.appendChild(clear);
      }
    }

    search.addEventListener('input', render);
    year.addEventListener('change', render);
    [first, group].forEach(function (b) {
      b.addEventListener('click', function () {
        b.setAttribute('aria-pressed', String(!pressed(b)));
        render();
      });
    });
    sort.addEventListener('click', function () {
      newestFirst = !newestFirst;
      sort.textContent = newestFirst ? 'Newest ↓' : 'Oldest ↑';
      sort.setAttribute('aria-label', 'Sort order: ' + (newestFirst ? 'newest first' : 'oldest first'));
      render();
    });

    root.addEventListener('click', function (e) {
      var toggle = e.target.closest('[data-toggle-panel]');
      if (toggle) {
        var panel = toggle.closest('.pub-card').querySelector('[data-panel="' + toggle.dataset.togglePanel + '"]');
        panel.hidden = !panel.hidden;
        toggle.setAttribute('aria-expanded', String(!panel.hidden));
      }
      var copy = e.target.closest('[data-copy-citation]');
      if (copy) {
        var done = function (msg) {
          copy.textContent = msg;
          setTimeout(function () { copy.textContent = 'Copy Citation'; }, 1500);
        };
        var text = copy.closest('.pub-card').querySelector('.pub-citation').textContent.trim();
        if (!navigator.clipboard) { done('Copy failed'); return; }
        navigator.clipboard.writeText(text).then(function () { done('Copied'); }, function () { done('Copy failed'); });
      }
    });

    root.querySelector('.pub-filters').hidden = false;
    /* Links such as /publications/#entanglement fill the search box, unless the hash names a paper. */
    var hash = '';
    try { hash = decodeURIComponent(location.hash.slice(1)); } catch (err) { hash = ''; }
    var target = hash && document.getElementById(hash);
    if (hash && !target) search.value = hash;
    render();
    if (target && list.contains(target)) target.scrollIntoView();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>
