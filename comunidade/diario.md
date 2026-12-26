---
layout: default
title: Diário de Bordo | IV - Comunidade 88
description: "O Diário de Bordo da Comunidade 88: memórias e registos das atividades."
imagem_partilha: /assets/img/partilha/comunidade.jpg
main_class: pagina-com-hero
ultima_atualizacao: 10/10/2026
seccao_slug: comunidade
seccao_nome: IV - Comunidade 88
seccao_cor: '#39374C'
pasta_documentos: "1dbzKTvBdIoigtzF5DascO4hJfjrT1dQb"
pasta_imagens: "1SuqsdzNBkOm3D762mdcsWlr2txQ-sj0z"
---
<style>
    .diario-registo-fotos { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-top: 14px; }
    .diario-registo-fotos img { display: block; width: 100%; height: 155px; object-fit: contain; border-radius: 8px; background: #f8fafb; }
</style>

<section class="hero-generico hero-comunidade" id="hero" aria-hidden="true"></section>
<div class="espaco-hero-generico" aria-hidden="true"></div>

<div class="comunidade-pagina">
    <header class="seccao-cabecalho">
        <h1>Diário de Bordo</h1>
        <p>As memórias, relatórios e imagens das nossas navegações.</p>
    </header>
    {% include seccao-nav.html %}
    <section class="card">
        <div style="display: flex; align-items: center; gap: 15px; margin-bottom: 20px;">
            <span style="font-size: 2.5rem;">📄</span>
            <h2 style="margin: 0; color: var(--azul-marinho); border-left: 5px solid {{ page.seccao_cor }}; padding-left: 12px;">Diário de Bordo</h2>
        </div>

        <p style="line-height: 1.6; margin-bottom: 30px;">O arquivo vivo da Comunidade 88, onde guardamos as memórias das nossas navegações, os relatórios de atividade e as imagens que nos marcaram.</p>

        <article class="info-block" id="halloween-2026">
            <h3>🎃 Acampamento de Halloween 2026</h3>
            <p><strong>Data:</strong> <time datetime="2026-10-30">30 de outubro</time> a <time datetime="2026-11-01">1 de novembro de 2026</time></p>
            <p><strong>Local:</strong> Covilhã</p>
            <p>Os Companheiros da Comunidade 88 viveram o seu Acampamento de Halloween na Covilhã.</p>
            <div class="diario-registo-fotos" aria-label="Fotografias do Acampamento de Halloween 2026">
                <img src="{{ '/assets/img/atividades/26halloween-1.jpeg' | relative_url }}" alt="Vista sobre a região da Covilhã durante o Acampamento de Halloween" width="550" height="309" loading="lazy">
                <img src="{{ '/assets/img/atividades/26halloween-2.jpeg' | relative_url }}" alt="Companheiros da Comunidade 88 durante o Acampamento de Halloween" width="413" height="310" loading="lazy">
                <img src="{{ '/assets/img/atividades/26halloween-3.jpeg' | relative_url }}" alt="Companheiros da Comunidade 88 entre as redes montadas no acampamento" width="550" height="309" loading="lazy">
            </div>
        </article>

        <div style="margin-top: 40px; text-align: left;">
            <div class="doc-link pendente">
                <div>
                    <h3>Arquivo de Documentos</h3>
                    <small>Relatórios, diários escritos e planeamentos de empreendimentos.</small>
                </div>
                <span class="doc-icon" title="Brevemente disponível">⏳</span>
            </div>
        </div>

        <div style="margin-top: 24px; text-align: left;">
            <div class="doc-link pendente">
                <div>
                    <h3>Galeria de Bordo</h3>
                    <small>Registos fotográficos das nossas atividades e vivência em campo e no mar.</small>
                </div>
                <span class="doc-icon" title="Brevemente disponível">⏳</span>
            </div>
        </div>
    </section>
</div>