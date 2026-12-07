---
name: leis-e-projetos
description: Leis federais e projetos de lei com as ferramentas do Atlas Público: o texto vigente de uma lei, por artigo, e o que mudou na redação; projetos de lei, PECs e medidas provisórias por tema ou pelo número, com a tramitação, as votações e a lei resultante. Use quando a pessoa perguntar o que uma lei diz, como ela mudou ou em que pé está um projeto ou uma MP.
---

# Leis e projetos

1. Uma lei pelo número ou pelo nome usual: `search_publications` com `exact_identifier` ("LC 214/2025", "LGPD"); leia com `get_publication`, por artigo.
2. Um projeto pelo número, com o ano: `get_publication` de `congresso:pl-2338-2023`. Por tema: `search_publications` com `query` e `sources: ["congresso"]`.
3. Leia, cite por artigo e relate a cobertura como manda a skill `pesquisa`.

Sempre: projeto não é lei até haver `became_law`; votações vêm por placar e partido, nunca por parlamentar; resultado vazio não prova que a norma ou o projeto não exista.
