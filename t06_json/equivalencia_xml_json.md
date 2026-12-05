# T6 – Equivalência XML ↔ JSON

Ficheiros desta pasta: `catalogo.xml` e `catalogo.xsd` (origem), `catalogo.json`, `catalogo.schema.json` (JSON Schema draft 2020-12), `testes/catalogo_invalido.json` e `testes/catalogo_sintaxe_invalida.json`.

O `catalogo.json` foi obtido do `catalogo.xml` por script e contém os mesmos 20 documentos (5 livro, 5 artigo, 5 tese, 5 multimedia). Validador usado: Python `jsonschema` 4.26 (draft 2020-12, com verificação de `format`). O `catalogo.json` valida sem erros contra o schema.

## 1. Tabela de mapeamento XML → JSON

| Construção XML | Exemplo no catálogo | Equivalente em JSON | Perda ou adaptação |
|---|---|---|---|
| Elemento simples | `<cdu>741.5</cdu>` | Propriedade string: `"cdu": "741.5"` | Tipo passa a ser escolhido por nós (string, number, integer). `anoPublicacao` e `paginas` passam a `integer`. |
| Elemento composto | `<livro>…</livro>` | Objeto aninhado: `"detalhe": {…}` | O nome do elemento (`livro`) passa a valor de `tipo`; a ordem dos filhos (`xs:sequence`) deixa de ser garantida. |
| Atributo | `id="DOC-0001"`, `edicao="1"`, `subtema` | Propriedade normal do objeto | JSON não distingue atributo de elemento; perde-se essa informação. Os `default` do XSD (`edicao`, `versao`) ficam só como anotação `default` no schema, não são aplicados. |
| Namespaces | `xmlns`, `dc:`, `adm:` | Não existem; prefixos e URIs desaparecem. Os dados `adm:` ficam agrupados em `administrativo` | Perde-se a origem semântica de cada campo (Dublin Core vs. administrativo). O `targetNamespace` pode registar-se no `$id` do schema. |
| Elementos repetidos | vários `<dc:creator>`, `<dc:subject>`, `<relacionado>` | Array: `"criadores": [...]` | `maxOccurs="unbounded"` → array; `minOccurs=1` → `minItems: 1`. Os arrays têm de ser homogéneos (só strings). |
| Conteúdo misto | `<resumo>Percorre a <termo>banda desenhada</termo>…</resumo>` | Objeto `{"texto": "…", "termos": ["banda desenhada", …]}` | Perda: a posição de cada `<termo>` dentro da frase. O texto completo mantém-se, mas os termos passam a lista à parte. |
| Escolha (`xs:choice`) | `livro` | `artigo` | `tese` | `multimedia` | `"detalhe": {"oneOf": [...]}` com `"tipo"` fixo (`const`) em cada variante | Passa a existir um campo `tipo` que no XML estava implícito no nome do elemento. |
| Enumeração | `TipoFormatoMultimedia`, `adm:estado` | `enum` | Sem perda. |
| Restrições de padrão | `DOC-\d{4}`, ISBN, DOI, CDU | `pattern` (com `^` e `$`) | No XSD o padrão é implicitamente ancorado; em JSON Schema tem de se ancorar explicitamente. |
| Datas e números | `xs:date`, `xs:gYear`, `xs:decimal` | `format: date`, `integer` com `minimum`/`maximum`, `number` | `format` pode não ser verificado por todos os validadores. `22.50` passa a `22.5` (o zero final perde-se). |
| Chaves únicas e referências | `xs:key` / `xs:keyref` (`@ref` → `@id`) | `relacionados` guarda os ids como strings; `uniqueItems` evita repetições dentro de um documento | Perda importante: JSON Schema não verifica que cada `DOC-xxxx` referido exista nem que os `id` sejam únicos no catálogo. Teria de ser feito por código. |
| Texto especial | `&quot;`, `&amp;` | Aspas e `&` normais; aspas escapadas `\"` quando necessário | Sem perda; as entidades XML deixam de existir. |
| Comentários e ordem | `<!-- … -->`, ordem dos elementos | Sem equivalente | JSON não tem comentários; a ordem das chaves de um objeto não tem significado. |

## 2. Comparação de tamanhos

