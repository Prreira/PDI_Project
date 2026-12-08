>P1: Distinga dados, informação e conhecimento. Descreva o percurso de um documento no BiblioPI ao longo dos processos de registo, codificação, armazenamento e recuperação, indicando um risco por processo.

Dados são elementos brutos e isolados, sem qualquer tipo de contexto, que sozinhos não nos dizem nada. Informação é o resultado do processamento e interpretação desses dados, dando-lhes significado e utilidade. Conhecimento é a capacidade de relacionar a informação com regras e modelos para tomar uma decisão.

Consideremos a tese DOC-0011, *A Tradução de Banda Desenhada em Portugal*, entregue ao BiblioPI:

1. Registo – o bibliotecário recolhe título, autora, data, instituição, grau e orientadora, procurando a máxima fidelidade. Risco: erros de digitação ou omissões, que comprometem todo o ciclo seguinte.
2. Codificação – os dados passam a formatos normalizados: UTF-8, identificador DOC-0011, língua pt-PT, tipo tese. Risco: usar ou interpretar a codificação errada, gerando mojibake no título ("Tradução" → "TraduÃ§Ã£o").
3. Armazenamento – o PDF e os metadados são guardados para uso futuro, com o hash SHA-256 do ficheiro. Risco: perda ou corrupção por falha de hardware ou ransomware. O hash deteta a corrupção, mas não a evita.
4. Recuperação – um utilizador pesquisa no portal e obtém a tese quando precisa. Risco: resultados irrelevantes ou em falta (quem pesquisa "BD" ou "quadradinhos" não encontra a tese catalogada como "banda desenhada").

>P2: Compare linguagem natural e linguagens estruturadas em cinco dimensões (regras, ambiguidade, expressividade, interpretabilidade por máquina, validação). Em que situações do BiblioPI deve ser preferida cada uma?

A linguagem natural é a língua que usamos no dia a dia para comunicar. As linguagens estruturadas (XML, XSD, JSON, HTML) funcionam como um formulário, cada informação tem o seu lugar e regras exatas de escrita, para que um computador a consiga ler.

A tabela compara-as nas cinco dimensões:

| Dimensão | Linguagem natural | Linguagens estruturadas |
|---|---|---|
| Regras | Implícitas, variáveis e em constante evolução | Explícitas, formais e estáveis |
| Ambiguidade | Lexical, sintática, semântica e pragmática, agravada por variações dialetais e culturais | Minimizada ou eliminada por construção |
| Expressividade | Muito expressiva, transmite emoção e ironia | Expressiva apenas dentro do seu domínio formal |
| Interpretabilidade por máquina | Exige Processamento de Linguagem Natural (PLN) e mantém erros residuais | Parsing determinístico |
| Validação | Difícil e subjetiva | Esquemas, tipos de dados, validadores e compiladores |

No BiblioPI, é preferível utilizar a linguagem natural quando o texto se destina a pessoas, conversas entre bibliotecários, resumos dos documentos e textos do catálogo online. Por outro lado, quando é preciso guardar dados, trocar informação entre sistemas ou validá-la automaticamente, temos de utilizar a linguagem estruturada, como no `catalogo.xml` e no `catalogo.json`.

>P3: Defina os quatro tipos de ambiguidade com um exemplo original de cada. Explique a desambiguação do sentido das palavras (WSD) por contexto local e por recursos como o WordNet.

Há ambiguidade quando uma expressão admite mais do que uma interpretação legítima, e existem quatro tipos:

- Lexical: uma palavra tem vários significados, por polissemia (sentidos relacionados) ou homonímia (sem relação). "Deixei a capa na biblioteca." – capa de um livro ou capa do traje académico.
- Sintática: a frase admite mais do que uma estrutura gramatical. "O resumo do artigo que foi corrigido já está no repositório." – foi corrigido o resumo ou o artigo?
- Semântica: a estrutura é clara, mas a referência ou o significado global mudam, devido a quantificadores ou pronomes. "O orientador entregou ao aluno a tese dele." – a tese é do aluno ou do orientador?
- Pragmática: a intenção do falante difere da leitura literal. "Ainda tem o livro do mês passado?", dito pela bibliotecária, pode ser uma pergunta, um lembrete de atraso ou um pedido de devolução.

A Desambiguação do Sentido das Palavras (WSD) é o processo de identificar, entre os vários significados possíveis de uma palavra, aquele ao qual ela corresponde, tendo em conta o contexto em que a palavra aparece. Pelo contexto local, analisam-se as palavras próximas da palavra ambígua e escolhe-se o sentido que costuma aparecer com elas. O WordNet é uma base lexical que agrupa as palavras em synsets (conjuntos de sinónimos), um por sentido, cada um com definição e relações a outros sentidos, como hiperónimos. Para desambiguar, compara-se cada sentido com as palavras do contexto e escolhe-se o que tem mais em comum.

