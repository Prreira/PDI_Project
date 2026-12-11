# T8 – Armazenamento e backup do BiblioPI

## 1. Ponto de partida

O acervo do BiblioPI (subtema Cultura Pop) tem 20 documentos: livros, artigos, teses e alguns recursos multimédia. Os metadados quase não pesam, porque o `catalogo.xml` tem 28 608 bytes e o `catalogo.json` 29 539. O que ocupa espaço a sério são os documentos, sobretudo os multimédia.

Para dimensionar tudo, partimos destes números:

- Crescimento de 60 GB por ano, ou seja, cerca de 300 GB de documentos novos ao fim de 5 anos.
- 1 TB de capacidade útil para os ficheiros ativos. Com 300 GB previstos, ficam mais de 60 % livres, o que dá para o acervo inicial, as versões antigas, os derivados (miniaturas e versões dos vídeos em menor qualidade) e algum crescimento acima do esperado.
- Cerca de 2 000 utilizadores.
- RPO de 24 horas.
- RTO de 4 horas.

Os dois últimos são siglas que aparecem muito em backups, por isso ficam já explicados. O **RPO** (*Recovery Point Objective*) é a quantidade de dados que aceitamos perder no pior caso, medida em tempo. Com 24 horas, se tudo correr mal, perde-se no máximo um dia de trabalho. O **RTO** (*Recovery Time Objective*) é o tempo que aceitamos ter o portal em baixo: depois de uma falha, ele tem de voltar a funcionar em, no máximo, 4 horas. Em resumo, o RPO diz o que podemos perder e o RTO diz quanto tempo podemos esperar.

## 2. Hierarquia de memória

A regra geral é simples: quanto mais perto do processador, mais rápida é a memória, mais cara por GB e mais pequena. Os níveis mais próximos também perdem tudo quando falta a energia.

| Nível | Velocidade | Custo por GB | Dados persistentes? | Uso no BiblioPI |
|---|---|---|---|---|
| Registos e cache L1–L3 | Muito alta | Muito alto | Não | Gerida pelo processador, não decidimos nada |
| RAM | Alta | Alto | Não | Cache do índice de pesquisa e das sessões do portal |
| NVMe | Alta | Médio–alto | Sim | Base de dados e índice de pesquisa |
| SSD SATA | Média–alta | Médio | Sim | Ficheiros ativos (PDF e multimédia consultáveis) |
| HDD | Média–baixa | Baixo | Sim | Destino do backup local |
| Fita LTO | Baixa (acesso sequencial) | Muito baixo | Sim | Arquivo offline de longo prazo |
| Cloud (objeto) | Depende da rede | Baixo, mais custo de acesso | Sim | Cópia externa imutável |

## 3. Proposta de armazenamento

Dividimos os dados em três grupos, conforme a frequência com que são usados e a rapidez de acesso que precisam.

**Metadados (base de dados e índice de pesquisa).** Dois discos NVMe de 256 GB em RAID 1, o que dá 256 GB úteis, mais do que suficiente. Os metadados são lidos em todas as pesquisas, por isso precisam de latência baixa. Há ainda um segundo nó com replicação síncrona, que explicamos na secção 7.

**Ficheiros ativos.** Quatro SSD SATA de 500 GB em RAID 10 (2 TB brutos, 1 TB úteis). Os HDD saíam mais baratos por GB, mas para cerca de 1 TB a diferença de preço é pequena, e os SSD aguentam melhor muitos acessos ao mesmo tempo, que é o que se espera com 2 000 utilizadores.

**Arquivo de longo prazo.** Fitas LTO e armazenamento de objetos na cloud. A fita é barata por GB e pode ficar desligada dos sistemas, o que ajuda contra ransomware. O armazenamento de objetos cresce sem esforço e permite bloquear a eliminação durante um prazo definido (Object Lock, modo WORM).

Na cloud ficámos pelo armazenamento de objetos e pusemos de lado o de bloco e o de ficheiros. O de bloco serve para volumes de disco, como uma base de dados alojada na cloud, e não é o nosso caso. O de ficheiros serve para partilhar pastas entre vários servidores, e aqui só um sistema escreve no arquivo. O de objetos guarda muitos ficheiros com os respetivos metadados, cresce com facilidade e suporta imutabilidade.

### Critérios de decisão

Comparámos as três opções nos seis critérios do enunciado:

| Critério | Ficheiros ativos (SSD, RAID 10) | Metadados (NVMe, RAID 1) | Arquivo (LTO + cloud de objetos) |
|---|---|---|---|
| Segurança | Controlo de acessos e cópias independentes | Controlo de acessos e réplica síncrona | Fita offline e cloud encriptada com Object Lock |
| Custo | Médio | Médio–alto por GB, mas são poucos GB | Baixo por GB na fita; na cloud o custo varia com o acesso |
| Acessibilidade | Imediata | Imediata | Fita: horas (alguém tem de a ir buscar); cloud: de minutos a horas, conforme a rede |
| Durabilidade | Os SSD desgastam-se e devem ser trocados por volta dos 5 anos | O mesmo, com mais escritas | Fita com vida útil de décadas; o objeto tem uma durabilidade anunciada muito alta |
| Conformidade (RGPD) | Dados com pouca informação pessoal | Dados pessoais (empréstimos, pesquisas), com acesso restrito | Encriptação em trânsito e em repouso; retenção definida |
| Soberania | Instalações da instituição | Instalações da instituição | Região da União Europeia, com chaves de encriptação geridas pela instituição |

