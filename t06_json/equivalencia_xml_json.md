# T6 – Equivalência XML ↔ JSON

Ficheiros desta pasta: `catalogo.json`, `catalogo.schema.json` (JSON Schema draft 2020-12), `testes/catalogo_invalido.json` e `testes/sintaxe_invalida.json`. Origem: `t05_xml/catalogo.xml` e `t05_xml/catalogo.xsd`.

O `catalogo.json` foi construído a partir do `catalogo.xml`, seguindo o mapeamento da secção 1, e contém os mesmos 20 documentos (5 livro, 5 artigo, 5 tese, 5 multimedia). Os identificadores, títulos, criadores, relações e dados administrativos foram conferidos um a um com o XML. Validador usado: jsonschemavalidator.net (draft 2020-12). O `catalogo.json` valida sem erros contra o schema; as capturas estão em `evidencias/t06_*.png`.

## 1. Tabela de mapeamento XML → JSON

| Construção XML | Exemplo no catálogo | Equivalente em JSON | Perda ou adaptação |
|---|---|---|---|
| Elemento simples | `<cdu>741.5</cdu>` | Propriedade string: `"cdu": "741.5"` | Tipo passa a ser escolhido por nós (string, number, integer). `anoPublicacao` e `paginas` passam a `integer`. |
| Elemento composto | `<livro>…</livro>` | Objeto aninhado: `"detalhe": {…}` | O nome do elemento (`livro`) passa a valor de `tipo`; a ordem dos filhos (`xs:sequence`) deixa de ser garantida. |
| Atributo | `id="DOC-0001"`, `edicao="1"`, `subtema`, `pais="PT"` | Propriedade normal do objeto. O `pais` da editora, revista, instituição ou plataforma passa a `pais_editora`, `pais_revista`, `pais_instituicao` ou `pais_plataforma`, dentro do `detalhe` | JSON não distingue atributo de elemento; perde-se essa informação. Os `default` do XSD (`edicao`, `versao`) ficam só como anotação `default` no schema, não são aplicados. |
| Namespaces | `xmlns`, `dc:`, `adm:` | Não existem; prefixos e URIs desaparecem. Os dados `adm:` ficam agrupados em `administrativo` | Perde-se a origem semântica de cada campo (Dublin Core vs. administrativo). O `targetNamespace` pode registar-se no `$id` do schema. |
| Elementos repetidos | vários `<dc:creator>`, `<dc:subject>`, `<relacionado>` | Array: `"criadores": [...]` | `maxOccurs="unbounded"` → array; `minOccurs=1` → `minItems: 1`. Os arrays têm de ser homogéneos (só strings). |
| Conteúdo misto | `<resumo>Percorre a <termo>banda desenhada</termo>…</resumo>` | Objeto `{"texto": "…", "termos": ["banda desenhada", …]}` | Perda: a posição de cada `<termo>` dentro da frase. O texto completo mantém-se, mas os termos passam a lista à parte. |
| Escolha (`xs:choice`) | `livro`, `artigo`, `tese` ou `multimedia` | `"detalhe": {"oneOf": [...]}` com `"tipo"` fixo (`const`) em cada variante | Passa a existir um campo `tipo` que no XML estava implícito no nome do elemento. |
| Enumeração | `TipoFormatoMultimedia`, `adm:estado` | `enum` | Sem perda. |
| Restrições de padrão | `DOC-\d{4}`, ISBN, DOI, CDU | `pattern` (com `^` e `$`) | No XSD o padrão é implicitamente ancorado; em JSON Schema tem de se ancorar explicitamente. |
| Datas e números | `xs:date`, `xs:gYear`, `xs:decimal` | `format: date`, `integer` com `minimum`/`maximum`, `number` | `format` pode não ser verificado por todos os validadores. `22.50` passa a `22.5` (o zero final perde-se). |
| Chaves únicas e referências | `xs:key` / `xs:keyref` (`@ref` → `@id`) | `relacionados` guarda os ids como strings; `uniqueItems` evita repetições dentro de um documento | Perda importante: JSON Schema não verifica que cada `DOC-xxxx` referido exista nem que os `id` sejam únicos no catálogo. Teria de ser feito por código. |
| Texto especial | `&quot;`, `&amp;` | Aspas e `&` normais; aspas escapadas `\"` quando necessário | Sem perda; as entidades XML deixam de existir. |
| Comentários e ordem | `<!-- … -->`, ordem dos elementos | Sem equivalente | JSON não tem comentários; a ordem das chaves de um objeto não tem significado. |

## 2. Comparação de tamanhos

