@def title = "Orbital Dynamics & Planet Formation"
@def theme_emoji = "🪐"
@def theme_slug  = "dynamics"
@def floattoc    = false
---
{{insert head.html}}
{{insert nav.html}}

~~~
<main class="site-main">
<div class="franklin-content">
{{research_theme_header}}
~~~

The orbital architectures of observed planetary systems encode information about their formation and dynamical histories. We use N-body simulations, analytic theory, and statistical comparisons with observations to understand the processes that shape planetary systems.

~~~
<figure class="rt-figure">
  <img src="/assets/images/Protoplanetary-disk.jpg" width="100%"
       alt="Artist's concept of a protoplanetary disk.  Decorative only.">
  <figcaption class="rt-figure-caption">
    Credit: <a href="https://commons.wikimedia.org/wiki/File:Protoplanetary-disk.jpg">NASA, Pat Rawlings</a>.
  </figcaption>
</figure>
~~~

## Key Projects

~~~
{{research_project_cards_from_dir dynamics}}

~~~

## Selected Publications

~~~
{{publication_list "Orbital Dynamics & Planet Formation"}}
~~~

## Software

~~~
{{software_cards astrostats/planetsemu}}
~~~

---

~~~
{{research_sibling_nav}}
</div>
</main>
~~~
