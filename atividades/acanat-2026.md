---
layout: default
title: 2026 - Sesimbra | ACANAT
description: "O Acampamento de Natal do Agrupamento 929 - Belém, em Sesimbra, de 18 a 20 de dezembro de 2026."
main_class: pagina-com-hero
ultima_atualizacao: 26/12/2026
---
<style>
    .acanat-media { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; margin: 24px 0; }
    .acanat-media figure { min-width: 0; margin: 0; }
    .acanat-media img, .acanat-media video { display: block; width: 100%; aspect-ratio: 16 / 9; border-radius: 12px; }
    .acanat-media img { object-fit: cover; }
    .acanat-media video { object-fit: contain; }
    .acanat-media figcaption { margin-top: 6px; color: #58656c; font-size: .85rem; }
    @media (max-width: 640px) {
        .acanat-media { grid-template-columns: 1fr; }
    }
</style>
<section class="hero-generico" id="hero">
    <div class="pagina-cabecalho">
        <h1>ACANAT 2026 - Sesimbra</h1>
        <p>O Acampamento de Natal do Agrupamento 929 - Belém.</p>
    </div>
</section>
<div class="espaco-hero-generico" aria-hidden="true"></div>

<div class="pagina-conteudo">
    <section class="conteudo-largura">
        {% include atividades-nav.html %}
        <div class="info-block">
            <h3><span aria-hidden="true">✦ </span>Natal em comunidade</h3>
            <p><strong>Data:</strong> <time datetime="2026-12-18">18</time> a <time datetime="2026-12-20">20 de dezembro de 2026</time></p>
            <p><strong>Local:</strong> Sesimbra</p>
            <p><strong>Participantes:</strong> todas as secções do Agrupamento</p>
            <p><strong>O sentido do Natal:</strong> O nascimento de Jesus inspira-nos à esperança, à simplicidade e à partilha.</p>
        </div>
        <p>De 18 a 20 de dezembro de 2026, o Agrupamento acampou em Sesimbra. Participaram as quatro secções: Alcateia, Flotilha, Frota e Comunidade.</p>
        <div class="acanat-media" aria-label="Fotografias e vídeo do ACANAT 2026">
            <figure>
                <video controls preload="metadata" aria-label="Vídeo do ACANAT 2026">
                    <source src="{{ '/assets/img/atividades/26acanat-video.mp4' | relative_url }}" type="video/mp4">
                    O teu navegador não suporta a reprodução deste vídeo.
                </video>
                <figcaption>Vídeo do ACANAT 2026.</figcaption>
            </figure>
            <figure>
                <img src="{{ '/assets/img/atividades/26acanat-1.jpeg' | relative_url }}" alt="Participantes do ACANAT 2026 reunidos em Sesimbra" width="550" height="309" loading="lazy">
                <figcaption>Participantes do ACANAT 2026.</figcaption>
            </figure>
        </div>
    </section>
</div>