A cloud fica numa região da União Europeia, com encriptação em trânsito e em repouso. Fazemos questão disto porque os registos de empréstimos e de pesquisas podem ter dados pessoais, e aí aplica-se o RGPD.

## 4. RAID e sistema de ficheiros

No RAID 10 dos ficheiros ativos, o espelhamento do RAID 1 junta-se à distribuição do RAID 0. Pede pelo menos quatro discos, lê e escreve depressa e aguenta a falha de um disco em cada par espelhado. O senão é que só metade da capacidade bruta fica utilizável, e que perder os dois discos do mesmo par significa perder os dados.

Nos metadados usamos RAID 1: ocupam pouco e o espelhamento simples chega.

Convém deixar uma coisa bem clara: o RAID não é um backup. Protege contra a avaria de um disco, mas não contra um apagamento por engano, ransomware, um erro de software ou um incêndio. Os discos fazem parte do mesmo conjunto, por isso estes problemas apanham-nos todos ao mesmo tempo, e o RAID ainda por cima replica os erros. É por isso que precisamos de cópias independentes, noutros suportes e noutro local (secção 7).

Para o sistema de ficheiros escolhemos o ext4. Tem journaling, que ajuda a recuperar depois de uma falha de energia, é estável e não paga licenças. Cada ficheiro tem um *inode* com as permissões, o proprietário e o grupo, o tamanho, as datas (acesso, modificação, alteração do inode e criação), o número de ligações e os atributos estendidos. O NTFS só faria sentido num servidor Windows, e não vamos usar nenhum.

O ext4 protege a estrutura (o journal), mas não confere o conteúdo dos ficheiros. Para detetar corrupção ou alterações usamos o SHA-256, guardado no campo `hash_ficheiro` do catálogo.

## 5. Modelos de base de dados

Cada modelo serve melhor uma parte do BiblioPI:

| Modelo | Pontos fortes | Pontos fracos | Parte do BiblioPI que serve melhor |
|---|---|---|---|
| Relacional | Integridade, relações entre tabelas, consultas complexas | Esquema rígido, definido logo no início | Utilizadores, perfis, empréstimos e relação documento–criador |
| Documental | Flexível, guarda o JSON tal como está | Relações e integridade mais difíceis | Catálogo descritivo servido pela API |
| Chave-valor | Acesso muito rápido por chave | Não suporta consultas complexas | Cache de pesquisas e sessões do portal |
| Grafo | Representa e percorre relações | Pior para cálculos e relatórios | Documentos relacionados e recomendações |

Na prática, a base operacional é relacional (utilizadores e empréstimos). O catálogo descritivo continua em XML como fonte principal e é exportado para JSON para a API, tal como ficou definido na T6.

## 6. Esquema relacional

| Tabela | Colunas principais | PK | FK |
|---|---|---|---|
| `tipo_documento` | `cod_tipo`, `designacao` | `cod_tipo` | – |
| `documento` | `id_doc`, `cod_tipo`, `titulo`, `ano_publicacao`, `categoria`, `estado`, `hash_ficheiro` | `id_doc` | `cod_tipo` → `tipo_documento` |
| `criador` | `id_criador`, `nome` | `id_criador` | – |
| `documento_criador` | `id_doc`, `id_criador`, `ordem` | (`id_doc`, `id_criador`) | `id_doc` → `documento`; `id_criador` → `criador` |
| `documento_relacionado` | `id_doc`, `id_doc_relacionado` | (`id_doc`, `id_doc_relacionado`) | Ambas → `documento` |
| `perfil` | `cod_perfil`, `designacao`, `prazo_dias`, `max_livros`, `isento_multa` | `cod_perfil` | – |
| `utilizador` | `num_utilizador`, `cod_perfil`, `autorizado_obras_raras` | `num_utilizador` | `cod_perfil` → `perfil` |
| `emprestimo` | `id_emprestimo`, `num_utilizador`, `id_doc`, `modalidade`, `data_inicio`, `data_limite`, `data_devolucao` | `id_emprestimo` | `num_utilizador` → `utilizador`; `id_doc` → `documento` |

Quanto aos domínios, `categoria` aceita «geral», «reserva» e «rara»; `modalidade` aceita «domicílio» ou «sala de leitura»; `isento_multa` é sim/não (os docentes têm sim). Não criámos tabela para as multas, porque se calculam a partir das datas do empréstimo e assim não guardamos nada repetido.

### Consultas (linguagem natural estruturada)