>P4: Compare mapa mental, mapa concetual e ontologia (finalidade, estrutura, rigor, público). Explique o papel do RDF, da OWL, do Dublin Core e do Schema.org.

O mapa mental, o mapa concetual e a ontologia organizam conceitos com objetivos e graus de formalidade diferentes:

- Mapa mental: serve para gerar e memorizar ideias, por isso parte de um tema central e abre-se em ramos com palavras-chave, sem regras fixas. Essa liberdade dá-lhe pouco rigor, mas torna-o prático para estudantes e equipas, como no nosso mapa do BiblioPI.
- Mapa concetual: serve para perceber como os conceitos se relacionam, por isso cada ligação leva um verbo que forma uma frase verificável, como "Utilizador requisita Documento". Estas frases dão-lhe rigor médio, adequado ao ensino e à análise.
- Ontologia: descreve um domínio para que um programa o interprete e tire conclusões, com classes (Livro, Tese), indivíduos (DOC-0001), propriedades e regras lógicas, como "um documento não pode ser livro e tese ao mesmo tempo". Por assentar em lógica, tem rigor alto, o que a torna útil para a IA e a troca de dados entre sistemas.

Quanto às tecnologias:

- RDF: é a base da Web Semântica e descreve a informação em triplos sujeito–predicado–objeto, como DOC-0001 dc:creator "António Dias de Deus".
- OWL: acrescenta ao RDF as regras de uma ontologia, como quantos valores uma propriedade pode ter ou que classes não se sobrepõem.
- Dublin Core: é um conjunto de campos simples para descrever documentos (title, creator, date, subject), que usámos no catalogo.xml.
- Schema.org: é um vocabulário que marca páginas web para os motores de pesquisa perceberem o conteúdo, como nas páginas dos livros do portal, marcadas como Book.

>P5: Explique os três tipos de metadados e as três funções das marcas (estrutura, forma, semântica). Distinga marcação estruturada de marcação não estruturada.

Metadados são dados que descrevem um documentos, que permitem descrever, identificar, gerir e recuperar documentos:

- Descritivos: permitem identificar o documento pelo título, autor, resumo, palavras-chave, datas, permitindo assim encontrar o documento sem abrir o texto integral em catálogos bibliograficos.
- Estruturais: explicam a organização interna e a relação entre componentes, como os capítulos de uma tese ligados à obra ou as faixas de um recurso áudio.
- Administrativos: é a gestão do ficheiro, onde encontramos os direitos de autor, licença, formato, tamanho, software de criação e política de retenção (no BiblioPI, os elementos do namespace `adm`).

As marcas inseridas no texto têm três funções:

- Estrutura: organizar o texto em diferentes partes lógicas, como títulos e capítulos (`h1`, `h2`);
- Forma: controlar o aspeto visual da exibição do texto, com formatações como negrito ou itálico;
- Semântica: dar significado ao conteúdo, para o programa reconhcer os elementos como autor, data ou local (`<dc:creator>`, `<time>`).

A marcação não estruturada, como o Markdown ou o RTF, tem poucas regras e serve para facilitar a escrita, por isso uma máquina nem sempre a interpreta da mesma forma. A estruturada, como o XML ou o HTML, segue regras formais que permitem validar o documento e processá-lo automaticamente. No BiblioPI, o README.md usa marcação não estruturada, pensada para leitura humana, enquanto o catalogo.xml usa marcação estruturada, validada pelo catalogo.xsd.

>P6: Explique ASCII, ISO-8859-1, Unicode e UTF-8. Porque ocorre o mojibake e como se previne em HTML, XML e JSON?

O ASCII, o ISO-8859-1, o Unicode e o UTF-8 definem como os caracteres se tornam números que o computador guarda:

- ASCII: 7 bits para 128 caracteres, tendo apenas letras inglesas, dígitos e pontuação, não suportando acentos nem outros alfabetos.
- ISO-8859-1: estende o ASCII a 8 bits, conseguindo assim garantir cobertura para línguas da Europa Ocidental, com "é", "ç" e "ã", mas sem grego, cirílico ou árabe.
- Unicode: junta quase todas as línguas e símbolos numa só tabela, com mais de 140 000 caracteres, dando um code point a cada um.
- UTF-8: forma de armazenamento do Unicode com 1 a 4 bytes por carácter, sendo que os primeiros 128 coincidem com o ASCII e é o padrão da Web.

