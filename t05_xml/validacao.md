# T5 – Validação do catálogo do BiblioPI

## 1. O que validámos e como

Há duas perguntas diferentes a fazer a um ficheiro XML. A primeira é se está bem formado, isto é, se respeita as regras de sintaxe do XML (etiquetas fechadas, atributos entre aspas, uma só raiz). A segunda é se é válido, ou seja, se cumpre as regras do esquema XSD que definimos. Um ficheiro mal formado nem chega à segunda pergunta.

**Ferramenta usada:** Visual Studio Code com a extensão XML (Red Hat), uma das ferramentas aceites no Anexo C.2 do enunciado. A extensão verifica a sintaxe e valida o ficheiro contra o XSD ao mesmo tempo, e mostra os resultados no separador *Problemas* (Ctrl+Shift+M).

Os ficheiros testados foram estes:

| Ficheiro | Para que serve |
|---|---|
| `catalogo.xml` | O catálogo verdadeiro, com 20 documentos |
| `testes/catalogo_invalido.xml` | Bem formado, mas com erros de validade |
| `testes/nao_bem_formado.xml` | Com erros de sintaxe |

O esquema principal é o `catalogo.xsd`, que importa o `dc_subset.xsd` (elementos Dublin Core) e o `adm.xsd` (metadados administrativos). Os três estão na pasta `t05_xml/`, porque o `catalogo.xsd` os procura pelo nome.

Não foi preciso associar o esquema à mão. Cada ficheiro XML indica onde está o seu esquema no atributo `xsi:schemaLocation`: o `catalogo.xml` aponta para `catalogo.xsd` e o `testes/catalogo_invalido.xml` aponta para `../catalogo.xsd`, já que está uma pasta abaixo. Basta abrir cada ficheiro no VS Code e ler o separador *Problemas*. Se não aparecer nenhuma mensagem, o ficheiro é válido.

## 2. Resultados

| Ficheiro | Bem formado | Válido |
|---|---|---|
| `catalogo.xml` | Sim | Sim |
| `testes/catalogo_invalido.xml` | Sim | Não (6 erros) |
| `testes/nao_bem_formado.xml` | Não | Não se chegou a testar |

### 2.1 `catalogo.xml`

O separador *Problemas* ficou vazio, por isso o ficheiro é válido (captura em `evidencias/t05_valido.png`). Os 20 documentos cumprem o esquema: 5 livros, 5 artigos, 5 teses e 5 recursos multimédia. Como o `catalogo.xsd` tem uma chave (`chaveDocumento`) e uma referência a ela (`refDocumentoRelacionado`), a validação também confirma que os `id` são únicos e que todos os `<relacionado ref="...">` apontam para documentos que existem.

O esquema reutiliza o tipo complexo `TipoEntidade` em quatro elementos de tipos de documento diferentes: `editora` (livros), `revista` (artigos), `instituicao` (teses) e `plataforma` (multimédia). Todos têm o atributo opcional `pais`, com um código de duas letras maiúsculas (por exemplo `PT` ou `US`). No `dc_subset.xsd`, o tipo complexo `TipoTextoComLingua` é reutilizado no `dc:title` e no `dc:description`: é texto com o atributo opcional `lingua`, que vale `pt-PT` por omissão.

O ficheiro tem comentários explicativos: um no início, a descrever o catálogo e os três namespaces, um antes de cada grupo de documentos por tipo e vários dentro do primeiro documento, a explicar cada parte da sua estrutura.

### 2.2 `testes/catalogo_invalido.xml`

O ficheiro está bem formado e foi escrito com 6 erros de validade, cada um a quebrar uma regra diferente do esquema (o `dc:description` do próprio documento avisa disso). O VS Code mostrou 11 mensagens, que correspondem exatamente a esses 6 erros (captura em `evidencias/t05_invalido.png`):

| N.º | Linha | Elemento | Valor | Regra do XSD que falha | Como se corrige |
|---|---|---|---|---|---|
| 1 | 10 | `documento/@id` | `ID-99` | `TipoIdDocumento`: o padrão é `DOC-\d{4}` | Usar um id como `DOC-0099` |
| 2 | 18 | `anoPublicacao` | `2099` | `AnoPublicacao`: máximo de 2026 | Usar um ano até 2026 |
| 3 | 19 | `termo` | `A` | `TipoPalavraChave`: mínimo de 2 caracteres | Usar um termo com 2 ou mais caracteres |
| 4 | 21 | `isbn` | `123-INVALIDO` | `TipoISBN13`: o padrão é `978-\d{10}` | Usar um ISBN como `978-0141439518` |
| 5 | 26 | `relacionado/@ref` | `DOC-9999` | `refDocumentoRelacionado`: não existe nenhum documento com este id | Apontar para um id que exista no catálogo |
| 6 | 30 | `adm:estado` | `perdido` | `TipoEstado`: só aceita disponivel, emprestado, reservado ou arquivo | Usar um destes quatro valores |

Estas são as 11 mensagens, pela ordem em que aparecem:

