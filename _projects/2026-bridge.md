---
layout: project
title: Lightweight Pedestrian Bridge Design
description: Warren Truss Design and Structural Optimization
technologies:
  - Structural Analysis
  - Mechanics of Solids
  - Design Optimization
featured: true
image: "/assets/reports/MAE 2020 Portfolio Project Final/images/image8.png"
imagealt: Final dimensioned Warren truss pedestrian bridge
---

<style>
img[src$="/images/image8.png"] {
  object-fit: contain !important;
  object-position: center !important;
  height: auto !important;
  max-height: none !important;
  aspect-ratio: auto !important;
}
figure:has(> img[src$="/images/image8.png"]) {
  height: auto !important;
  max-height: none !important;
  aspect-ratio: auto !important;
  overflow: visible !important;
}
#bridge-report {
  display: block;
  width: 100%;
  max-width: 850px;
  min-width: 0;
  box-sizing: border-box;
  margin: 1.5rem auto;
  background: white;
  border: 1px solid #ddd;
  border-radius: 6px;
}
</style>

<a href="{{ site.baseurl }}/assets/reports/MAE%202020%20Portfolio%20Project%20Final/MAE2020PortfolioProject.html">Open original technical report</a>

<iframe id="bridge-report"
  src="{{ site.baseurl }}/assets/reports/MAE%202020%20Portfolio%20Project%20Final/MAE2020PortfolioProject.html?v={{ site.time | date: '%s' }}"
  title="Lightweight Pedestrian Bridge Design — Technical Report"
  height="1200">
</iframe>

<script>
(function () {
  const frame = document.getElementById('bridge-report');
  let observer;
  function fitReport() {
    try {
      const doc = frame.contentDocument;
      if (!doc || !doc.body || doc.URL === 'about:blank') return;
      if (observer) observer.disconnect();
      if (!doc.getElementById('bridge-responsive-style')) {
        const style = doc.createElement('style');
        style.id = 'bridge-responsive-style';
        style.textContent = `
          html { margin: 0 !important; padding: 0 !important; background: white; }
          body { box-sizing: border-box !important; width: 100% !important;
            max-width: 850px !important; min-width: 0 !important;
            margin: 0 auto !important; padding: clamp(12px, 3vw, 32px) !important;
            overflow-wrap: anywhere; background: white !important; }
          body *, body *::before, body *::after { box-sizing: border-box; }
          body img { max-width: 100% !important; height: auto !important;
            object-fit: contain !important; transform: none !important;
            margin: 0 !important; }
          body span[style]:has(> img) { max-width: 100% !important;
            height: auto !important; overflow: visible !important;
            transform: none !important; vertical-align: top; }
          .bridge-table-scroll { width: 100%; max-width: 100%; overflow-x: auto; }
          .bridge-table-scroll table { max-width: none; border-collapse: collapse; }
        `;
        doc.head.appendChild(style);
        doc.querySelectorAll('table').forEach(function (table) {
          const wrapper = doc.createElement('div');
          wrapper.className = 'bridge-table-scroll';
          table.parentNode.insertBefore(wrapper, table);
          wrapper.appendChild(table);
        });
      }
      function resize() {
        const height = Math.ceil(Math.max(doc.body.getBoundingClientRect().height, doc.body.scrollHeight)) + 4;
        if (height > 0) frame.style.height = height + 'px';
      }
      resize();
      observer = new ResizeObserver(resize);
      observer.observe(doc.body);
      doc.querySelectorAll('img').forEach(function (img) {
        if (!img.complete) img.addEventListener('load', resize, { once: true });
      });
    } catch (error) {
      console.warn('Report auto-sizing unavailable:', error);
    }
  }
  frame.addEventListener('load', fitReport);
  fitReport();
})();
</script>
