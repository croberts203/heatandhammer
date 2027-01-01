# Heat and Hammer

Forging website for heatandhammer.com, hosted on GitHub Pages.

- index.html: home page
- data.js: projects, diagrams, metals and Amazon search links (tag cdrstudios-20)
- site.css: shared styles
- projects/, techniques/, guides/ and sitemap.xml: written by `node build.js`. Run it after every change to data.js or build.js, and never edit those pages by hand. It also fills in the plain project and technique links on index.html, between the PROJECTS and LESSONS comments.

Before launch: have a smith review the project steps, then remove the noindex tag from index.html and run the build again.
