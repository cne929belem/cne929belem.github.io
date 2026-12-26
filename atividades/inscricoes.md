---
layout: default
title: Inscrições em Atividades | Agrupamento 929 - Belém
description: "Inscrições abertas nas atividades do Agrupamento 929 - Belém."
main_class: pagina-com-hero
ultima_atualizacao: 26/12/2026
---
{% comment %}
  Lista todas as inscrições com "ativo: true", da coleção _inscricoes/.
    Para abrir uma inscrição nova, cria um ficheiro em _inscricoes/ com o
    link do Google Forms e ativo: true. Quando a atividade terminar, muda
    ativo para false (ou apaga a entrada) — desaparece desta página.
{% endcomment %}
{% assign inscricoes_ativas = site.inscricoes | where: "ativo", true %}

<section class="hero-generico" id="hero">
    <div class="pagina-cabecalho">
        <h1>Inscrições em Atividades</h1>
        <p>Participa nas próximas atividades do Agrupamento 929 - Belém.</p>
    </div>
</section>
<div class="espaco-hero-generico" aria-hidden="true"></div>

<div class="pagina-conteudo">
    {% include atividades-nav.html %}
    <div class="atividades-painel">
        <section class="atividades-coluna">
            <h2 class="section-title">📋 Inscrições atuais</h2>
            <p class="atividades-intro">Todas as inscrições abertas neste momento.</p>
            {% for inscricao in inscricoes_ativas %}
                {% include inscricao-card.html inscricao=inscricao %}
            {% else %}
                <div class="info-block atividades-vazio">
                    <p>Não há nenhuma inscrição aberta neste momento.</p>
                    <p>Consulta esta página mais tarde para veres as próximas atividades.</p>
                </div>
            {% endfor %}
        </section>

        <section class="atividades-coluna">
            <h2 class="section-title">🌊 Atividades</h2>
            <p class="atividades-intro">Acompanha os próximos encontros e consulta o registo das atividades do Agrupamento.</p>
            <div class="atividades-timeline">
                <a class="timeline-item timeline-item-jamboree" href="{{ '/assets/docs/Circular 06 CNE.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <time datetime="2027-05-22">22 e 23 mai 2027</time>
                    <h3>Encontro do Contingente Português</h3>
                    <p>Atividade exclusiva para participantes do Jamboree.</p>
                </a>
                <a class="timeline-item" href="{{ '/atividades/acanat-2026.html' | relative_url }}">
                    <time datetime="2026-12-18">18 a 20 dez 2026</time>
                    <h3>ACANAT 2026 - Sesimbra</h3>
                    <p>Acampamento de Natal do Agrupamento</p>
                </a>
                <a class="timeline-item timeline-item-jamboree" href="{{ '/assets/docs/Circular 06 CNE.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <time datetime="2026-11-21">21 nov 2026</time>
                    <h3>Encontro APLs e Guias de Patrulha Jamboree</h3>
                    <p>Atividade exclusiva para participantes do Jamboree.</p>
                </a>
                <a class="timeline-item" href="{{ '/atividades/halloween-2026.html' | relative_url }}">
                    <time datetime="2026-10-30">30 out a 1 nov 2026</time>
                    <h3>Acampamento de Halloween</h3>
                    <p>Atividade da IV Secção, Comunidade 88</p>
                </a>
                <a class="timeline-item" href="{{ '/agrupamento/noticias.html#conselho-guias-investidura-guias' | relative_url }}">
                    <time datetime="2026-10-24">24 out 2026</time>
                    <h3>Conselho de Guias</h3>
                    <p>Encontro de participação, partilha e liderança.</p>
                </a>
                <a class="timeline-item" href="{{ '/agrupamento/noticias.html#conselho-guias-investidura-guias' | relative_url }}">
                    <time datetime="2026-10-24">24 out 2026</time>
                    <h3>Investidura de Guias</h3>
                    <p>Compromisso de serviço e responsabilidade para com o seu grupo (Bando, Tripulação, Equipagem ou Companha).</p>
                </a>
                <a class="timeline-item" href="{{ '/atividades/acagrup-2026.html' | relative_url }}">
                    <time datetime="2026-08-05">05 ago 2026</time>
                    <h3>ACAGRUP 2026 - Ilha dos Cavalos</h3>
                    <p>O Segredo da Ilha Perdida</p>
                </a>
                <a class="timeline-item" href="{{ '/atividades/promessas26.html' | relative_url }}">
                    <time datetime="2026-06-20">20 jun 2026</time>
                    <h3>Promessas 2026</h3>
                    <p>Fotografias e memórias da cerimónia</p>
                </a>
            </div>
        </section>
    </div>
</div>
