>P5: Explique os três tipos de metadados e as três funções das marcas (estrutura, forma, semântica). Distinga marcação estruturada de marcação não estruturada.

Metadados são «dados sobre dados» que permitem descrever, identificar, gerir e recuperar documentos:

- **Descritivos:** o «cartão de visita» do recurso – título, autor, resumo, palavras-chave, datas; permitem encontrar um documento sem abrir o texto integral (no BiblioPI, `dc:title` e `dc:creator`).
- **Estruturais:** explicam a organização interna e a relação entre componentes, como os capítulos de uma tese ligados à obra ou as faixas de um recurso áudio.
- **Administrativos:** apoiam a gestão do ficheiro – direitos de autor, licença, formato, tamanho, software de criação e política de retenção (no BiblioPI, os elementos do namespace `adm`).

As marcas inseridas no texto têm três funções:

- **Estrutura:** organizar o texto em secções lógicas, como títulos e capítulos (`h1`, `h2`);
- **Forma:** controlar o aspeto visual, com formatações como negrito ou itálico;
- **Semântica:** dar significado ao conteúdo, indicando o papel de elementos como autor, data ou local (`<dc:creator>`, `<time>`).

A marcação não estruturada (Markdown, RTF) é simples e fácil de usar por pessoas, mas não garante interpretação uniforme por máquinas. A marcação estruturada (SGML, XML, HTML) tem regras formais rigorosas que permitem validação e robustez no tratamento automático. No BiblioPI, o README.md usa marcação não estruturada, pensada para leitura humana, enquanto o catalogo.xml usa marcação estruturada, validada pelo catalogo.xsd.


>P6: Explique ASCII, ISO-8859-1, Unicode e UTF-8. Porque ocorre o mojibake e como se previne em HTML, XML e JSON?

- **ASCII:** 128 caracteres em 7 bits – letras inglesas, dígitos e pontuação; não suporta acentos nem outros alfabetos.
- **ISO-8859-1 (Latin-1):** extensão a 8 bits para línguas da Europa Ocidental, com «é», «ç» e «ã», mas sem grego, cirílico ou árabe.
- **Unicode:** padrão universal com mais de 140 000 caracteres; atribui a cada um um *code point* (U+00E7 para «ç»), definindo a identidade do carácter, não os bytes.
- **UTF-8:** forma de armazenamento do Unicode com 1 a 4 bytes por carácter; os primeiros 128 coincidem com o ASCII e é o padrão da Web.

O mojibake surge quando um texto é gravado numa codificação e lido noutra; a mistura de ISO-8859-1 com UTF-8 é a causa clássica. Em UTF-8, «ç» ocupa dois bytes, C3 A7 (Yergeau, 2003); lidos como ISO-8859-1, cada byte vira um carácter e «coração» aparece como «coraÃ§Ã£o». No BiblioPI, o risco típico é importar um CSV antigo em Latin-1 como se fosse UTF-8, estragando nomes de autores.

Previne-se declarando a codificação de ponta a ponta e gravando os ficheiros nessa codificação:

- **HTML:** `<meta charset="UTF-8">` no `head` e `Content-Type: text/html; charset=utf-8` no servidor;
- **XML:** `<?xml version="1.0" encoding="UTF-8"?>` na primeira linha;
- **JSON:** o RFC 8259 exige UTF-8 no JSON trocado entre sistemas; nas APIs usa-se `Content-Type: application/json; charset=utf-8` e, se necessário, escapes como `\u00E7` (Bray, 2017).


>P7: Distinga XML bem formado de XML válido. Porque supera o XSD a DTD? Para que servem os namespaces? Indique três critérios para escolher entre XML e JSON.

Um XML bem formado cumpre as regras sintáticas da linguagem: um único elemento raiz, tags bem aninhadas e fechadas, atributos entre aspas e caracteres especiais escapados (`&lt;`, `&amp;`). Um XML válido é bem formado e, além disso, respeita um esquema (DTD ou, preferencialmente, XSD) que define os elementos permitidos, os tipos de dados, a cardinalidade e as restrições. No BiblioPI, `<dc:date>2025-13-40</dc:date>` é bem formado, mas inválido se o catalogo.xsd exigir `xs:date`.

O XSD supera a DTD porque define tipos de dados (inteiros, datas, decimais), enquanto a DTD trata tudo como texto; integra-se com namespaces; é escrito em XML, podendo ser processado pelas mesmas ferramentas; e dá mais controlo sobre ordem e cardinalidade.

Os namespaces evitam colisões de nomes quando se combinam vocabulários num documento. São identificados por URIs únicos: no catálogo, `dc:title` (Dublin Core) distingue-se dos elementos do repositório e do prefixo `adm`.

Três critérios para escolher entre XML e JSON:

1. **Verbosidade:** o JSON é mais compacto, sem tags de fecho; o XML é mais verboso.
2. **Uso dominante:** o JSON domina nas APIs REST e aplicações web e mobile; o XML nos documentos complexos, no SOAP e no intercâmbio B2B.
3. **Tipos e recursos:** o JSON tem tipos nativos (string, number, boolean, null, object, array); o XML trata tudo como texto e depende do XSD, mas oferece atributos, namespaces e conteúdo misto.


>P8: Distinga compressão com e sem perdas. Relacione entropia e comprimento médio do código de Huffman. Em que condições a RLE aumenta o tamanho dos dados?

A compressão sem perdas remove redundâncias e permite reconstruir exatamente o original; aplica-se a dados críticos, texto e programas (RLE, Huffman, Lempel-Ziv). A compressão com perdas elimina detalhes pouco percetíveis e aplica-se a multimédia (JPEG, MP3, MP4). No BiblioPI, o catalogo.xml só admite compressão sem perdas; o vídeo de uma conferência pode usar MP4.

A entropia de cada símbolo calcula-se pela sua probabilidade, Sₓ = −log₂(Pₓ), e o Huffman atribui códigos curtos aos símbolos frequentes e longos aos raros, reduzindo o número médio de bits por símbolo (Teixeira, 2026a). A entropia média, H = Σ Pₓ·Sₓ, é o limite mínimo desse número médio para qualquer código sem perdas, e o comprimento médio do Huffman cumpre H ≤ L < H + 1 (Cover & Thomas, 2006). No exercício L–P das aulas, H ≈ 2,24 e L ≈ 2,26 bits por símbolo: eficiência H/L de cerca de 99 %.

A RLE (*run-length encoding*) substitui cada sequência de símbolos iguais por um par contador + símbolo: «AAAAAA» passa a «6A». Por isso, aumenta o tamanho quando há poucas repetições seguidas: em «ABCD», cada símbolo isolado passa a ocupar dois («1A1B1C1D»), duplicando o tamanho (Salomon & Motta, 2010). É o caso da cadeia A_BIBLIOTECA_DIGITAL_DO_ISPGAYA, que não tem nenhum símbolo repetido consecutivamente.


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
