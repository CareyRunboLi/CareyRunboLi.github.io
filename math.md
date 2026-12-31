---
title: "Mathematics"
permalink: /math
---

<style>
body,
body :is(h1, h2, h3, h4, h5, h6, p, li, a, blockquote,
         th, td, dt, dd, strong, em, code, pre, button, input, textarea) {
  font-family: "Courier New", Courier, monospace !important;
}

mjx-container[jax="SVG"][display="true"] {
  max-width: 100%;
  overflow-x: auto;
  overflow-y: hidden;
}
</style>

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']],
    processEscapes: true,
    tags: 'ams'
  },
  svg: {
    fontCache: 'global'
  },
  startup: {
    ready: function () {
      document.querySelectorAll('script[type^="math/tex"]').forEach(function (node) {
        var display = /mode\s*=\s*display/.test(node.type);
        var open = display ? '\\[' : '\\(';
        var close = display ? '\\]' : '\\)';
        node.replaceWith(document.createTextNode(open + node.textContent + close));
      });
      MathJax.startup.defaultReady();
    }
  }
};
</script>
<script defer id="MathJax-script"
  src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg.js">
</script>

{% include_relative _includes/preprints.md %}

<!-- {% include_relative _includes/selected.md %} -->

{% include_relative _includes/ai4math.md %}

{% include_relative _includes/manuscripts.md %}

{% include_relative _includes/presentations.md %}

{% include_relative _includes/ancillaryfiles.md %}

