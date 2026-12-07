---
name: empresa
description: Uma empresa brasileira pelo nome ou pelo CNPJ, com as ferramentas do Atlas Público: cadastro da Receita Federal e sócios, contratos públicos do PNCP, atos do DOU que citam o CNPJ, documentos na CVM, decisões do Cade e da CVM e notícias do Atlas. Use quando a pessoa pedir o que se sabe de uma empresa, quem são os sócios ou que contratos ela tem com o governo.
---

# Empresa

1. Sem o CNPJ, `find_company` (com `uf`, se souber); havendo mais de uma candidata plausível, pergunte qual é.
2. `get_company` com o CNPJ.
3. Conforme o pedido: `get_company_contracts`; `search_cvm_filings` com `cnpj`; `search_regulator_decisions` com `regulator` e `cnpj`; `search_news` com `cnpj`. Com a conta conectada, `search_company_records` traz os contratos (`record_types: ["contracts"]`) ou os atos do DOU que imprimem o CNPJ (`["publications"]`).
4. Leia, cite e relate a cobertura como manda a skill `pesquisa`.

Sempre: CPFs saem mascarados e pessoas não se procuram aqui; não há nota nem faixa de risco; contratos vêm só do PNCP; uma penalidade lida num ato não é sanção, e cadastros de sanções e processos judiciais não fazem parte deste plugin; resultado vazio não prova que o registro não exista.
