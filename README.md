# Atlas Público

![Atlas Público](.claude-plugin/icon.png)

Pesquise normas, leis, empresas e licitações brasileiras com referências às fontes oficiais.

Atos do Diário Oficial da União (Seção 1) e normativos do Banco Central e do Conselho Monetário Nacional por tema, período, órgão ou identificador: a busca por tema e as listagens cobrem os últimos 90 dias, e atos anteriores podem ser lidos pelo identificador. Legislação federal consolidada por artigo, com as alterações de redação detectadas. Projetos de lei, PECs e medidas provisórias por tema ou pelo identificador, com tramitação, votações agregadas e vetos quando identificados. Consultas e audiências públicas, com prazos e formas de participação. Órgãos públicos (sigla, nome ou CNPJ) e quais publicaram no Diário Oficial da União no período.

Empresas pelo CNPJ (cadastro da Receita Federal, quadro societário, contagens de contratos públicos e situação no Banco Central quando disponível) ou pelo nome, e os contratos delas com órgãos públicos no PNCP. Concursos públicos com inscrições abertas, documentos que companhias abertas entregaram à CVM e o cadastro de fundos da CVM. Nos Diários Oficiais estaduais, a cobertura, os órgãos e o texto de um ato.

A pesquisa pública funciona sem conta. Com a conta Atlas Público conectada, e conforme os acessos da conta, o conector também pesquisa publicações além dos últimos 90 dias, os contratos de uma empresa por CNPJ, contratos públicos por objeto, órgão e local, empresas por estado, município e atividade, atos dos Diários estaduais por estado, órgão e tipo e as licitações do PNCP, inclusive pelos itens, e lê os textos já armazenados no Atlas.

As ferramentas só consultam e leem: não criam monitores nem alertas, não fazem OCR e não exportam dados em massa. Sanções, processos judiciais e Contrata+Brasil estão fora do escopo. As respostas dizem a fonte, o período e as limitações; ausência de resultado não comprova inexistência. Confira o original e eventuais retificações antes de tomar decisões.

## O que é preciso

Nada para a pesquisa pública. A pesquisa com a conta exige uma conta Atlas Público verificada; o que ela alcança segue os acessos atuais da conta.

## Como instalar

Instale o plugin pelo diretório do Claude e conecte o Atlas Público em Conectores, na página do plugin.

Use as ferramentas públicas sem conta. Quando uma pergunta pedir a conta, o Claude mostra Conectar: entre com sua conta Atlas Público e autorize. O Claude repete a consulta em seguida. Para desconectar, remova o conector no Claude.

## Skills

- `setup`: Primeiros passos com o Atlas Público — explica o acesso público e a conexão opcional de conta, mostra as fontes disponíveis e o que perguntar.
- `pesquisa`: Pesquisa de atos regulatórios brasileiros oficiais (Diário Oficial da União Seção 1 por agência, normativos do Banco Central e do CMN, a legislação federal consolidada do Planalto), dos projetos de lei do Congresso (por tema ou número), do cadastro de empresas da Receita Federal (por CNPJ ou pelo nome), dos contratos públicos do PNCP (licitações, com a conta conectada), dos Diários Oficiais estaduais, dos concursos públicos e dos documentos e fundos da CVM, com as ferramentas do Atlas Público — delimitar o tema e o período, localizar um ato ou uma lei citada, ler o texto por artigo, ver o que mudou numa lei, montar a cronologia e citar por artigo, relatando o que não foi coberto. Use quando a pessoa pedir o que foi publicado sobre um tema regulatório ou por uma agência, a explicação de um ato ou de um artigo de lei, a evolução de uma regra, dados de uma empresa e seus contratos com o governo, licitações ou concursos abertos, ou fatos relevantes de uma companhia.
- `pesquisa-licitacoes`: Pesquise oportunidades PNCP (também pelos itens), consulte uma licitação e leia texto de documento já extraído no Atlas Público, com a conta conectada. Use para encontrar compras públicas por objeto, local, órgão ou prazo e examinar os itens e a documentação de uma oportunidade.

## Dados

Todas as ferramentas só consultam e leem. Nenhuma cria, altera ou apaga dados.

O plugin não executa programas: declara um único servidor MCP remoto, `https://conectar.atlaspublico.com.br/mcp`, que recebe os argumentos de cada ferramenta chamada.

Para pedir a revogação do acesso da conta conectada no Atlas, escreva para privacidade@atlaspublico.com.br.

## Suporte e privacidade

- Suporte: https://atlaspublico.com.br/contato
- Privacidade: https://atlaspublico.com.br/privacidade
- Termos: https://atlaspublico.com.br/termos
- Documentação: https://atlaspublico.com.br/integracoes/claude
