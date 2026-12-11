# Atlas Público

![Atlas Público](.claude-plugin/icon.png)

Pesquise normas, leis e empresas brasileiras, com referências às fontes oficiais.

Atos do Diário Oficial da União (Seção 1) e normativos do Banco Central e do Conselho Monetário Nacional por tema, período, órgão ou identificador: a busca por tema e as listagens cobrem os últimos 90 dias, e atos anteriores podem ser lidos pelo identificador. Legislação federal consolidada por artigo, com as alterações de redação detectadas. Projetos de lei, PECs e medidas provisórias por tema ou pelo identificador, com tramitação, votações agregadas e vetos quando identificados. Consultas e audiências públicas, com prazos e formas de participação. Órgãos públicos (sigla, nome ou CNPJ) e quais publicaram no Diário Oficial da União no período.

Empresas pelo CNPJ (cadastro da Receita Federal, quadro societário, contagens de contratos públicos e situação no Banco Central quando disponível) ou pelo nome, e os contratos delas com órgãos públicos no PNCP. Concursos públicos com inscrições abertas, documentos de companhias abertas e cadastro de fundos na CVM, decisões do Cade e da CVM e notícias do Atlas. Nos Diários Oficiais estaduais, a cobertura, os órgãos e o texto de um ato.

A pesquisa pública funciona sem conta. Com a conta Atlas Público conectada, e conforme os acessos da conta, o conector também pesquisa publicações além dos últimos 90 dias, os contratos de uma empresa por CNPJ, contratos públicos por objeto, órgão e local, empresas por estado, município, atividade, porte, capital social, data de abertura, matriz ou filial, natureza jurídica, Simples e bairro ou CEP, atos dos Diários estaduais por estado, órgão e tipo e as licitações do PNCP, inclusive pelos itens, e lê os textos já armazenados no Atlas.

As ferramentas só consultam e leem: não criam monitores nem alertas, não fazem OCR e não exportam dados em massa. Cadastros de sanções, processos judiciais e Contrata+Brasil estão fora do escopo. As respostas dizem a fonte, o período e as limitações; ausência de resultado não comprova inexistência. Confira o original e eventuais retificações antes de tomar decisões.

## O que é preciso

Nada para a pesquisa pública. A pesquisa com a conta exige uma conta Atlas Público verificada; o que ela alcança segue os acessos atuais da conta.

## Como instalar

Instale o plugin pelo diretório do Claude e conecte o Atlas Público em Conectores, na página do plugin.

Use as ferramentas públicas sem conta. Quando uma pergunta pedir a conta, o Claude mostra Conectar: entre com sua conta Atlas Público e autorize. O Claude repete a consulta em seguida. Para desconectar, remova o conector no Claude.

## Skills

- `setup`: Primeiros passos com o Atlas Público — explica o acesso público e a conexão opcional de conta, mostra as fontes disponíveis e o que perguntar.
- `pesquisa`: Pesquisa de atos regulatórios brasileiros oficiais (Diário Oficial da União Seção 1 por agência, normativos do Banco Central e do CMN, a legislação federal consolidada do Planalto), dos projetos de lei do Congresso (por tema ou número), do cadastro de empresas da Receita Federal (por CNPJ ou pelo nome), dos contratos públicos do PNCP (licitações, com a conta conectada), dos Diários Oficiais estaduais, dos concursos públicos, dos documentos e fundos da CVM, das decisões do Cade e da CVM e das notícias do Atlas, com as ferramentas do Atlas Público — delimitar o tema e o período, localizar um ato ou uma lei citada, ler o texto por artigo, ver o que mudou numa lei, montar a cronologia e citar por artigo, relatando o que não foi coberto. Use quando a pessoa pedir o que foi publicado sobre um tema regulatório ou por uma agência, a explicação de um ato ou artigo de lei, a evolução de uma regra, dados de uma empresa e seus contratos com o governo, licitações ou concursos abertos, ou fatos relevantes de uma companhia.
- `pesquisa-licitacoes`: Licitações e contratos públicos do PNCP no Atlas Público: pesquise oportunidades (também pelos itens), consulte uma licitação e leia texto de documento já extraído, com a conta conectada; encontre contratos firmados de uma empresa ou por objeto, órgão e local. Use para encontrar compras públicas por objeto, local, órgão ou prazo, examinar os itens e a documentação de uma oportunidade, ou saber quem forneceu o quê a quais órgãos.
- `empresa`: Uma empresa brasileira pelo nome ou pelo CNPJ, com as ferramentas do Atlas Público: cadastro da Receita Federal e sócios, contratos públicos do PNCP, atos do DOU que citam o CNPJ, documentos na CVM, decisões do Cade e da CVM e notícias do Atlas. Use quando a pessoa pedir o que se sabe de uma empresa, quem são os sócios ou que contratos ela tem com o governo.
- `leis-e-projetos`: Leis federais e projetos de lei com as ferramentas do Atlas Público: o texto vigente de uma lei, por artigo, e o que mudou na redação; projetos de lei, PECs e medidas provisórias por tema ou pelo número, com a tramitação, as votações e a lei resultante. Use quando a pessoa perguntar o que uma lei diz, como ela mudou ou em que pé está um projeto ou uma MP.
- `publicacoes-do-orgao`: O que um órgão público publicou no Diário Oficial da União ou no Diário Oficial do seu estado, com as ferramentas do Atlas Público, num período ou sobre um tema. Use quando a pessoa pedir os atos de uma agência, ministério, autarquia ou secretaria estadual.
- `concursos`: Concursos públicos com as ferramentas do Atlas Público: inscrições abertas, previstos ou encerrados, por cargo, local, órgão, banca, área, escolaridade e remuneração, a partir dos editais do DOU e dos Diários estaduais. Use quando a pessoa procurar um concurso ou perguntar sobre um edital.

## Dados

Todas as ferramentas só consultam e leem. Nenhuma cria, altera ou apaga dados.

O plugin não executa programas: declara um único servidor MCP remoto, `https://conectar.atlaspublico.com.br/mcp`, que recebe os argumentos de cada ferramenta chamada.

Para pedir a revogação do acesso da conta conectada no Atlas, escreva para privacidade@atlaspublico.com.br.

## Suporte e privacidade

- Suporte: https://atlaspublico.com.br/contato
- Privacidade: https://atlaspublico.com.br/privacidade
- Termos: https://atlaspublico.com.br/termos
- Documentação: https://atlaspublico.com.br/integracoes/claude