| Ficheiro | Bytes | Diferença face ao XML |
|---|---|---|
| `catalogo.xml` | 30327 | – |
| `catalogo.json` (indentado, 2 espaços) | 30054 | -0.90 % |
| `catalogo.json` (minificado) | 20711 | -31.71 % |

Os tamanhos foram medidos com fins de linha LF. Os ficheiros entregues têm fins de linha CRLF, do Windows, que ocupam mais 1 byte por mudança de linha: o XML tem 609 e passa a 30936 bytes, e o JSON indentado tem 890 e passa a 30944 bytes. O JSON minificado não tem mudanças de linha, por isso mantém os 20711 bytes.

O XML inclui 11 comentários explicativos (1565 bytes), que o JSON não pode ter. Sem eles, o XML teria 28762 bytes, e o JSON indentado seria 4,49 % maior.

O JSON indentado mede-se tal como foi entregue. Na versão minificada retiram-se os espaços e as mudanças de linha; o XML também poderia ser minificado, por isso a comparação mais justa é entre os dois ficheiros nas mesmas condições.

## 3. Testes de validação

### 3.1 `testes/catalogo_invalido.json` (erros semânticos)

Cópia do catálogo válido com 14 erros introduzidos de propósito, cada um a violar uma regra diferente. Foi feita antes de o catálogo ter o país das entidades, que é opcional, por isso não tem as propriedades `pais_…`. O jsonschemavalidator.net mostra 30 mensagens: as 14 abaixo mais 16 que vêm do `oneOf` (ver nota). Mensagens do validador, tal como saem:

| # | Localização | Regra violada | Mensagem do validador |
|---|---|---|---|
| 1 | `meta.gerado_em` | `format` (date-time) | String 'ontem' does not validate against format 'date-time'. |
| 2 | `meta.origem` | `format` (uri) | String 'isto não é um uri' does not validate against format 'uri'. |
| 3 | `meta.contacto` | `format` (email) | String 'sem-arroba' does not validate against format 'email'. |
| 4 | `catalogo.repositorio` | `const` | Value "OutraBiblioteca" does not match const. |
| 5 | `documentos[0].id` | `pattern` | String 'DOC-12' does not match regex pattern '^DOC-\d{4}$'. |
| 6 | `documentos[1].ano_publicacao` | `minimum` | Integer 1850 is less than minimum value of 1900. |
| 7 | `documentos[2].criadores` | `minItems` | Array item count 0 is less than minimum count of 1. |
| 8 | `documentos[3].administrativo.estado` | `enum` | Value "perdido" is not defined in enum. |
| 9 | `documentos[4]` | `additionalProperties` | Property 'extra' has not been defined and the schema does not allow additional properties. |
| 10 | `documentos[5]` | `required` | Required properties are missing from object: titulo. |
| 11 | `documentos[6].data` | `format` (date) | String '2013/01/01' does not validate against format 'date'. |
| 12 | `documentos[7].relacionados` | `uniqueItems` | Non-unique array item at index 1. |
| 13 | `documentos[8].detalhe` | `oneOf` | JSON is valid against no schemas from 'oneOf'. |
| 14 | `documentos[9].administrativo.hash_ficheiro` | `pattern` | String 'abc123' does not match regex pattern '^[a-f0-9]{64}$'. |

**Nota sobre o `oneOf` (erro 13).** O DOC-0009 é um artigo com o `doi` inválido ('doi-invalido'). O validador testa o objeto contra as 4 variantes (livro, tese, multimédia e artigo) e acrescenta 16 mensagens, uma por cada regra que cada variante viola. Só a mensagem sobre o padrão do DOI, `String 'doi-invalido' does not match regex pattern '^10\.\d{4,9}/[A-Za-z0-9._-]+$'.`, indica o erro real. As outras 15 são ruído das variantes que não correspondem ao tipo 'artigo' (`tipo` com valor errado, propriedades não permitidas e propriedades obrigatórias em falta). É uma limitação do `oneOf` em relação ao `xs:choice`, onde o XSD aponta diretamente o elemento errado.

### 3.2 `testes/sintaxe_invalida.json` (erro de sintaxe)

Falta uma vírgula depois de `"repositorio": "BiblioPI"` (linha 10) e há vírgulas a mais em `"subtema": "Cultura Pop",,,` (linha 11). O ficheiro nem chega a ser validado contra o schema, porque o parser falha primeiro. O jsonschemavalidator.net mostra «Error parsing JSON», com a seguinte mensagem, e marca a linha 11:

```
After parsing a value an unexpected character was encountered: ".
```

O erro é apanhado na linha 11 e não na 10, porque é aí que o parser encontra o `"subtema"` quando esperava uma vírgula ou o fecho do objeto.