Mojibake acontece quando um texto é guardado numa codificação e lido noutra. Os bytes estão certos, mas são lidos com a tabela errada e aparecem caracteres trocados, tornando o ficheiro ilegivel. 

Para o evitar, os ficheiros são gravados em UTF-8 e a codificação é declarada em todo o percurso:

- HTML: com `<meta charset="UTF-8">` no início do `<head>`.
- XML: com `encoding="UTF-8"` na declaração da primeira linha.
- JSON: como não tem declaração interna, grava-se em UTF-8 e indica-se `charset=utf-8` no cabeçalho HTTP `Content-Type`.

>P7: Distinga XML bem formado de XML válido. Porque supera o XSD a DTD? Para que servem os namespaces? Indique três critérios para escolher entre XML e JSON.

Um XML bem formado cumpre as regras sintáticas da linguagem: um único elemento raiz, tags bem aninhadas e fechadas, atributos entre aspas e caracteres especiais escritos como entidades. Já um XML válido tem de ser bem formado e respeitar um esquema (DTD ou XSD), que define que elementos existem, de que tipo e quantas vezes. No BiblioPI, o `nao_bem_formado.xml` nem chega a ser lido, porque tem um atributo sem aspas, enquanto o `catalogo_invalido.xml` é lido mas falha a validação, porque o `id="ID-99"` não segue o padrão `DOC-\d{4}`.

O XSD supera a DTD porque define tipos de dados e restrições, integra namespaces e é escrito em XML.

Os namespaces evitam colisões de nomes quando se combinam vocabulários num documento. O `catalogo.xml` junta três, o do BiblioPI, o Dublin Core (`dc:title`) e o administrativo (`adm:estado`), e o prefixo indica a que vocabulário pertence cada elemento.

Três critérios para escolher entre XML e JSON:

- Verbosidade: o JSON é mais compacto, por não ter tags de fecho.
- Uso dominante: o JSON domina nas APIs REST e nas aplicações móveis, enquanto o XML se usa em documentos com conteúdo misto e no intercâmbio B2B.
- Tipos de dados: o JSON distingue texto, números, booleanos, listas e objetos, enquanto o XML trata tudo como texto e precisa do XSD para definir tipos.

>P8: Distinga compressão com e sem perdas. Relacione entropia e comprimento médio do código de Huffman. Em que condições a RLE aumenta o tamanho dos dados?

A compressão com perdas descarta detalhes que quase não se notam e não pode ser desfeita, mas reduz muito o tamanho, usa-se em imagem, som e vídeo, como as capas em JPEG ou os podcasts em MP3 do BiblioPI. A compressão sem perdas reduz o tamanho sem tirar informação, e o descompressor recupera o original bit a bit, servindo apenas para texto, programas e dados como o `catalogo.xml`, onde um dígito trocado num ISBN estraga o registo.

A entropia mede a informação de cada símbolo, quanto mais raro, mais bits vale, e calcula-se com $Sx = −log2(Px)$. O Huffman usa as mesmas probabilidades para dar códigos curtos aos símbolos frequentes e longos aos raros, por isso o comprimento médio do código fica muito perto da entropia média da cadeia.

A RLE (run-length encoding) substitui cada sequência de símbolos iguais por um par contagem + símbolo: "AAAAAA" passa a "6A". Só poupa espaço quando há sequências longas, como numa imagem com grandes áreas da mesma cor. Quando há poucas repetições seguidas, aumenta o tamanho, porque cada símbolo isolado passa a ocupar dois: "ABCD" passa a "1A1B1C1D", o dobro.

>P9: Descreva a hierarquia de memória e explique porque o RAID não substitui o backup. Compare os modelos de base de dados relacional, documental, chave-valor e em grafo.

A hierarquia de memória organiza o armazenamento em camadas, por causa do compromisso entre custo, capacidade e velocidade: quanto mais rápido, mais caro por gigabyte e menor a capacidade. No topo estão os registos do processador e as caches, depois a RAM, a seguir o armazenamento secundário (SSD, NVMe e HDD) e na base o terciário, como a fita.

O RAID junta vários discos para que a falha de um não pare o sistema. O RAID aplica cada alteração a todos os discos no mesmo instante, dando redundância, mas também quer dizer que, se alguém apagar o `catalogo.xml` por engano ou um ransomware, o erro fica em todos os discos. O backup é uma cópia separada e com datas, que permite voltar a uma versão anterior.