| Ficheiro | Bytes | Diferença face ao XML |
|---|---|---|
| `catalogo.xml` | 28608 | – |
| `catalogo.json` (indentado, 2 espaços) | 29539 | +3.25 % |
| `catalogo.json` (minificado) | 20376 | -28.78 % |

O JSON indentado mede-se tal como foi entregue. Na versão minificada retiram-se os espaços e as mudanças de linha; o XML também poderia ser minificado, por isso a comparação mais justa é entre os dois ficheiros nas mesmas condições.

## 3. Testes de validação

### 3.1 `testes/catalogo_invalido.json` (erros semânticos)

Cópia do catálogo válido com 14 erros introduzidos de propósito. Mensagens do validador (em inglês, tal como saem):

| # | Localização | Regra violada | Mensagem do validador |
|---|---|---|---|
| 1 | `$.catalogo.documentos[0].id` | `pattern` | 'DOC-12' does not match '^DOC-\\d{4}$' |
| 2 | `$.catalogo.documentos[1].ano_publicacao` | `minimum` | 1850 is less than the minimum of 1900 |
| 3 | `$.catalogo.documentos[2].criadores` | `minItems` | [] should be non-empty |
| 4 | `$.catalogo.documentos[3].administrativo.estado` | `enum` | 'perdido' is not one of ['disponivel', 'emprestado', 'reservado', 'arquivo'] |
| 5 | `$.catalogo.documentos[4]` | `additionalProperties` | Additional properties are not allowed ('extra' was unexpected) |
| 6 | `$.catalogo.documentos[5]` | `required` | 'titulo' is a required property |
| 7 | `$.catalogo.documentos[6].data` | `format` | '2013/01/01' is not a 'date' |
| 8 | `$.catalogo.documentos[7].relacionados` | `uniqueItems` | ['DOC-0003', 'DOC-0003'] has non-unique elements |
| 9 | `$.catalogo.documentos[8].detalhe` | `oneOf` | {'tipo': 'artigo', 'doi': 'doi-invalido', 'revista': 'International Journal of Cultural Studies', 'volume':... |
| 10 | `$.catalogo.documentos[9].administrativo.hash_ficheiro` | `pattern` | 'abc123' does not match '^[a-f0-9]{64}$' |
| 11 | `$.catalogo.repositorio` | `const` | 'BiblioPI' was expected |
| 12 | `$.meta.contacto` | `format` | 'sem-arroba' is not a 'email' |
| 13 | `$.meta.gerado_em` | `format` | 'ontem' is not a 'date-time' |
| 14 | `$.meta.origem` | `format` | 'isto não é um uri' is not a 'uri' |

No erro de `oneOf` (DOC-0009), o validador não diz qual campo falhou (o `doi`) porque nenhuma das 4 variantes aceita o objeto; é uma limitação do `oneOf` em relação ao `xs:choice`.

### 3.2 `testes/catalogo_sintaxe_invalida.json` (erro de sintaxe)

Falta uma vírgula depois de `"repositorio": "BiblioPI"` e há uma vírgula a mais em `"subtema"`. O ficheiro nem chega a ser validado contra o schema, porque o parser falha primeiro:

```
Expecting ',' delimiter: line 11 column 5 (char 273)
```

## 4. Análise comparativa XML vs JSON (a preencher)

Critérios (mínimo 8) para comparar XML e JSON neste catálogo. As colunas ficam por preencher com a vossa análise, que pode usar os números das secções 1 a 3.

| # | Critério | XML | JSON |
|---|---|---|---|
| 1 | Tamanho / verbosidade | | |
| 2 | Legibilidade para humanos | | |
| 3 | Validação (XSD vs JSON Schema) | | |
| 4 | Integridade referencial (`key`/`keyref`) | | |
| 5 | Conteúdo misto e documentos de texto | | |
| 6 | Namespaces e reutilização de vocabulários | | |
| 7 | Facilidade de processamento em código e em APIs | | |
| 8 | Suporte de ferramentas e transformação (XSLT, XPath vs jq) | | |

## 5. Recomendação para o BiblioPI (a preencher)

Fundamentar a escolha para três usos: **armazenamento**, **intercâmbio** e **API**.

| Uso | Formato recomendado | Justificação |
|---|---|---|
| Armazenamento | | |
| Intercâmbio | | |
| API | | |