## 4. Análise comparativa XML vs JSON

Os números vêm da secção 2 (XML com 30327 bytes; JSON indentado com 30054 bytes; JSON minificado com 20711 bytes).

| # | Critério | XML | JSON |
|---|---|---|---|
| 1 | Tamanho / verbosidade | Cada valor é repetido na etiqueta de abertura e na de fecho, e há prefixos de namespace. Fica com 30327 bytes, dos quais 1565 são comentários. | Só tem as chaves e os delimitadores. Indentado, mede 30054 bytes (−0,90 %), quase o mesmo que o XML, porque a indentação pesa; minificado, mede 20711 bytes (−31,71 %). |
| 2 | Legibilidade para humanos | Fácil de ler em documentos com texto, mas as etiquetas e os namespaces carregam a leitura. Permite comentários. | Mais curto e direto para dados estruturados. Não tem comentários. |
| 3 | Validação (XSD vs JSON Schema) | O XSD é muito completo: tipos nomeados, `xs:choice`, conteúdo misto e valores por omissão. É um padrão do W3C, estável há muitos anos. | O JSON Schema (draft 2020-12) cobre `pattern`, `enum`, `oneOf` e `format`, mas os validadores podem não verificar o `format`. Os erros do `oneOf` são menos claros (ver 3.1). |
| 4 | Integridade referencial | `xs:key` e `xs:keyref` garantem que os `id` são únicos e que cada `relacionado` aponta para um documento que existe. | Não há equivalente. `uniqueItems` só evita repetições dentro de um array, e a existência dos `DOC-xxxx` referidos teria de ser verificada à parte. |
| 5 | Conteúdo misto e documentos de texto | Suporta nativamente texto com marcas no meio (`<termo>` dentro do `<resumo>`), sem perder a posição. | Não suporta. Separámos `texto` e `termos`, e perde-se a posição de cada termo. |
| 6 | Namespaces e reutilização de vocabulários | Os namespaces (`dc:`, `adm:`) misturam vocabulários sem conflitos de nomes e mantêm a origem de cada campo (Dublin Core). | Não existem; os prefixos desaparecem e a origem semântica perde-se (só a podemos sugerir com agrupamentos como `administrativo`). |
| 7 | Processamento em código e em APIs | Exige um analisador próprio e navegação por elementos e atributos. É mais pesado de manipular. | Corresponde diretamente a objetos e arrays da maioria das linguagens, e é o formato habitual das APIs web. |
| 8 | Suporte de ferramentas e transformação | Tem XPath e XSLT para consultar e transformar, e muito suporte em bibliotecas e repositórios institucionais. | Tem `jq` e suporte em praticamente todas as linguagens, mas sem uma linguagem de transformação padronizada tão completa como o XSLT. |
| 9 | Tipos de dados | Todos os valores são texto; os tipos vêm do XSD (`xs:date`, `xs:decimal`), o que preserva, por exemplo, `22.50`. | Tem número, booleano, texto, array e objeto, mas `22.50` passa a `22.5`. |

## 5. Recomendação para o BiblioPI

Não propomos um formato único, mas uma divisão de funções. O XML é a fonte de verdade dos registos e o JSON serve os utilizadores e as aplicações.

| Uso | Formato recomendado | Justificação |
|---|---|---|
| Armazenamento | XML (com `catalogo.xsd`) | O registo de cada documento precisa de garantias que só o XSD dá aqui: unicidade dos `id` e relações válidas entre documentos (`xs:key`/`xs:keyref`), resumos com termos marcados no texto (conteúdo misto) e vocabulários separados por namespace (Dublin Core e administrativo). Tudo isto evita perder informação e erros no catálogo. |
| Intercâmbio | XML | A troca de metadados com outras bibliotecas e repositórios usa muito o Dublin Core em XML. Mantemos os namespaces e o esquema, e a outra parte pode validar o ficheiro que recebe com o mesmo XSD. |
| API | JSON (com `catalogo.schema.json`) | As aplicações e o portal lidam melhor com JSON: é mais curto (20711 bytes minificado, contra 30327 do XML), converte-se direto para objetos e é o formato comum das APIs web. O JSON Schema valida o formato dos pedidos e das respostas. |

As perdas da conversão (secção 1) são aceitáveis na API, porque a versão completa e validada continua a ser o XML. Mas a verificação de que cada `DOC-xxxx` referido existe tem de ser feita pelo serviço que gera o JSON, porque o schema não a garante. Esta divisão é coerente com o plano de armazenamento da T8, onde o núcleo é relacional e o catálogo descritivo é exportado em JSON para a pesquisa e a API.
