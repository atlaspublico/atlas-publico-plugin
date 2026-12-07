---
name: publicacoes-do-orgao
description: O que um órgão público publicou no Diário Oficial da União ou no Diário Oficial do seu estado, com as ferramentas do Atlas Público, num período ou sobre um tema. Use quando a pessoa pedir os atos de uma agência, ministério, autarquia ou secretaria estadual.
---

# Publicações do órgão

1. Federal: `search_publications` com `issuing_bodies` (sigla ou nome; `search_issuing_bodies` encontra o órgão pelo CNPJ ou por parte do nome) e o período; leia com `get_publication`.
2. Estadual: `list_state_gazette_bodies` com `uf` (o `body_id` e os tipos de ato); com a conta conectada, `search_state_gazettes`; leia com `get_state_gazette_act`.
3. Leia, cite e relate a cobertura como manda a skill `pesquisa`.

Sempre: diga quantos atos individuais a listagem deixou de fora; `NOT_COVERED` não é ausência de atos; CPFs saem mascarados; uma penalidade publicada não é sanção; resultado vazio não prova que o ato não exista.
