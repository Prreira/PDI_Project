# T5 – Validação do catálogo do BiblioPI

## 1. O que validámos e como

Há duas perguntas diferentes a fazer a um ficheiro XML. A primeira é se está bem formado, isto é, se respeita as regras de sintaxe do XML (etiquetas fechadas, atributos entre aspas, uma só raiz). A segunda é se é válido, ou seja, se cumpre as regras do esquema XSD que definimos. Um ficheiro mal formado nem chega à segunda pergunta.

Usámos o `xmllint`, que vem com a biblioteca libxml2, nos três ficheiros de teste:

| Ficheiro | Para que serve |
|---|---|
| `catalogo.xml` | O catálogo verdadeiro, com 20 documentos |
| `catalogo_invalido.xml` | Bem formado, mas com erros de validade |
| `nao_bem_formado.xml` | Com erros de sintaxe |

O esquema principal é o `catalogo.xsd`, que importa o `dc_subset.xsd` (elementos Dublin Core) e o `adm.xsd` (metadados administrativos). Os três têm de estar na mesma pasta, porque o `catalogo.xsd` os procura pelo nome.

Os comandos foram estes:

```bash
# 1. está bem formado?
xmllint --noout catalogo.xml
xmllint --noout catalogo_invalido.xml
xmllint --noout nao_bem_formado.xml

# 2. é válido face ao XSD?
xmllint --noout --schema catalogo.xsd catalogo.xml
xmllint --noout --schema catalogo.xsd catalogo_invalido.xml
```

## 2. Resultados

| Ficheiro | Bem formado | Válido |
|---|---|---|
| `catalogo.xml` | Sim | Sim |
| `catalogo_invalido.xml` | Sim | Não (6 erros) |
| `nao_bem_formado.xml` | Não | Não se chegou a testar |

### 2.1 `catalogo.xml`

O `xmllint` respondeu `catalogo.xml validates`. Os 20 documentos cumprem o esquema: 5 livros, 5 artigos, 5 teses e 5 recursos multimédia. Como o `catalogo.xsd` tem uma chave (`chaveDocumento`) e uma referência a ela (`refDocumentoRelacionado`), a validação também confirma que os `id` são únicos e que todos os `<relacionado ref="...">` apontam para documentos que existem.

### 2.2 `catalogo_invalido.xml`

O ficheiro está bem formado e o próprio comentário dentro dele avisa que tem 6 erros de validade. O `xmllint` encontrou exatamente esses 6:

| N.º | Linha | Elemento | Valor | Regra do XSD que falha | Como se corrige |
|---|---|---|---|---|---|
| 1 | 10 | `documento/@id` | `ID-99` | `TipoIdDocumento`: o padrão é `DOC-\d{4}` | Usar um id como `DOC-0099` |
| 2 | 18 | `anoPublicacao` | `2099` | `AnoPublicacao`: máximo de 2026 | Usar um ano até 2026 |
| 3 | 19 | `termo` | `A` | `TipoPalavraChave`: mínimo de 2 caracteres | Usar um termo com 2 ou mais caracteres |
| 4 | 21 | `isbn` | `123-INVALIDO` | `TipoISBN13`: o padrão é `978-\d{10}` | Usar um ISBN como `978-0141439518` |
| 5 | 26 | `relacionado/@ref` | `DOC-9999` | `refDocumentoRelacionado`: não existe nenhum documento com este id | Apontar para um id que exista no catálogo |
| 6 | 30 | `adm:estado` | `perdido` | `TipoEstado`: só aceita disponivel, emprestado, reservado ou arquivo | Usar um destes quatro valores |

A saída do `xmllint` tem 8 linhas, mas só 6 são erros distintos. Duas delas são consequência do erro 1: um aviso de que o valor do `id` não pôde ser calculado, e a queixa de que a chave `chaveDocumento` não conseguiu usar o `id` inválido. Corrigindo o `id`, as duas desaparecem.

O erro 5 é diferente dos outros. Os restantes quebram uma regra sobre o valor de um campo, e este quebra uma regra de integridade entre dois sítios do documento. O `DOC-9999` tem o formato certo, só que não existe.

Os restantes campos do ficheiro estão certos. O `dc:title` sem atributo `lingua` é aceite porque o esquema define `pt-PT` como valor por omissão, e o `versao` também é opcional.

### 2.3 `nao_bem_formado.xml`

Este ficheiro falha logo na leitura, antes de qualquer esquema. O `xmllint` para no primeiro erro grave e por isso só mostra o primeiro problema, mas olhando para o ficheiro há três:

| Linha | Problema | Correção |
|---|---|---|
| 4 | `subtema=CulturaPop` não tem aspas. Em XML os valores dos atributos levam sempre aspas | `subtema="CulturaPop"` |
| 6 | O `<dc:title>` é fechado com `</documento>`. A etiqueta de fecho tem de ter o mesmo nome da de abertura | `</dc:title>` |
| 7 | O ficheiro acaba sem fechar o `<documento>` nem o `<catalogo>` | Acrescentar `</documento>` e `</catalogo>` |

Para confirmar que o segundo problema também existia, corrigimos o primeiro numa cópia e voltámos a correr o comando. O `xmllint` passou a queixar-se da etiqueta `</documento>` na linha 6 e do fim prematuro dos dados na linha 7.

## 3. Conclusão

O `catalogo.xml` é válido e pode ser usado como fonte do catálogo. Os outros dois ficheiros falham pelos motivos que lhes cabem: o `catalogo_invalido.xml` passa a sintaxe mas quebra 6 regras do esquema, e o `nao_bem_formado.xml` nem passa a sintaxe. Mostra também que o XSD apanha três tipos de falha: o formato de um valor (id, ISBN, estado), o intervalo de um valor (ano, comprimento de um termo) e a coerência entre partes do documento (referências a documentos que não existem).

## 4. Fontes

- Ficheiros do trabalho: `catalogo.xsd`, `adm.xsd`, `dc_subset.xsd`, `catalogo.xml`, `catalogo_invalido.xml` e `nao_bem_formado.xml`.
- Slides e materiais de apoio da unidade curricular Processamento de Informação (ISPGAYA, 2026/2027).