```text
linha 10: cvc-pattern-valid: Value 'ID-99' is not facet-valid with respect to pattern 'DOC-\d{4}' for type 'TipoIdDocumento'.
linha 10: cvc-attribute.3: The value 'ID-99' of attribute 'id' on element 'documento' is not valid with respect to its type, 'TipoIdDocumento'.
linha 18: cvc-maxInclusive-valid: Value '2099' is not facet-valid with respect to maxInclusive '2026' for type 'AnoPublicacao'.
linha 18: cvc-type.3.1.3: The value '2099' of element 'anoPublicacao' is not valid.
linha 19: cvc-minLength-valid: Value 'A' with length = '1' is not facet-valid with respect to minLength '2' for type 'TipoPalavraChave'.
linha 19: cvc-type.3.1.3: The value 'A' of element 'termo' is not valid.
linha 21: cvc-pattern-valid: Value '123-INVALIDO' is not facet-valid with respect to pattern '978-\d{10}' for type 'TipoISBN13'.
linha 21: cvc-type.3.1.3: The value '123-INVALIDO' of element 'isbn' is not valid.
linha 30: cvc-enumeration-valid: Value 'perdido' is not facet-valid with respect to enumeration '[disponivel, emprestado, reservado, arquivo]'. It must be a value from the enumeration.
linha 30: cvc-type.3.1.3: The value 'perdido' of element 'adm:estado' is not valid.
linha 36: cvc-identity-constraint.4.3: Key 'refDocumentoRelacionado' with value 'DOC-9999' not found for identity constraint of element 'catalogo'.
```

**Porque são 11 mensagens e não 6.** Cada erro de valor (1, 2, 3, 4 e 6) aparece duas vezes no VS Code. A primeira mensagem diz qual a regra do tipo simples que foi quebrada (`cvc-pattern-valid`, `cvc-maxInclusive-valid`, `cvc-minLength-valid`, `cvc-enumeration-valid`). A segunda diz que, por causa disso, o valor do elemento ou do atributo não é válido para o seu tipo (`cvc-type.3.1.3` ou `cvc-attribute.3`). Cinco erros a contar duas vezes dão 10 mensagens, e com o erro 5, que aparece uma só vez, chegamos a 11. Corrigir o valor faz desaparecer as duas mensagens ao mesmo tempo.

O erro 5 é diferente dos outros. Os restantes quebram uma regra sobre o valor de um campo, e este quebra uma regra de integridade entre dois sítios do documento. O `DOC-9999` tem o formato certo, só que não existe. Por ser uma regra do documento inteiro, o validador pode assinalá-lo no fim do `<catalogo>` (linha 36) em vez de na linha 26, onde está o valor errado.

Os restantes campos do ficheiro estão certos. O `dc:title` sem atributo `lingua` é aceite porque o esquema define `pt-PT` como valor por omissão, e o `versao` também é opcional.

### 2.3 `testes/nao_bem_formado.xml`

Este ficheiro falha logo na leitura, antes de qualquer esquema. Um erro de sintaxe impede o analisador de continuar, por isso o VS Code só assinala o primeiro problema de cada vez (captura em `evidencias/t05_nao_bem_formado_1.png`). Olhando para o ficheiro há três:

| N.º | Linha | Problema | Correção |
|---|---|---|---|
| 1 | 4 | `subtema=CulturaPop` não tem aspas. Em XML os valores dos atributos levam sempre aspas | `subtema="CulturaPop"` |
| 2 | 6 | O `<dc:title>` é fechado com `</documento>`. A etiqueta de fecho tem de ter o mesmo nome da de abertura | `</dc:title>` |
| 3 | 7 | O ficheiro acaba sem fechar o `<documento>` nem o `<catalogo>` | Acrescentar `</documento>` e `</catalogo>` |

Para mostrar que os três problemas existem, e não só o primeiro, fez-se a correção por etapas numa cópia do ficheiro (o original em `testes/` ficou como estava). Só a primeira etapa tem captura, porque é a que corresponde ao ficheiro entregue:

1. **Cópia original.** O VS Code assinala o erro 1, os atributos sem aspas na linha 4 (`evidencias/t05_nao_bem_formado_1.png`).
2. **Depois de corrigir o erro 1.** O analisador avança e passa a queixar-se da etiqueta de fecho errada na linha 6, o erro 2.
3. **Depois de corrigir também o erro 2.** O analisador chega ao fim do ficheiro e queixa-se de que os dados terminam sem fechar os elementos, o erro 3.

As mensagens do VS Code em cada etapa são estas:

```text
linha 4: Open quote is expected for attribute "subtema" associated with an element type "catalogo".
linha 6: The element type "dc:title" must be terminated by the matching end-tag "</dc:title>".
linha 7: XML document structures must start and end within the same entity.
```

## 3. Conclusão

O `catalogo.xml` é válido e pode ser usado como fonte do catálogo. Os outros dois ficheiros falham pelos motivos que lhes cabem: o `catalogo_invalido.xml` passa a sintaxe mas quebra 6 regras do esquema, e o `nao_bem_formado.xml` nem passa a sintaxe. Mostra também que o XSD apanha três tipos de falha: o formato de um valor (id, ISBN, estado), o intervalo de um valor (ano, comprimento de um termo) e a coerência entre partes do documento (referências a documentos que não existem).

## 4. Fontes

- Ficheiros do trabalho: `catalogo.xsd`, `adm.xsd`, `dc_subset.xsd`, `catalogo.xml`, `testes/catalogo_invalido.xml` e `testes/nao_bem_formado.xml`.
- Slides e materiais de apoio da unidade curricular Processamento de Informação (ISPGAYA, 2026/2027).
- Documentação da extensão XML (Red Hat) para o Visual Studio Code.
