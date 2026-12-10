# BiblioPI – Repositório Digital

## 1. Identificação

| Campo | Valor |
|---|---|
| Unidade curricular | Processamento de Informação |
| Curso | Licenciatura em Engenharia Informática, ISPGAYA |
| Ano letivo | 2026/2027 |
| Docente | Henrique Teixeira |
| Grupo | 2 |
| Subtema | Cultura Pop |
| Entrega | 09/12/2026 |

| N.º de aluno | Nome completo |
|---|---|
| 2024104849 | David Queirós Monteiro Carido |
| 2024103850 | Luis Filipe Gonçalves Pereira |
| 2024103637 | Tomás Daniel Oliveira Pereira |

## 2. Estrutura de pastas

```
PdI_Grupo2/
├── README.md
├── registo_horas.csv
├── declaracao_honra.md
├── declaracao_honra_assinada.pdf
├── teoria/
│   └── respostas.md
├── t01_registo/
│   ├── inquerito_codebook.md
│   ├── inquerito_dados.csv
│   └── analise_inquerito.xlsx
├── t02_linguagem/
│   ├── ambiguidade.md
│   ├── regras.xml
│   └── regras.json
├── t03_conceitos/
│   ├── mapa_mental.jpg
│   └── mapa_concetual.jpg
├── t04_compressao/
│   ├── compressao.md
│   ├── arvore_comum.xml
│   └── arvore_grupo.json
├── t05_xml/
│   ├── catalogo.xml
│   ├── catalogo.xsd
│   ├── dc_subset.xsd
│   ├── adm.xsd
│   ├── validacao.md
│   └── testes/
│       ├── nao_bem_formado.xml
│       └── catalogo_invalido.xml
├── t06_json/
│   ├── catalogo.json
│   ├── catalogo.schema.json
│   ├── equivalencia_xml_json.md
│   └── testes/
│       ├── catalogo_invalido.json
│       └── sintaxe_invalida.json
├── t07_portal/
│   ├── index.html
│   ├── catalogo.html
│   ├── pesquisa.html
│   ├── requisicao.html
│   └── documentos/
│       ├── doc-0001.html
│       ├── doc-0002.html
│       └── doc-0003.html
├── t08_armazenamento/
│   ├── armazenamento.md
│   └── plano_backup.json
└── evidencias/
    └── capturas PNG das validações
```

## 3. Como validar cada artefacto

Todos os ficheiros de texto estão em UTF-8. As capturas das validações estão na pasta `evidencias/`, com o prefixo da tarefa. Os ficheiros com «–» na coluna Evidência foram verificados sem captura.

