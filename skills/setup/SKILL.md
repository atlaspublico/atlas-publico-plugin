---
name: setup
description: Primeiros passos com o Atlas Público — explica o acesso público e a conexão opcional de conta, mostra as fontes disponíveis e o que perguntar.
---

# Primeiros passos

1. Explique que as consultas públicas não exigem conta. Quando get_research_access estiver disponível, uma conta Atlas Público pode ser conectada pelo fluxo do host para usar seus acessos existentes. Nunca peça senha, token ou pagamento na conversa. Nada é vendido por aqui.
2. Chame `list_sources` e resuma em poucas linhas as coleções disponíveis e o estado de cada fonte. Apresente a busca por tema e a listagem de publicações dos últimos 90 dias no DOU e nos normativos BCB/CMN, o texto vigente da legislação federal consolidada, a busca de projetos de lei por tema e a consulta por identificador no Congresso e as consultas públicas abertas hoje ou pesquisáveis nos últimos 90 dias. O cadastro de empresas é consultado por CNPJ, e uma empresa pode ser encontrada pelo nome. Sem conta, também dá para ver os contratos de uma empresa com órgãos públicos, concursos com inscrições abertas, documentos de companhias abertas na CVM, o cadastro de fundos da CVM, o cadastro de órgãos públicos, as decisões do Cade e da CVM, as notícias do Atlas e, nos Diários Oficiais dos estados, a cobertura, os órgãos e a leitura de um ato. A busca de licitações e a busca de atos nos Diários estaduais exigem conta conectada. Não apresente datas de início do acervo. Explique a consulta de um ato mais antigo por tipo, número e ano apenas quando isso for relevante ao pedido.
3. Sugira três perguntas: "O que a ANVISA publicou nas últimas duas semanas?", "Explique a Resolução BCB nº 80/2021 citando os artigos" e "Quais são os dados cadastrais da empresa de CNPJ 33.000.167/0001-01?".
4. Para a pesquisa em si, siga a skill `pesquisa`.

5. Se a pessoa quiser pesquisa autenticada e as ferramentas estiverem disponíveis, use `get_research_access` (com CNPJ quando aplicável). Não prometa acesso por login ou pagamento: use as permissões devolvidas. Siga a skill `pesquisa` para histórico e evidências empresariais.
6. Se `search_procurements`, `get_procurement` e `read_procurement_document` estiverem disponíveis e a pessoa pedir oportunidades de compras públicas, siga `pesquisa-licitacoes`. São consultas PNCP com os acessos do portal Licitações; elas não consomem a franquia de resumos com IA. Não prometa leitura de anexos cujo texto ainda não esteja armazenado no Atlas.
