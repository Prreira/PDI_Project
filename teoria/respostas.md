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

A hierarquia de memória é organizada em camadas e baseia-se no compromisso custo/capacidade/velocidade, em que os meios mais rápidos tornam-se mais caros por gigabyte e oferecem menor capacidade. No topo da hierarquia encontram-se os registos de processadores e caches, depois surge a memória RAM, abaixo temos os dispositivos secundários (SSD, NVMe, HDD), e na base temos os arquivos terciários.

RAID é a combinação de discos para criar redundância e/ou melhorar o desempenho, conseguindo proteger contra a falha física de um disco, o que não substitui o backup, devido a não conseguir proteger contra o apagamento acidental ou ransomware.

Relacional: Organiza os dados em tabelas (relações), linhas (tuplos), colunas (atributos) e chaves (primárias/estrangeiras), utilizando a linguagem SQL, sendo o modelo dominante em sistemas transacionais exigentes (Bancos, ERP, Hospitalares).
Documental: Armazena a informação em documentos (JSON/BSON), sendo organizados em coleções (MongoDB, CouchDB), adequando-se à variedade de conteúdos e de APIs orientadas a documentos.
Chave-valor: Armazena a informação em pares chave-valor, dando acesso ultrarrápido (Redis, DynamoDB), sendo a escolha ideal para sistemas de caches, gestão de sessões e contadores.
Em grafo: Baseia-se em nós e arestas com propriedades (Neo4j, Amazon Neptune), destacando-se na gestão de relações complexas, onde se torna ideal para ser usada em redes sociais, deteção de fraudes e knowledge graphs.


>P10: Compare os modelos de recuperação booleano, vetorial e probabilístico. Explique o índice invertido, a recuperação semântica, o RAG e os riscos de privacidade nos registos de pesquisa e nos índices.

O modelo de recuperação booleana usa operadores lógicos (AND, OR, NOT) para fazer pesquisas específicas, porém tem algumas restrições, por não conseguir ordenar os resultados por relevância, já o modelo vetorial apresenta documentos e consultas como vetores num espaço de termos, recorrendo à similaridade do cosseno para permitir correspondência parcial e ordenação (ranking), e o modelo probabilístico calcula a probabilidade de um documento ser relevante para a consulta, utilizando bases teóricas como o BM25.

Para prevenir que se verifique todo o conjunto, full scan, usa-se o índice invertido que mapeia cada termo para a lista de documentos em que ocorre, sendo desta forma a estrutura central dos motores de pesquisa. A recuperação semântica vai além pois capta o significado e a intenção das palavras-chave. O RAG, Retrieval-Augmented Generation, usa a combinação da recuperação de informação com grandes modelos de linguagem, recuperando passagens relevantes e dando contexto ao LLM, evitando assim alucinações e ancorando as respostas fonte.

De forma a combater a falta de privacidade, os registos de pesquisa (logs), revelam intenções sensíveis dos utilizadores. As normas indicadas pelo RGPD e as regras de minimização aplicam-se da mesma forma aos índices e às cópias derivadas, dando origem a um erro grave de compliance ao apagar o documento-fonte e esquecer de remover os dados do índice.


>P11: Distinga classificação supervisionada de não supervisionada, e taxonomia, folksonomia e vocabulário controlado. Explique o papel das expressões regulares na extração e validação de informação e analise, componente a componente, três dos pattern usados no trabalho. Comente o enviesamento semântico nos sistemas de classificação.

A diferença entre a classificação supervisionada e não supervisionada é que a classificação supervisionada trabalha com um conjunto de dados já rotulados pois ela é uma Machine Learning que é um algoritmo que mapeia as características dos dados de cada um dos rótulos, o pipeline por si só abrange features, validação, previsão e treino em novos dados. 
Já a classificação não supervisionada ( clustering ) , é uma outra variável de Machine Learning que tem como função encontrar estruturas ocultas nos dados criando grupos ou clusters com os itens semelhantes.	Em um contexto digital as taxonomias são estruturas hierárquicas fixas que organizam e classificam a informação, já as folksonomias são categorias criadas por utilizadores de um sistema de forma livre. o vocabulário controlado define e restringe termos de forma a tentar evitar possíveis redundâncias e sinônimos.

----------FALTA AS EXPRESSOES REGULARES----------

No enviesamento semântico nos sistemas de classificação acontece quando não e neutra a semântica aprendida. Em alguns modelos como LLM e embeddings recolhem estereótipos ( religião, etário), ou seja para tratar de alguma situação são necessárias mitigações que inclua a inspeção de dados, constraints, dados de treino curados.


### Fontes Externas

>P3 - Gonçalo Oliveira, H., & Gomes, P. (2011). Onto.PT: Construção automática de uma ontologia lexical para o português. In A. R. Luís (Coord.), *Estudos de linguística* (Vol. 1, pp. 161–180). Imprensa da Universidade de Coimbra. https://dl.uc.pt/rest/bitstreams/11299425/retrieve

>P8 - Fiergolla, S., & Wolf, P. (2021). *Improving run length encoding by preprocessing*. arXiv. https://arxiv.org/abs/2101.05329