| Artefacto | Ferramenta | Passos | Evidência |
|---|---|---|---|
| `t01_registo/inquerito_dados.csv` | VS Code com a extensão CodeSnap | Abrir o ficheiro no VS Code e confirmar na barra de estado a codificação UTF-8. Captar o conteúdo com o CodeSnap e confirmar a linha de cabeçalho, o separador `;`, as 36 linhas (R01–R36) e os acentos corretos (ex.: «Póvoa de Varzim»). | `t01_csv.png` |
| `t01_registo/analise_inquerito.xlsx` | Excel | Abrir a folha `estatisticas` e ativar Fórmulas → Mostrar Fórmulas (Ctrl + `). A captura mostra o início da folha (idade e localidades), onde todos os valores são fórmulas. Confirmar que o ficheiro é .xlsx, sem macros. | `t01_formulas.png` |
| `t02_linguagem/regras.xml` | VS Code com a extensão XML (Red Hat) ou validador XML em linha | Abrir o ficheiro e confirmar que não há erros de bem-formação. | – |
| `t02_linguagem/regras.json` | jsonschemavalidator.net | Colar o JSON à direita, com o esquema `{}` à esquerda, e confirmar que não há erros de sintaxe. | – |
| `t03_conceitos/*.jpg` | Visualizador de imagens | Mapa mental: tema central, pelo menos 6 ramos e no máximo 4 níveis. Mapa concetual: pelo menos 15 proposições conceito–ligação–conceito. | – |
| `t04_compressao/arvore_comum.xml` | VS Code com a extensão XML | Confirmar a bem-formação. | – |
| `t04_compressao/arvore_grupo.json` | jsonschemavalidator.net | Colar o JSON à direita, com o esquema `{}` à esquerda, e confirmar que não há erros de sintaxe. | – |
| `t05_xml/catalogo.xml` | VS Code com a extensão XML (Red Hat) | Abrir a pasta `t05_xml/` inteira, para que o `catalogo.xsd` encontre o `dc_subset.xsd` e o `adm.xsd` importados. Confirmar 0 erros no separador Problemas. | `t05_valido.png` |
| `t05_xml/testes/nao_bem_formado.xml` | VS Code com a extensão XML | Registar a mensagem de cada um dos 3 erros, corrigindo um de cada vez numa cópia de trabalho (ver abaixo). | `t05_nao_bem_formado_1.png` (1.º erro; as mensagens dos 3 erros estão no `validacao.md`) |
| `t05_xml/testes/catalogo_invalido.xml` | VS Code com a extensão XML | Registar as mensagens dos 6 ou mais erros de validade, cada um contra uma regra diferente do XSD. | `t05_invalido.png` |
| `t06_json/catalogo.json` | jsonschemavalidator.net (draft 2020-12) | Colar o `catalogo.schema.json` à esquerda e o `catalogo.json` à direita; confirmar «No errors found». | `t06_valido.png` |
| `t06_json/testes/catalogo_invalido.json` | jsonschemavalidator.net | Mesmo esquema; registar os 6 ou mais erros. | `t06_invalido_1.png` e `t06_invalido_2.png` (a lista de erros, em duas partes) |
| `t06_json/testes/sintaxe_invalida.json` | jsonschemavalidator.net | Registar a mensagem do erro de sintaxe. | `t06_sintaxe.png` |
| `t07_portal/**/*.html` | W3C Nu HTML Checker (validator.w3.org/nu) | Escolher «File upload», enviar cada uma das 7 páginas e confirmar «Document checking completed. No errors or warnings to show.» | `t07_index.png`, `t07_catalogo.png`, … (uma por página) |
| `t08_armazenamento/plano_backup.json` | jsonschemavalidator.net | Colar o JSON à direita, com o esquema `{}` à esquerda, e confirmar que não há erros de sintaxe. | – |

Dois cuidados na validação:

- **XML com `xs:import`:** muitos validadores em linha aceitam só um XSD e não conseguem abrir o `dc_subset.xsd` e o `adm.xsd` importados pelo `catalogo.xsd`. Por isso, o `catalogo.xml` é validado no VS Code, com os quatro ficheiros na mesma pasta.
- **Erros de bem-formação:** os analisadores XML param no primeiro erro fatal. Para documentar os 3 erros do `nao_bem_formado.xml`, corrige-se um de cada vez numa cópia de trabalho e regista-se a mensagem seguinte.

## 4. Distribuição do trabalho

A parte teórica (P1–P11) foi feita por todos os elementos em conjunto, as restantes tarefas T1 a T9 foram divididas pelos três elementos, ficando cada um responsável por três. Todas as horas estão registadas no `registo_horas.csv`.
 
| Elemento | Tarefas da sua responsabilidade | Parte teórica |
|---|---|---|
| 2024104849 - David Queirós Monteiro Carido | T3, T4, T6 | P1–P11, em conjunto |
| 2024103850 - Luis Filipe Gonçalves Pereira | T1, T7, T9 | P1–P11, em conjunto |
| 2024103637 - Tomás Daniel Oliveira Pereira | T2, T5, T8 | P1–P11, em conjunto |

## 5. Verificação cruzada

Cada documento tem de ter o mesmo identificador, o mesmo título e a mesma classificação (tipo e CDU) em todos os sítios onde aparece. A verificação foi feita documento a documento, comparando o `catalogo.xml` com o `catalogo.json`, com a linha do documento no `catalogo.html` e, quando existe, com a sua página de detalhe. O projeto não tem um índice de pesquisa próprio, por isso essa comparação não se aplica.

Na tabela, «OK» significa que o valor coincide com o do `catalogo.xml`. O portal não mostra a CDU, por isso, nas colunas `catalogo.html` e «Página de detalhe», compara-se o ID, o título e o tipo.

| ID | Título | Tipo | CDU | `catalogo.json` | `catalogo.html` | Página de detalhe |
|---|---|---|---|---|---|---|
| DOC-0001 | Os Comics em Portugal: Uma História da Banda Desenhada | Livro | 741.5 | OK | OK | OK |
| DOC-0002 | Videojogos em Portugal: História, Tecnologia e Arte | Livro | 794 | OK | OK | OK |
| DOC-0003 | Convergence Culture: Where Old and New Media Collide | Livro | 316.77 | OK | OK | OK |
| DOC-0004 | Retromania: Pop Culture's Addiction to Its Own Past | Livro | 316.7 | OK | OK | – |
| DOC-0005 | Complex TV: The Poetics of Contemporary Television Storytelling | Livro | 654.197 | OK | OK | – |
| DOC-0006 | Memes in a Digital World: Reconciling with a Conceptual Troublemaker | Artigo | 316.77 | OK | OK | – |
| DOC-0007 | "Cosplay": Imaginative Self and Performing Identity | Artigo | 316.7 | OK | OK | – |
| DOC-0008 | The social mediascape of transnational Korean pop culture: Hallyu 2.0 as spreadable media practice | Artigo | 316.77 | OK | OK | – |
| DOC-0009 | Binge-watching: Video-on-demand, quality TV and mainstreaming fandom | Artigo | 654.197 | OK | OK | – |
| DOC-0010 | Homo Streamius Lusitanus: uma breve análise sobre o recente comportamento do espectador Português em serviços de Streaming e Video-on-Demand | Artigo | 791.43 | OK | OK | – |
| DOC-0011 | A Tradução de Banda Desenhada em Portugal | Tese | 741.5 | OK | OK | – |
| DOC-0012 | Da Estigmatização à Aceitação: A Construção Mediática dos Videojogos em Portugal | Tese | 794 | OK | OK | – |
| DOC-0013 | Subculturas Juvenis e Novos Media: A participação dos jovens nas comunidades de cosplay em Portugal | Tese | 316.7 | OK | OK | – |
| DOC-0014 | Cultura Sul-Coreana em Portugal: O Efeito da "Korean Wave" | Tese | 316.7 | OK | OK | – |
| DOC-0015 | Banzai: O Manga Português e a Construção da Imagem do Japão | Tese | 741.5 | OK | OK | – |
| DOC-0016 | Cinema e Etc. – Ep. 2: conversa com Jorge Leitão Ramos | Multimédia | 791.43 | OK | OK | – |
| DOC-0017 | Pranchas e Balões – Ep. 22: O legado de John Romita Jr. e o documentário de John Barrigana | Multimédia | 741.5 | OK | OK | – |
| DOC-0018 | A Hora da Pop – Ep. 22: Videojogos na biblioteca! | Multimédia | 794 | OK | OK | – |
| DOC-0019 | Rédeas do Jogo #21: Steam Deck 2, Analogue 3D, DLCs em Fighting Games e muito mais! | Multimédia | 794 | OK | OK | – |
| DOC-0020 | Zx Spectrum: De 1982 a Mais Além – Ep. 4 | Multimédia | 004 | OK | OK | – |

Discrepâncias encontradas: nenhuma entre o `catalogo.xml`, o `catalogo.json` e o portal.

## 6. Limitações conhecidas

**T1 - Recolha, registo e tabulação de dados**

- A amostra é de conveniência: 36 respostas recolhidas em dois dias, sobretudo no Grande Porto (Porto e Maia somam 17). Os resultados descrevem estes respondentes e não a população em geral.
- 22 das 36 pessoas nunca usam bibliotecas, por isso as perguntas 11 a 16 têm só 14 respostas.
- A opção «Trabalhor/Estudante» da pergunta 3 tinha uma gralha no formulário. As respostas foram codificadas como trabalhador-estudante.
- A localidade «Caramulo» foi substituída pelo concelho de Tondela, a que pertence. A decisão está documentada no codebook.

**T2 - Linguagem natural, ambiguidade e representação estruturada**

- As regras originais usam termos vagos, como «prazos maiores». Os valores em falta, como os 30 dias dos docentes e a contagem em dias corridos, foram decididos pelo grupo e estão registados em `decisoes` no `regras.xml` e no `regras.json`.
- Algumas frases podiam ser classificadas em mais do que um tipo de ambiguidade. Em cada uma ficou o tipo que o grupo considerou principal.
- O pseudocódigo está em Portugol, com autorização do docente, e cada programa testa um só caso, com valores escritos no código.

**T3 - Concetualização: mapa mental e mapa concetual**

- O mapa concetual mostra só as relações principais do BiblioPI. As regras de empréstimo, como os prazos e as obras raras, ficam de fora.
- Os mapas são entregues como imagem. Para os alterar é preciso o ficheiro original da ferramenta de desenho, que não faz parte da entrega.

**T4 - Compressão sem perdas: Huffman e entropia**

- As duas cadeias são curtas (31 e 34 caracteres). Contando com a tabela de códigos, o resultado fica maior do que o original, com ganhos de −35,08 % e −42,65 %.
- O custo da tabela é uma hipótese do grupo (8 bits para o símbolo, 4 para o comprimento e os bits do código). Outro formato de tabela daria outros valores.
- A entropia trata cada carácter como independente dos outros, por isso não aproveita sequências repetidas, como «BIBLIO».
- Quando há empates, há várias árvores de Huffman possíveis. A regra de desempate usada dá uma delas, e outra regra daria códigos diferentes com o mesmo comprimento médio.

**T5 - Catálogo XML**

- Os padrões do XSD só verificam o formato. Um ISBN com o dígito de controlo errado, ou um DOI que não existe, passam na validação.
- O padrão da CDU aceita só códigos simples, como `741.5`, e não códigos compostos, como `316.7:741.5`.
- Muitos validadores em linha não abrem os XSD importados com `xs:import`, por isso a validação do `catalogo.xml` foi feita no VS Code.

**T6 - Catálogo JSON e equivalência XML ↔ JSON**

- O JSON perde parte da informação do XML, como a distinção entre atributo e elemento, os namespaces e a posição de cada `<termo>` dentro do resumo (secção 1 do `equivalencia_xml_json.md`).
- O JSON Schema não verifica se os IDs em `relacionados` existem no catálogo. No XML isso é garantido pelo `xs:keyref` do XSD.

**T7 - Portal HTML5 semântico, acessível e validado**

- O portal é estático. Os formulários de pesquisa e de requisição enviam para `/pesquisar` e `/submeter`, que não existem, por isso não devolvem resultados.
- Só 3 dos 20 documentos têm página de detalhe (DOC-0001 a DOC-0003).
- A acessibilidade foi verificada pela estrutura semântica e pelo Nu Html Checker, sem testes com leitores de ecrã.

**T8 - Armazenamento e backup**

- O plano de armazenamento e de backup é uma proposta. Não foi montado nem testado num sistema real, por isso os tempos de restauro da secção 7 do `armazenamento.md` são estimativas calculadas a partir da velocidade da rede, e não medições.
- O dimensionamento (60 GB por ano e cerca de 2 000 utilizadores) é uma hipótese do grupo, porque não há dados reais de uso do BiblioPI.

**T9 - Integração, README e verificação final**

- Como o portal não mostra a CDU e só há páginas de detalhe para 3 documentos, a verificação cruzada no portal cobre o ID, o título e o tipo, e só 3 documentos têm a última coluna preenchida.
- A verificação cruzada não inclui um índice de pesquisa, porque o projeto não tem um.

## Fontes

JSON Schema Validator. (s.d.). *JSON Schema validator*. https://www.jsonschemavalidator.net/

W3C. (s.d.). *Nu Html Checker*. https://validator.w3.org/nu/