- Relacional: organiza-se em tabelas ligadas por chaves primárias e estrangeiras e consultadas com SQL, sendo dominante em sistemas transacionais.
- Documental: armazena a informação em documentos JSON/BSON em coleções, com esquema flexível, servindo o catálogo, cujos metadados variam por tipo de documento.
- Chave-valor: armazena a informação em pares chave-valor de acesso ultrarrápido, servindo sessões e cache de pesquisas.
- Em grafo: baseia-se em nós e arestas com propriedades, servindo as relações entre documentos, autores e assuntos.

>P10: Compare os modelos de recuperação booleano, vetorial e probabilístico. Explique o índice invertido, a recuperação semântica, o RAG e os riscos de privacidade nos registos de pesquisa e nos índices.

Os três modelos de recuperação diferem na forma como escolhem e ordenam os resultados:

- Booleano: cada documento é um conjunto de termos e a consulta combina-os com AND, OR e NOT. Um documento ou cumpre a condição ou não, por isso a resposta é exata, mas todos os resultados valem o mesmo e não tem ordem de relevância.
- Vetorial: representa documentos e consultas como vetores e mede a semelhança pelo cosseno, aceitando correspondências parciais e ordena os resultados.
- Probabilístico: estima a probabilidade de cada documento ser relevante para a consulta, como no BM25, e ordena por essa probabilidade.

O índice invertido evita percorrer todos os documentos em cada pesquisa, guardando para cada termo, a lista dos documentos onde aparece. A recuperação semântica procura o significado da consulta e não só as palavras. O RAG (Retrieval-Augmented Generation) junta a recuperação a um modelo de linguagem, recuperando passagens relevantes e dá-as como contexto ao LLM, o que reduz as alucinações e permite indicar as fontes.

Os registos de pesquisa mostram o que cada utilizador procura e podem revelar interesses sensíveis. O RGPD também se aplica aos índices, quando um documento ou um utilizador é apagado, os seus dados têm de sair também do índice.

>P11: Distinga classificação supervisionada de não supervisionada, e taxonomia, folksonomia e vocabulário controlado. Explique o papel das expressões regulares na extração e validação de informação e analise, componente a componente, três dos pattern usados no trabalho. Comente o enviesamento semântico nos sistemas de classificação.

A classificação supervisionada, o algoritmo aprende com exemplos ja rotulados e depois classifica os dados novos, ja na classificação não supervisionada, não ha rótulos, o algoritmo juntas em grupos de itens semelhantes. Taxonomia é uma hierarquia de categorias fixas, o folksonomia são etiquetas livres que os utilizadores criaram, e o vocabulário controlado fixa termos permitidos para evitar sinónimos.

Expressões regulares descrevem o formato de um texto e servem para extrair informação, para ser valido, o valor tem de seguir o padrão, como nos `xs:pattern` do XSD e nos `pattern` do JSON Schema, onde usámos os mesmos padrões. Na extração, encontram num texto todas as partes que seguem o padrão.

- `DOC-\d{4}`: o texto fixo «DOC-» e `\d{4}`, exatamente quatro dígitos (DOC-0011).
- `\d{3}(\.\d{1,3})?`: três dígitos e um grupo opcional (`?`) com um ponto (`\.`, escapado porque «.» sozinho aceita qualquer carácter) e um a três dígitos (741.5).
- `10\.\d{4,9}/[A-Za-z0-9._-]+`: «10.», quatro a nove dígitos, uma barra e um ou mais (`+`) caracteres da lista entre parênteses retos, ou seja, letras, dígitos, ponto, sublinhado ou hífen (10.1111/jcc4.12013).

O enviesamento semântico acontece quando a semântica aprendida não é neutra. Modelos de LLM e embeddings recolhem estereótipos dos dados de treino, podendo os discriminar ou classificar. Mitiga-se com auditoria dos modelos, dados tratados e supervisão humana.

### Fontes Externas

>P3 - Gonçalo Oliveira, H., & Gomes, P. (2011). Onto.PT: Construção automática de uma ontologia lexical para o português. In A. R. Luís (Coord.), *Estudos de linguística* (Vol. 1, pp. 161–180). Imprensa da Universidade de Coimbra. https://dl.uc.pt/rest/bitstreams/11299425/retrieve

>P8 - Fiergolla, S., & Wolf, P. (2021). *Improving run length encoding by preprocessing*. arXiv. https://arxiv.org/abs/2101.05329

>P11 - Calibre. (s.d.). *Referência rápida para a sintaxe de expressões regulares*. Em *Manual do utilizador do calibre*. https://manual.calibre-ebook.com/pt/regexp_quick_reference.html