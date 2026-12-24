---
title: "Categorie"
layout: single
permalink: /categorie/
author_profile: false
classes: wide
---
{%- comment -%}
SOLO PILLOLE, stile blog (stesse misure di _includes/lista-categoria.html).
Automatiche da _data/catalogo.json: riga 1 = reparti (senza "genitore"), riga 2 = sottocategorie.
{%- endcomment -%}
<style>
#page-title{display:none}
.cg{max-width:1080px;margin:0 auto}
.cg h1{font-family:'Playfair Display',Georgia,serif;font-size:clamp(2rem,4.2vw,3rem);font-weight:500;line-height:1.1;margin:0 0 .7rem}
.cg-pills{display:flex;flex-wrap:wrap;gap:.5rem;margin-top:1.2rem}
.cg-pills a{padding:.35rem .9rem;border:1px solid #e3e6ea;border-radius:999px;font-size:.85rem;color:#14181f;text-decoration:none !important}
.cg-pills a:hover{border-color:var(--t-accent,#1f3a5f);color:var(--t-accent,#1f3a5f)}
.cg-pills a.on{background:var(--t-accent,#1f3a5f);border-color:var(--t-accent,#1f3a5f);color:#fff}
</style>

<div class="cg">
<h1>Categorie</h1>
<nav class="cg-pills" aria-label="Categorie">
<a class="on" href="{% include shop-url.html k="shop" %}">Tutti</a>
{%- for c in site.data.catalogo.categorie -%}
{%- unless c.genitore %}
<a href="{% include shop-url.html k="cat" id=c.id %}">{{ c.nome }}</a>
{%- endunless -%}
{%- endfor %}
</nav>
<nav class="cg-pills" aria-label="Sottocategorie">
{%- for c in site.data.catalogo.categorie -%}
{%- if c.genitore %}
<a href="{% include shop-url.html k="cat" id=c.id %}">{{ c.nome }}</a>
{%- endif -%}
{%- endfor %}
</nav>
</div>
