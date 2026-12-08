>P9: Descreva a hierarquia de memória e explique porque o RAID não substitui o backup. Compare os modelos de base de dados relacional, documental, chave-valor e em grafo.

A hierarquia de memória organiza o armazenamento em camadas segundo o compromisso custo/capacidade/velocidade: quanto mais rápido o meio, mais caro por gigabyte e menor a capacidade. No topo estão os registos do processador e as caches; depois a RAM, volátil; abaixo os meios secundários (SSD, NVMe, HDD); e, na base, o armazenamento terciário, como fitas LTO. No BiblioPI, o índice de pesquisa ficaria em NVMe e o arquivo de longo prazo em fita.

O RAID combina discos para redundância e/ou desempenho e protege contra a falha física de um disco. Não substitui o backup porque replica de imediato qualquer alteração em todos os discos: se um bibliotecário apagar o catálogo ou um ransomware o cifrar, o RAID reproduz o erro. Só um backup, idealmente segundo a regra 3-2-1-1-0, permite recuperar uma versão anterior.

- **Relacional:** tabelas, linhas e colunas, com chaves primárias e estrangeiras e SQL; dominante em sistemas transacionais. No BiblioPI: utilizadores, empréstimos e multas.
- **Documental:** documentos JSON/BSON em coleções, com esquema flexível (MongoDB). Serve o catálogo, cujos metadados variam por tipo de documento.
- **Chave-valor:** pares chave→valor de acesso ultrarrápido (Redis). Serve sessões e cache de pesquisas.
- **Grafo:** nós e arestas com propriedades (Neo4j). Serve as relações entre documentos, autores e assuntos.


>P10: Compare os modelos de recuperação booleano, vetorial e probabilístico. Explique o índice invertido, a recuperação semântica, o RAG e os riscos de privacidade nos registos de pesquisa e nos índices.

O modelo boolean trata os documentos como conjuntos de termos e usa AND, OR e NOT; é simples e exato, mas não ordena por relevância e é sensível a reformulações. O vetorial representa documentos e consultas como vetores num espaço de termos e ordena-os pela similaridade do cosseno, permitindo correspondência parcial e ranking. O probabilístico estima a probabilidade de um documento ser relevante para a consulta, com bases como o BM25 (Teixeira, 2026b). No BiblioPI, «tese AND 2025 NOT relatório» é uma consulta booleana; o modelo vetorial ordenaria as teses pela proximidade à pesquisa.

O índice invertido evita percorrer toda a coleção (*full scan*): mapeia cada termo para a lista de documentos, e posições, em que ocorre (ex.: «huffman» → DOC-0003, DOC-0011). A recuperação semântica vai além das palavras-chave e procura a intenção e o significado, usando ontologias e pesquisa vetorial. O RAG recupera passagens relevantes e fornece-as como contexto a um LLM, reduzindo alucinações e ancorando as respostas em fontes.

Quanto à privacidade, os registos de pesquisa revelam intenções sensíveis, como pesquisas repetidas sobre uma doença. Deve minimizar-se a retenção desses registos, cifrá-los e controlar quem lhes acede. O RGPD, incluindo o princípio da minimização, aplica-se também aos índices e às cópias derivadas: apagar o documento-fonte e esquecer o índice é um erro de conformidade.


>P11: Distinga classificação supervisionada de não supervisionada, e taxonomia, folksonomia e vocabulário controlado. Explique o papel das expressões regulares na extração e validação de informação e analise, componente a componente, três dos pattern usados no trabalho. Comente o enviesamento semântico nos sistemas de classificação.

A classificação supervisionada aprende com exemplos rotulados (features → treino → validação → previsão), como Naïve Bayes; a não supervisionada (clustering, ex.: K-means) descobre grupos sem rótulos. A taxonomia é uma hierarquia fixa (Documento > Texto > Tese); a folksonomia são etiquetas livres dos utilizadores; o vocabulário controlado fixa termos para evitar sinónimos.

As expressões regulares descrevem padrões de texto e servem para extrair informação, como encontrar um ISBN num resumo (Friedl, 2006), e para validar formatos através de `pattern` no XSD e no JSON Schema (Teixeira, 2026d). No XSD o padrão aplica-se ao valor inteiro; no JSON Schema é preciso ancorá-lo com `^` e `$` (Biron & Malhotra, 2004; Wright et al., 2022). Componentes, segundo a sintaxe descrita por Friedl (2006):

- `DOC-[0-9]{4}` (id): literal «DOC-», classe `[0-9]` (um dígito) e quantificador `{4}` (exatamente quatro).
- `97[89][0-9]{10}` (ISBN-13): literal «97», classe `[89]` (prefixo 978 ou 979) e mais dez dígitos; não verifica o dígito de controlo (International ISBN Agency, 2017).
- `10\.[0-9.]+/\S+` (DOI): «10», ponto escapado `\.`, `[0-9.]+` para o código do registante, «/» e `\S+`, um ou mais caracteres sem espaço (International DOI Foundation, 2017).

O enviesamento semântico surge porque embeddings e LLM absorvem estereótipos de género, etnia ou profissão: a semântica aprendida não é neutra e pode desvalorizar autores sub-representados no BiblioPI. Mitiga-se com auditoria, dados curados e supervisão humana.


## Referências
### Fontes externas

Biron, P. V., & Malhotra, A. (Eds.). (2004). *XML Schema part 2: Datatypes second edition* (Apêndice F – Regular expressions). W3C. https://www.w3.org/TR/xmlschema-2/

Bray, T. (Ed.). (2017). *The JavaScript Object Notation (JSON) data interchange format* (RFC 8259). IETF. https://www.rfc-editor.org/rfc/rfc8259

Cover, T. M., & Thomas, J. A. (2006). *Elements of information theory* (2.ª ed.). Wiley.

Friedl, J. E. F. (2006). *Mastering regular expressions* (3.ª ed.). O'Reilly Media.

International DOI Foundation. (2017). *DOI handbook: 2 Numbering*. https://www.doi.org/doi_handbook/2_Numbering.html

International ISBN Agency. (2017). *ISBN users' manual* (7.ª ed. internacional). https://www.isbn-international.org/content/isbn-users-manual/29

Salomon, D., & Motta, G. (2010). *Handbook of data compression* (5.ª ed.). Springer.

Wright, A., Andrews, H., & Hutton, B. (Eds.). (2022). *JSON Schema Validation: A vocabulary for structural validation of JSON* (Draft 2020-12, draft-bhutton-json-schema-validation-01). IETF. https://json-schema.org/draft/2020-12/json-schema-validation

Yergeau, F. (2003). *UTF-8, a transformation format of ISO 10646* (RFC 3629). IETF. https://www.rfc-editor.org/rfc/rfc3629