**C1. Artigos publicados desde 2015**
- Tabelas: `documento` e `tipo_documento`, ligadas por `cod_tipo`.
- Condições: designação do tipo = «artigo» E `ano_publicacao` ≥ 2015.
- Resultado: `id_doc`, `titulo`, `ano_publicacao`.
- Ordenação: por `ano_publicacao`, do mais recente para o mais antigo.

**C2. Obras de um criador**
- Tabelas: `criador`, `documento_criador` e `documento`.
- Condição: `nome` do criador = o nome indicado.
- Passos: encontrar o `id_criador`; obter em `documento_criador` os `id_doc` associados; ler os títulos em `documento`.
- Resultado: `id_doc` e `titulo`, ordenados por `ordem`.

**C3. Cálculo da multa (regra R3)**
- Tabelas: `emprestimo`, `utilizador`, `perfil` e `documento`.
- Passo 1: `dias_atraso` = `data_devolucao` − `data_limite`.
- Passo 2: SE `dias_atraso` ≤ 2, ENTÃO multa = 0 €.
- Passo 3: SENÃO multa = (`dias_atraso` − 2) × 0,50 €. A multa conta a partir do 3.º dia, por isso com 3 dias de atraso são 0,50 €.
- Exceção: SE o perfil tem `isento_multa` = sim E a `categoria` do documento ≠ «reserva», ENTÃO multa = 0 €.

**C4. Consulta de obra rara (regra R4)**
- Tabelas: `documento`, `utilizador` e `emprestimo`.
- Condições, todas obrigatórias: `categoria` = «rara»; `autorizado_obras_raras` = sim; `modalidade` = «sala de leitura».
- Resultado: SE as três condições se verificam, a consulta é permitida; SENÃO é recusada. Uma obra rara nunca é requisitada com `modalidade` = «domicílio».

## 7. Plano de backup

O plano completo está em `plano_backup.json` e segue a regra 3-2-1-1-0. Em resumo, é assim que cumprimos cada parte:

| Elemento da regra | Como é cumprido |
|---|---|
| 3 cópias | Produção (SSD e NVMe), backup local (HDD) e backup externo (cloud de objetos), além das fitas LTO |
| 2 tipos de suporte | Quatro, acima do mínimo: SSD/NVMe, HDD, fita LTO e cloud (armazenamento de objetos) |
| 1 cópia fora do local | Cloud na UE e fitas guardadas noutro edifício |
| 1 cópia offline ou imutável | Fitas LTO desligadas e cloud com Object Lock (WORM) |
| 0 erros | Verificação SHA-256 e testes de restauro regulares |

O backup local fica num servidor com 4 HDD de 4 TB em RAID 6, que dão cerca de 8 TB úteis. Isso chega para 12 backups completos semanais de cerca de 300 GB (cerca de 3,6 TB) e ainda para os diferenciais e os incrementais.

### Calendário e retenção

Todos os backups correm às 02:00, que é quando o portal tem menos movimento.

| Dia | Tipo |
|---|---|
| Domingo | Completo |
| Quarta-feira | Diferencial |
| Segunda, terça, quinta, sexta e sábado | Incremental |

| Cópia | Retenção | Onde |
|---|---|---|
| Incrementais e diferenciais | 30 dias | HDD local e cloud |
| Completo semanal | 12 semanas | HDD local e cloud |
| Completo mensal | 12 meses | Cloud e LTO |
| Completo anual | 10 anos | LTO e cloud |

Para repor o estado de um sábado, juntam-se o completo de domingo, o diferencial de quarta e os incrementais de quinta, sexta e sábado.

### Replicação

Os metadados são replicados de forma síncrona para um segundo nó. Ocupam pouco e não podemos perder um empréstimo que já foi confirmado.

Os ficheiros são replicados de forma assíncrona, para o backup local e para a cloud. A cópia corre de noite, e o RPO de 24 horas dá margem para isso.

### Conseguimos cumprir o RTO de 4 horas?

Se o portal falhar mas o local estiver intacto, o segundo nó assume os metadados em poucos minutos e os ficheiros voltam a partir do backup local. Numa rede de 1 Gbit/s (cerca de 110 MB/s), 300 GB demoram cerca de 45 minutos e 1 TB cerca de 2,5 horas, por isso ficamos dentro das 4 horas.

Se o local inteiro for destruído, restaurar a partir da cloud ou das fitas pode passar das 4 horas. O grupo aceita este cenário, que é raro, e nesse caso repõe primeiro os metadados e só depois os ficheiros.

### Testes de restauro

- Todos os meses, uma amostra de documentos, comparando os valores SHA-256.
- Todos os trimestres, um restauro completo num servidor de teste.
- Todos os anos, a leitura de uma fita LTO.

## 8. Fontes

- Slides e materiais de apoio da unidade curricular Processamento de Informação (ISPGAYA, 2026/2027).
- Regulamento (UE) 2016/679 (RGPD).
- Veeam. «O que é a regra de backup 3-2-1?» https://www.veeam.com/blog/pt/321-backup-rule.html