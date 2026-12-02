# Lote 2: carisma em campo (eleições, TED, Twitter) e meta-análise

Avaliação feita em 02/12/2026 seguindo `_criterios.md`.

## O que foi lido

| Artigo | Leitura | O que não pôde ser conferido |
|---|---|---|
| Jacquart & Antonakis (2015) | PDF do Drive lido por inteiro (24 páginas, pp. 1051 a 1074, com notas, referências e biografias). | A leitura pelo Drive não trouxe o corpo da Tabela 1 (dados eleição por eleição). Recuperei a tabela extraindo o texto do mesmo PDF baixado do Drive, então ela foi conferida. As Figuras 1 e 2 (gráficos das interações) só aparecem pelas legendas e notas. Os sinais de menos vêm corrompidos na extração (aparecem como "2", ex.: "DUR 23.41" = -3,41) e foram lidos pelo contexto. |
| Tur, Harstad & Antonakis (2022) | PDF do Drive lido por inteiro (18 páginas, versão "in press" com DOI 10.1016/j.leaqua.2020.101476, incluindo o Apêndice A, nota de financiamento e referências). | As matrizes de correlação (Tabelas 2 e 5) vieram embaralhadas na extração; só médias e desvios principais puderam ser reconstruídos. As Figuras 1 a 3 só aparecem pelas legendas. A Tabela 1 (conceitual) veio fora de ordem, mas legível. Os dados no Mendeley não foram abertos. |
| Banks et al. (2017) | PDF do Drive lido por inteiro (22 páginas, versão "in press" de 2016, DOI 10.1016/j.leaqua.2016.12.003). Tabelas 1 a 6 conferidas em modo de layout; as 262 linhas do Apêndice (dados de entrada de cada amostra) foram conferidas por script. | A Figura 1 (diagrama do modelo) só pela legenda. As referências foram percorridas, não conferidas uma a uma. |

Observação sobre as versões: os PDFs de Tur et al. e de Banks et al. são versões "in press", sem volume e paginação final. **[memória, não conferido no PDF]** Publicação final: Tur et al., The Leadership Quarterly, 33(1), 2022, artigo 101476; Banks et al., The Leadership Quarterly, 28(4), 2017, pp. 508 a 529. Nas citações abaixo, as páginas de Tur e de Banks são as do PDF (1 a 18 e 1 a 22).

## Resumo do lote

| Artigo | Tipo | N real | Confiabilidade |
|---|---|---|---|
| Jacquart & Antonakis (2015) | Estudo 1: arquivo histórico, correlacional. Estudo 2: experimento online. | Estudo 1: 24 eleições (48 discursos). Estudo 2: 717 pessoas do MTurk. | Baixa (Estudo 1); Moderada (Estudo 2) |
| Tur, Harstad & Antonakis (2022) | Dois estudos observacionais de campo, sem experimento. | TED: 240 palestras. Twitter: 2.964 tweets, mas só 60 pessoas. | Moderada (TED); Baixa (Twitter) |
| Banks et al. (2017) | Meta-análise psicométrica de estudos correlacionais com questionários. | 76 amostras, 36.031 pessoas no total; para desempenho, 28 amostras e cerca de 5.900 pessoas. | Moderada como mapa do que os questionários associam; Baixa como prova de que carisma melhora desempenho |

---

### Jacquart, P. & Antonakis, J. (2015). When does charisma matter for top-level leaders? Effect of attributional ambiguity. Academy of Management Journal, 58(4), 1051 a 1074.

- **Tipo:** dois estudos.
  - **Estudo 1:** arquivo histórico, **correlacional** (regressão sobre resultados eleitorais), com controles econométricos. Não há manipulação de nada.
  - **Estudo 2:** **experimento online** entre sujeitos, 2 (CEO carismático ou não) x 3 (desempenho da empresa bom, ambíguo ou ruim), com vídeo de telejornal encenado por atores. A decisão medida é hipotética.
- **Amostra e unidade de análise:**
  - **Estudo 1: 24 eleições presidenciais americanas, de 1916 a 2008**, e 48 discursos de aceitação da candidatura nas convenções (cartas de aceitação antes de existirem os discursos). A **unidade de análise é a eleição: n = 24**. O modelo completo (Modelo 3) tem 11 preditores mais a constante, o que deixa só 12 graus de liberdade (os testes aparecem como F(3, 12), F(1, 12), p. 1063). O desfecho é a fatia do voto democrata entre os dois grandes partidos; terceiros partidos foram excluídos.
  - Validação da medida de carisma: comparações com outras medidas em amostras de **9 a 26 presidentes** (p. 1061). Estabilidade: 27 discursos de 6 candidatos sorteados (p. 1061).
  - **Estudo 2: 717 participantes americanos do Amazon Mechanical Turk** ("usable sample", pp. 1065 a 1066). 47,84% mulheres, idade média 32,65 anos, 58,17% com diploma universitário, 31,94% em cargo pelo menos gerencial, 42% com ações ou fundos. São seis condições, o que dá cerca de 120 por condição (o artigo não informa o n de cada uma nem quantos foram excluídos pelas checagens de atenção).
- **Controle e sorteio:**
  - **Estudo 1:** sem sorteio (impossível). O controle é estatístico: o modelo econométrico de Ray Fair (crescimento do PIB per capita no ano da eleição, inflação, número de trimestres com crescimento forte, presidente concorrendo, tempo do partido no poder, guerras mundiais) e a diferença de tamanho entre os discursos. Checagens de robustez: previsão fora da amostra (cada eleição prevista por um modelo estimado sem ela), regressão em dois estágios (2SLS) para o "sinal de desempenho", teste de causalidade reversa (o carisma do candidato não foi previsto pelo resultado econômico esperado nem pela eleição anterior), simulações de Monte Carlo contra sobreajuste, logit fracionário e regressão mediana (pp. 1063 a 1064).
  - **Estudo 2:** cada participante viu uma só condição ("Participants only accessed one condition", p. 1065). O texto não descreve o procedimento de sorteio, mas o desenho entre sujeitos o implica. O grupo de comparação é o CEO não carismático, em cada nível de desempenho.
- **Quem mediu:**
  - **Estudo 1, desfecho:** medida objetiva (votos oficiais, dados de Fair, 2010).
  - **Estudo 1, carisma:** "Two graduate students" (dois estudantes de pós-graduação) **treinados** codificaram os 48 discursos frase a frase para a presença de 9 táticas verbais: metáforas, perguntas retóricas, histórias, contrastes, listas de três, convicção moral, sentimentos do coletivo, metas ambiciosas e confiança de que as metas serão atingidas (pp. 1059 a 1060). O escore é a soma das ocorrências.
    - **Cegamento parcial:** nomes, anos, partido e termos ideológicos foram ocultados, mas referências de época ("Iron Curtain", "Prohibition", "Vietnam War") foram mantidas (p. 1060). O artigo não diz se os codificadores sabiam das hipóteses ou dos resultados, e discursos famosos podem ser reconhecíveis.
    - **Concordância alta** no escore total: r = 0,90 (democratas) e 0,89 (republicanos).
    - O sistema de 9 táticas é **do próprio grupo do segundo autor** (Antonakis et al., 2011).
    - Só conteúdo verbal, de transcrições; voz e gestos não foram medidos (não havia gravação para a maior parte do período).
  - **Previsão de 2012:** os discursos de Obama e Romney foram codificados **pelos próprios dois autores** (não cegos), com kappa de 0,69 e 0,67 (p. 1065).
  - **Estudo 2:** o desfecho é o voto do participante, no papel imaginário de membro do conselho, para reconduzir ou substituir o CEO. A checagem da manipulação usou escalas do MLQ (percepção).
- **Resultado principal e tamanho do efeito (em linguagem simples):**
  - **Estudo 1** (Tabela 2, p. 1063, Modelo 3):
    - A interação "sinal de desempenho x carisma" foi negativa e significativa (b = -0,02; t = 2,26; p < 0,05; F(1, 12) = 5,13 para a interação sozinha). O "sinal de desempenho" é a margem de vitória prevista pelo modelo econômico de Fair: perto de zero significa economia ambígua e eleição apertada.
    - Numa eleição prevista como empate, cada tática a mais no discurso do democrata, em relação ao republicano, soma cerca de 0,13 ponto percentual ao democrata (b = 0,13; EP 0,05; beta padronizado 0,42). Tradução: um desvio padrão na diferença de carisma (cerca de 23 táticas, cálculo nosso com a Tabela 1) vale perto de 3 pontos percentuais de voto numa eleição empatada. Em eleição, isso é muito.
    - Com sinal ambíguo (1 DP abaixo da média), a inclinação do carisma foi 0,12 (p < 0,05); com sinal claro (1 DP acima), foi -0,05 (não significativa).
    - O R² passou de 0,91 (só Fair) para 0,93 (com carisma, Modelo 2) e 0,96 (com a interação, Modelo 3). Acerto do vencedor fora da amostra: 21 de 24 eleições nos Modelos 2 e 3, contra 17 de 24 do modelo só econômico; nas 13 eleições apertadas, o Modelo 2 acertou 10 e o de Fair, 6 (p. 1063).
    - Previsão de 2012 feita antes da eleição: Obama com 55,50% dos votos bipartidários; o real foi 51,96%. Acertou o vencedor. O modelo só econômico previa 49,05% (vencedor errado, mas erro menor em pontos: 2,9 contra 3,5).
  - **Estudo 2** (Tabela 3 e Fig. 2, p. 1067): o CEO carismático teve chance muito maior de recondução **nas três condições**:
    - desempenho ruim: de 16% para 53% (+37 pontos);
    - desempenho ambíguo: de 24% para 74% (+50 pontos);
    - desempenho bom: de 70% para 96% (+26 pontos).
    - O efeito foi maior no cenário ambíguo do que na média dos dois cenários claros (b = -0,18; t = 2,76; p < 0,01). Numa segunda medida, de investimento, o carisma aumentou a alocação em ações em 51% no cenário ambíguo e 42% no ruim, e não teve efeito no bom (nota 3, p. 1067).
- **Pontos fortes:**
  - **Uma previsão registrada antes do fato:** a primeira versão foi submetida em 18/09/2012, sete semanas antes da eleição, com a previsão de que Obama seria reeleito (nota na p. 1051). É um teste real, embora de um caso só.
  - Carisma medido pelo que foi dito, e não por questionário de percepção; codificadores treinados, com a identidade dos candidatos mascarada e boa concordância; validade convergente com outras medidas históricas de carisma (beta médio 0,58, p. 1061).
  - Desfecho objetivo (votos) e muito cuidado econométrico, com previsão fora da amostra, 2SLS, causalidade reversa, Monte Carlo e modelos alternativos.
  - Dois métodos que se complementam: dados reais (Estudo 1) e um experimento com N razoável (Estudo 2), em que a causalidade pode ser testada.
  - Os autores relatam o resultado que contrariou a própria hipótese (H3b) no Estudo 2.
- **Limitações:**
  - **Amostra muito pequena no Estudo 1: 24 eleições**, com 11 preditores e 12 graus de liberdade. O efeito central (a interação) tem t = 2,26, perto do limite de significância. Os próprios autores falam em "the limited sample size we had in Study 1" (p. 1070). Não há cálculo de poder.
  - **O ganho de acerto não vem do carisma (observação nossa, a partir da Tabela 1, p. 1060, que traz as previsões eleição a eleição só do Modelo 3).** As 4 eleições que o Modelo 3 acertou a mais que o de Fair foram 1916, 1948, 1976 e 2000, todas vitórias democratas no voto popular que Fair previa como derrota.
    - Em 3 delas o vencedor teve escore de carisma **menor** que o rival: Wilson 40 contra Hughes 46 (1916); Truman 26 contra Dewey 36,5 (1948); Gore 86 contra Bush 88,5 (2000). Pelas estimativas arredondadas da Tabela 2, o termo de carisma empurrou essas três previsões na direção errada.
    - Só em 1976 (Carter 61,5 contra Ford 47,5) o carisma ajudou.
    - O acerto extra do Modelo 3 vem, portanto, de outros termos. O "sinal de desempenho" entra como valor absoluto, sem direção partidária, numa equação de voto democrata; nesta amostra, isso funciona como um ajuste que favorece os democratas em eleições apertadas. As previsões eleição a eleição do Modelo 2 (que também acertou 21 de 24, com coeficiente de carisma não significativo: 0,03, t = 1,20) não aparecem no artigo e não puderam ser conferidas.
  - **A olho nu o padrão não aparece (cálculo nosso com a Tabela 1):** nas 13 eleições apertadas, o candidato com mais táticas venceu o voto popular em 6 (contagem bruta) ou 7 (táticas por frase), ou seja, cerca de metade. Kennedy (50,5) teve escore bem menor que Nixon (85) em 1960, e Kerry (123) muito maior que Bush (74,5) em 2004. O efeito só aparece dentro do modelo de regressão completo.
  - **Erro de previsão quase igual:** o erro absoluto médio dos modelos com carisma foi 2,70, 2,76 e 2,90 pontos, contra 2,85 do modelo de Fair; o Modelo 4 foi pior (p. 1063). Pequena inconsistência interna: pelos valores da Tabela 1, calculamos 2,55 para o Modelo 3, e não 2,76 (a diferença favorece os autores e não muda a conclusão).
  - **Medida:** só verbal, de transcrições, de discursos escritos com redatores (os autores discutem isso, pp. 1059 a 1060). A contagem cresce com o tamanho do discurso (controlado pelo número de frases). A validação usou amostras de 9 a 26 presidentes, e a estabilidade entre discursos do mesmo candidato foi modesta (correlação intraclasse 0,33, p. 1061).
  - **Sem replicação independente** dentro do artigo; fora do período 1916 a 2008, só a previsão de 2012.
  - **Estudo 2:**
    - Participantes do MTurk fazendo papel de conselho, numa decisão sem consequência real.
    - A manipulação do carisma junta três coisas: as táticas no comunicado do CEO (6 contra 0), a forma como o âncora descreve o CEO e o depoimento de um ex-funcionário sobre ele (p. 1066). Mistura retórica com elogio de terceiros e reputação; não isola o efeito das táticas.
    - Possível efeito teto na condição de bom desempenho (70% já reconduziam o CEO sem carisma), o que reduz o espaço para o carisma mostrar efeito ali.
    - Sem pré-registro, sem cálculo de poder e sem número de excluídos.
  - **A hipótese H3b não se confirmou no experimento:** a teoria dizia que o carisma não importaria quando o desempenho fosse claro, mas importou nos três cenários (pp. 1068 a 1069).
  - **Muitas análises:** vários modelos e checagens, mas o teste central (a interação) estava previsto na hipótese. Sem pré-registro formal, além da previsão de 2012.
  - **Generalização:** EUA, eleição presidencial, voto entre dois partidos, discursos de convenção; no Estudo 2, americanos online. Os autores limitam a teoria a líderes distantes, com pouca informação disponível para quem avalia (p. 1055). Não diz nada sobre palco, sala de aula ou relação próxima.
- **Exagero no próprio texto (com citação, se houver):**
  - Resumo: "in Study 2, we showed that CEO charisma and firm performance interact in predicting leader retention, confirming the results we found in Study 1" (p. 1051), quando o Estudo 2 contrariou a parte H3b.
  - "Our results demonstrate that charisma's effect is most evident when performance signals are ambiguous" (p. 1068): "demonstrate" é forte para 24 eleições mais um experimento com decisão hipotética.
  - "Overall, our models (...) performed substantially better than did the Fair model" (p. 1063), com diferenças de 0,09 a 0,15 ponto no erro médio e um dos modelos pior.
  - Sobre 2012: "It appears that the reason why Obama defied political gravity and won the election was because he had an incumbent advantage, and because he was more charismatic than Romney was" (p. 1070): explicação causal de um caso único.
  - "This extraordinary setting provides a controlled environment allowing for a direct test of our theory" (p. 1052): uma série histórica de eleições não é um ambiente controlado.
- **Conflito de interesse ou financiamento:** o PDF não traz declaração de financiamento nem de conflito de interesse. O sistema de codificação é do próprio Antonakis (Antonakis et al., 2011, "Can charisma be taught?", citado no artigo), o que é um interesse intelectual. **[memória, não conferido no PDF]** Antonakis é conhecido por palestras (inclusive TEDx) e por formação executiva sobre como aprender carisma.
- **Confiabilidade:** **Baixa** para o Estudo 1 tomado sozinho (24 casos, correlacional, medida criada pelo grupo do autor, ganho de previsão que não vem do termo de carisma). **Moderada** para o Estudo 2 (experimento com N razoável, mas decisão hipotética online e manipulação que mistura retórica com elogio de terceiros).
- **O que este estudo prova:**
  - Num experimento online com 717 americanos, um CEO apresentado como carismático (pelas próprias palavras e pelo que outros dizem dele) teve muito mais chance de ser reconduzido em qualquer cenário de desempenho, e o ganho foi maior quando o desempenho era ambíguo.
  - Nas eleições americanas de 1916 a 2008, acrescentar ao modelo econômico de Fair a diferença de táticas retóricas dos discursos de aceitação melhora o ajuste do modelo, e a interação com a ambiguidade econômica é estatisticamente significativa.
  - Discursos podem ser codificados para táticas verbais com boa concordância entre codificadores.
- **O que este estudo NÃO prova:**
  - Que o carisma decidiu eleições específicas, nem que "o mais carismático vence as eleições apertadas": nas 13 apertadas, isso aconteceu em cerca de metade.
  - Que usar mais táticas retóricas causa mais votos (o Estudo 1 é correlacional, com n = 24).
  - Que o efeito valha fora dos EUA, fora de eleições presidenciais ou para conselhos de administração de verdade.
  - Que só as táticas verbais, sem reputação e sem elogio de terceiros, mudem decisões: o Estudo 2 manipulou tudo junto.
  - Que o carisma "não importa" quando o desempenho é claro: o próprio experimento mostrou que importou.
- **Conferência do que o nosso relatório afirmou:** **confirmado** ("eleições presidenciais americanas de 1916 a 2008; o carisma pesa mais quando o desempenho do governo é ambíguo"), com precisões que o relatório deve acrescentar:
  1. São **24 eleições (48 discursos)**, um n pequeno por natureza, e o resultado do Estudo 1 é **correlacional**.
  2. "Desempenho ambíguo" significa, na prática, que o modelo econômico de Fair (crescimento, inflação, incumbência) previa uma eleição apertada; não é uma avaliação geral do governo.
  3. O carisma foi medido pela contagem de 9 táticas verbais nos discursos de aceitação, codificadas por dois pós-graduandos com identidade dos candidatos mascarada.
  4. O artigo tem um segundo estudo, **experimental** (717 pessoas do MTurk, CEO fictício), em que o carisma pesou em todos os cenários, mais no ambíguo.
  5. O ganho de acerto de vencedores (21 contra 17 de 24) não se deve ao termo de carisma: em 3 das 4 eleições que o Modelo 3 "corrigiu", o vencedor era o menos carismático pela própria medida.

---

### Tur, B., Harstad, J. & Antonakis, J. (2022). Effect of charismatic signaling in social media settings: Evidence from TED and Twitter. The Leadership Quarterly.

- **Tipo:** **dois estudos observacionais de campo**, com dados de arquivo de redes sociais. São correlacionais, com muitos controles e correção de erro de medida por variáveis instrumentais. **Não há experimento:** o carisma não foi manipulado em nenhum momento. Os próprios autores dizem que, para um efeito causal, seria preciso sortear o carisma em estudos futuros (p. 15). O Apêndice A traz uma reanálise de dados antigos do grupo (Antonakis et al., 2011: 41 líderes, 135 avaliadores, 458 observações), usada só para argumentar que o verbal pesa mais que o não verbal.
- **Amostra e unidade de análise:**
  - **TED (Estudo 1): 240 palestras** sorteadas de toda a população de palestras do site oficial do TED no dia da coleta, o que inclui palestras TEDx divulgadas no site principal (p. 5). A unidade é a palestra. O artigo não diz se algum palestrante aparece mais de uma vez; na prática, são cerca de 240 palestrantes. As visualizações foram coletadas em junho de 2016 e conferidas com coletas de março de 2015 e janeiro de 2018 (correlação de 0,99 entre as três). A atratividade das fotos foi avaliada por 244 participantes de um banco de sujeitos universitário (10 fotos cada).
  - **Twitter (Estudo 2): 2.964 tweets de apenas 60 contas**: 30 CEOs e 30 membros do Congresso dos EUA (metade democratas, metade republicanos), sorteados de listas públicas, cerca de 50 tweets por conta, num período de três meses, com coleta em dezembro de 2011 (p. 10).
    - **N de observações: 2.964 tweets. N de pessoas: 60.**
    - O único efeito significativo é **entre pessoas** (a média de táticas do autor). A base real desse achado são 60 autores.
- **Controle e sorteio:**
  - Sorteio só na seleção da amostra (palestras, contas e tweets), não no carisma. **Não há grupo controle.**
  - **Controles estatísticos** (43 variáveis no TED, 39 no Twitter):
    - TED: atratividade, sexo, fama antes da palestra (tamanho da página na Wikipédia), experiência anterior no TED, roupa vermelha, óculos, tema (13 categorias), profissão (10 categorias), uso de slides, duração, número de caracteres, idade da palestra e seu quadrado, PIB e população do país do evento, TED ou TEDx. Nos modelos de robustez, também gestos e voz.
    - Twitter: sexo, político ou CEO, partido, número de seguidores, menções, hashtags, links, citação de imprensa, foto, vídeo, dias desde a publicação, retweet de outro autor, intenção do tweet, e as médias de cada autor para essas variáveis.
  - O erro de medida foi tratado usando as notas dos codificadores B e C como instrumentos para as do codificador A. Isso corrige erro de medida, **não** variáveis omitidas.
- **Quem mediu:**
  - **Carisma verbal:** **três codificadores treinados** (A, B e C) leram as transcrições frase a frase, marcando as mesmas 9 táticas de Jacquart & Antonakis (2015) (p. 6). Como codificaram texto, não viam a aparência do palestrante. O artigo **não diz** se estavam cegos às visualizações ou às hipóteses.
    - Concordância no TED: alfa padronizado de 0,96 no nível da palestra; kappas par a par de 0,57, 0,49 e 0,52 no nível da frase (concordância moderada).
    - Concordância no Twitter: alfa de 0,74; kappas de 0,38, 0,43 e 0,34 (fraca a razoável). Dois dos três codificadores eram os mesmos do TED.
    - Checagem com um algoritmo de aprendizado profundo treinado nos dados do TED: correlação de 0,59 com a média dos codificadores no nível do autor (p. 11).
    - O sistema de táticas é do grupo do último autor.
  - **Gestos:** dois codificadores treinados viram os vídeos sem som (correlação de 0,73 para gestos do corpo e 0,60 para expressões faciais). Um deles mostrou viés pela aparência e pelo sexo do palestrante (p. 8). **Voz:** medida automática no Praat, em trechos dos 3 primeiros e 3 últimos minutos.
  - **Desfechos:** **medidas objetivas** (número de visualizações; número de retweets, que na época aparecia como "100+" acima de 100 e foi recodificado como 100) e avaliações voluntárias dos espectadores no site (porcentagem que marcou a palestra como "inspiring" ou "persuasive"). Os autores admitem que essas avaliações têm autosseleção que eles não conseguem modelar (p. 6).
- **Resultado principal e tamanho do efeito (em linguagem simples):**
  - **TED, visualizações** (Tabela 3, p. 9): coeficiente de 0,02 por tática (p < 0,01).
    - Tradução dos autores: **10 táticas a mais, cerca de 21% mais visualizações**. A palestra média tinha cerca de 45 táticas pelo codificador A (DP cerca de 25).
    - De 1 DP abaixo para 1 DP acima da média de carisma: de cerca de 940 mil para 2,48 milhões de visualizações (+164%).
    - Para comparar: atratividade de 1 DP abaixo para 1 DP acima, +73%. Os gestos não previram visualizações.
  - **TED, "inspiring":** 0,01 por tática, em escala logit (p < 0,01), com todos os controles (Tabela 4a).
  - **TED, "persuasive":** 0,02 por tática (p < 0,01), mas só depois de trocar o indicador de referência, porque o teste de sobreidentificação falhou. Os autores pedem cautela e falam em "partial support" para essa hipótese (p. 9).
  - **Twitter** (Tabela 6, p. 14):
    - **O número de táticas num tweet não previu os retweets daquele tweet** (efeito dentro do autor: -0,01; z = 0,21).
    - O que previu foi a **média do autor** (3,85; p < 0,001): um autor que passa de 16,6% para 29,7% na proporção média de táticas (+1 DP) vai de 3,31 para 5,46 retweets por tweet (+65%); de 1 DP abaixo para 1 DP acima, +172% (p. 12).
    - 74% dos tweets não tinham nenhuma tática, 23% tinham uma e menos de 4% tinham duas ou mais.
    - O efeito da média do autor seguiu significativo com estimador linear (2SLS: 31,82) e com Tobit instrumental (48,22), por unidade de proporção.
- **Pontos fortes:**
  - Desfechos objetivos e reais (visualizações e retweets), e não percepções de seguidores.
  - Carisma medido por comportamento codificado, e não por questionário, de forma independente do desfecho.
  - **Cálculo de poder para o TED:** mínimo de 136 palestras para 80% de poder; usaram 240 (p. 5). Palestras sorteadas.
  - Controles fortes para aparência, fama, tema, duração e idade da palestra; correção de erro de medida; muitas checagens de robustez; resultado estável em três datas de coleta.
  - Dados públicos no Mendeley (p. 1).
  - Transparência: relatam o efeito nulo do tweet individual e reconhecem que o desenho não permite conclusão causal.
- **Limitações:**
  - **Correlacional:** o desenho não permite dizer que as táticas causam mais audiência. Os próprios autores apontam variáveis omitidas possíveis: a promoção feita pelo próprio TED (se o TED promove mais as palestras "carismáticas", o efeito está superestimado) e a inteligência do palestrante (p. 15). A qualidade do conteúdo também pode andar junto com as táticas. O argumento de que a distribuição normal dos escores indica "pouca seleção" é fraco.
  - **Twitter:** só 60 pessoas, e o efeito é entre pessoas, que diferem em muito mais coisas que táticas (cargo, temas, reputação, rede de contatos). Dados de 2011, na era dos 140 caracteres, com retweets truncados em 100. Concordância fraca entre codificadores. O efeito no nível do tweet foi nulo; os autores levantam falta de poder nesse nível (p. 13).
  - O escore de carisma cresce com palestras mais longas e com mais palavras. Os controles de duração e caracteres, e a versão que usa essas variáveis como instrumentos, atenuam o problema, mas mostram quanto o escore depende do tamanho (os controles explicam 71% da variância do escore, p. 8).
  - **Medida do não verbal fraca:** gestos numa escala de 0 a 5 dada por dois codificadores (um deles enviesado) e voz em trechos de 3 minutos. A conclusão de que "o verbal importa mais que o não verbal" depende dessa medida fraca do não verbal.
  - "Inspiring" e "persuasive" vêm de quem escolheu avaliar (autosseleção), e "persuasive" exigiu mudança de especificação.
  - **Sem pré-registro.** Muitas especificações (7 modelos para visualizações, 5 para cada adjetivo, 6 para o Twitter). Os resultados centrais se mantêm entre elas, o que é um bom sinal.
  - Discrepância no texto: diz que o Tobit instrumental estima "4.41 retweets (i.e., 46.89% higher)" (p. 13), mas a Tabela 6 mostra 48,22 (p. 14). Provável erro de digitação.
  - **Generalização:** TED (vídeo, público global, em inglês) e Twitter de CEOs e congressistas americanos em 2011. Não testa sala de aula, reunião, palco presencial nem as redes sociais de hoje.
- **Exagero no próprio texto (com citação, se houver):**
  - Título: "Effect of charismatic signaling...", com dados correlacionais.
  - Conclusão: "Our results provide initial evidence that verbal charismatic signaling determines influence success in informal leadership settings such as in social media" (p. 15). "Determines" é linguagem causal.
  - Discussão: "we found that charismatic signaling increases measures of social influence" (p. 13), enquanto nas limitações os autores admitem que um efeito "causally interpretable" exigiria sorteio (p. 15).
  - "observers must have updated their initial classification on the basis of how much charisma the speaker signaled" (p. 13): descreve um processo mental que não foi medido.
  - Resumo: "using more verbal charismatic signals predicted (...) more retweets", sem avisar que, tweet a tweet, não previu; só a média do autor previu.
  - Recomenda treinamento em sinalização carismática a partir de dados correlacionais, ainda que com a ressalva "if replicated" (p. 15).
- **Conflito de interesse ou financiamento:** financiado pelo Fundo Nacional Suíço de Ciência (projeto 100018_169793, de Christian Zehnder e John Antonakis), p. 16. Não há declaração formal de conflito de interesse. Há interesse intelectual e profissional do último autor, visível no próprio artigo: o sistema de táticas é dele, ele é coautor de um artigo de divulgação na Harvard Business Review sobre como aprender carisma (Antonakis, Fenley & Liechti, 2012) e de um software de codificação automática de carisma (Garner et al., 2019), e o texto recomenda ampliar treinamentos em sinalização carismática. **[memória, não conferido no PDF]** Antonakis faz palestras e formação executiva sobre carisma.
- **Confiabilidade:** **Moderada** para o TED (correlacional com bons controles, amostra com poder calculado, desfecho objetivo). **Baixa** para o Twitter como evidência de efeito (60 pessoas, efeito só entre pessoas, concordância fraca na codificação, dados antigos e truncados).
- **O que este estudo prova:**
  - Entre 240 palestras TED sorteadas, as que têm mais táticas verbais (metáforas, histórias, contrastes, listas de três etc.) têm, em média, mais visualizações e uma proporção maior de espectadores que as marcam como "inspiradoras", mesmo comparando palestras de mesma duração, tema, fama do palestrante e atratividade.
  - Entre 60 CEOs e congressistas americanos no Twitter em 2011, quem usava táticas com mais frequência recebia, em média, mais retweets.
  - As táticas verbais podem ser codificadas em texto com concordância razoável (TED) a fraca (tweets).
- **O que este estudo NÃO prova:**
  - Que acrescentar táticas a uma palestra cause mais visualizações: não houve manipulação.
  - Que um tweet com mais táticas seja mais compartilhado: o dado mostra efeito nulo no nível do tweet.
  - Que o verbal importe mais que o não verbal em geral: o não verbal foi mal medido.
  - Que os resultados valham para plateias presenciais, salas de aula, outros idiomas ou as redes sociais atuais.
  - Que os números (+21%, +164%) sejam ganhos que um palestrante possa esperar ao treinar as táticas.
- **Conferência do que o nosso relatório afirmou:** **corrigir:** a frase acerta no TED e no desenho correlacional, mas precisa de dois ajustes e de acréscimos.
  1. **"Mais retweets" só vale entre autores:** contas que em média usavam mais táticas tinham mais retweets; **tweets individuais com mais táticas não tiveram mais retweets**. E são só **60 contas** (2.964 tweets).
  2. **"Avaliações mais altas"** quer dizer maior proporção de espectadores que marcaram a palestra como "inspiradora" (e "persuasiva", com ressalva metodológica dos próprios autores), e não uma nota média.
  3. Acrescentar: 240 palestras, codificadas a partir das transcrições por três codificadores treinados do grupo dos autores (cegos à aparência; cegamento às visualizações não informado). Não há experimento, e "desenho correlacional" está certo.

---

### Banks, G. C., Engemann, K. N., Williams, C. E., Gooty, J., McCauley, K. D. & Medaugh, M. R. (2017). A meta-analytic review and future research agenda of charismatic leadership. The Leadership Quarterly.

- **Tipo:** **meta-análise psicométrica** (método de Hunter e Schmidt) de estudos primários correlacionais. Corrige só a falta de confiabilidade das medidas; não corrige restrição de amplitude (u = 1,0 em todas as linhas do Apêndice).
- **Amostra e unidade de análise:**
  - **76 amostras independentes e 36.031 participantes** (resumo, p. 1, e método, p. 7). O resumo fala em "76 independent studies"; o método fala em "76 samples". Contagem nossa no Apêndice: 76 amostras vindas de cerca de 66 fontes diferentes (autor e ano).
  - **O N total engana.** As duas maiores amostras são bases normativas de questionário, usadas só na análise de gênero: Center for Leadership Studies (2000, manual do MLQ), n = 8.954, e Kouzes & Posner (1995, The Leadership Challenge), n = 5.838. Juntas, somam cerca de 41% do N total.
  - **Para desempenho, a base é muito menor** (Tabela 5, p. 11):
    - desempenho individual do liderado, avaliado pelo chefe: motivação inspiradora, k = 9, N = 1.861; visão, k = 5, N = 1.318; escala de Conger e Kanungo, k = 2, N = 411; "outras combinações" de itens, k = 11, N = 2.546;
    - comportamentos de cidadania organizacional (OCB): influência idealizada, k = 2, N = 141; motivação inspiradora, k = 4, N = 523;
    - desempenho de grupo ou empresa: k = 4, N = 413.
    - Contagem nossa no Apêndice: todas as análises de desfecho somam **28 amostras e cerca de 5.900 pessoas**.
  - A unidade de análise é a correlação de cada amostra; dentro de cada estudo, líderes avaliados por liderados.
  - **Busca:** bases publicadas e não publicadas até 31/08/2015, teses, anais de congressos, chamada em listas de e-mail, **204 pedidos diretos a autores**, e as amostras de meta-análises anteriores de liderança transformacional (p. 6).
- **Controle e sorteio:** não se aplica diretamente a uma meta-análise. O artigo não descreve o desenho dos estudos primários, mas, pelos critérios e pelo Apêndice, são correlações de campo, sem sorteio. O "controle" que os autores fazem é de seleção:
  - só entraram desfechos medidos por outra fonte (chefe ou medida objetiva), para reduzir o viés de mesma fonte;
  - os antecedentes escolhidos são relativamente estáveis (personalidade, inteligência, sexo, idade, escolaridade);
  - desfechos como confiança e satisfação foram excluídos por serem endógenos (pp. 4 e 7).
- **Quem mediu:**
  - **Carisma: sempre questionário de percepção respondido por outras pessoas** (em geral liderados): "none of the ratings of leaders were self-ratings" (p. 7). As escalas são o **MLQ 5X** (influência idealizada atribuída, influência idealizada comportamental e motivação inspiradora), a escala de **Conger e Kanungo** (articulação de visão) e a de **Podsakoff** (articular uma visão).
  - **Estudos com medida objetiva, como a codificação de discursos, foram excluídos de propósito:** "we determined to exclude studies that focused on historical leaders (e.g., through the study of speeches)" (p. 6). Ou seja, a meta-análise se apoia exatamente no tipo de medida que a crítica da circularidade condena (Antonakis et al., 2016; van Knippenberg e Sitkin, 2013), e que Tur et al. descrevem como incapaz de medir carisma como causa.
  - Personalidade: autorrelato do líder. Desempenho e OCB: avaliação do supervisor. Desempenho de grupo ou empresa: medida objetiva ou de outra fonte.
  - **Viés de método comum (mesma pessoa avaliando líder e desempenho):** reduzido pelo critério de inclusão, mas **não eliminado**.
    - Os autores admitem que pode haver efeito de pista de desempenho (quem vê bons resultados avalia o líder como mais carismático), simultaneidade (empresas boas escolhem ou treinam líderes bons) e variáveis omitidas (p. 13).
    - O avaliador do desempenho do liderado costuma ser o próprio chefe cujo carisma o liderado avalia. São duas pessoas, mas da mesma relação, e simpatia mútua pode criar correlação.
    - Os autores abriram uma exceção ao próprio critério: em desempenho de tarefa, mantiveram estudos com MLQ de itens não especificados "for comparison purposes" (p. 6). É nessa categoria que aparecem correlações atípicas: Goodwin et al. (2001), r = 0,83, e Bass (1985), r = 0,67.
  - Codificação da meta-análise: cinco autores, kappa de 0,90 a 1,0 em 185 decisões (p. 7).
- **Resultado principal e tamanho do efeito (em linguagem simples):**
  - **Desempenho individual (avaliado pelo chefe):**
    - motivação inspiradora: ρ = 0,20 (IC 95% de 0,16 a 0,25);
    - visão: ρ = 0,21 (IC de 0,10 a 0,31);
    - Conger e Kanungo: ρ = 0,45 (só 2 estudos);
    - outras combinações: ρ = 0,33 (IC de 0,18 a 0,49), com dispersão enorme: intervalo de credibilidade de 0,00 a 0,67, e só 7% da variância explicada por artefatos.
    - Tradução: uma correlação de cerca de 0,2 equivale, grosso modo, a 60% contra 40% de chance de o liderado estar acima da mediana de desempenho quando se compara quem tem chefe avaliado como mais inspirador com quem tem chefe avaliado como menos inspirador (tradução aproximada, cálculo nosso). Isso explica cerca de 4% da variação do desempenho.
    - Sem as duas amostras atípicas (0,83 e 0,67), a média observada de "outras combinações" cai de 0,29 para 0,19 (cálculo nosso no Apêndice).
  - **OCB:** ρ = 0,28 para motivação inspiradora (k = 4, IC de 0,20 a 0,37); ρ = 0,12 para influência idealizada (k = 2, IC de -0,05 a 0,28, **não significativo**).
  - **Desempenho de grupo ou empresa: ρ = 0,08 (k = 4, N = 413, IC 95% de -0,02 a 0,17), não significativo.** Só no subgrupo de líderes de nível mais baixo (k = 2, N = 144) chega a 0,19.
  - **Antecedentes** (Tabela 2, pp. 9 a 10): extroversão, ρ de 0,23 a 0,25; amabilidade, 0,15 a 0,26; abertura, 0,13 a 0,16; neuroticismo, -0,13 a -0,14; conscienciosidade, 0,06 a 0,07; inteligência, 0,14 a 0,21 (k de 2 a 3); mulheres levemente mais bem avaliadas (ρ de -0,02 a -0,07); idade e escolaridade quase nulas. Personalidade e inteligência juntas explicam de 7% a 9% da variação nas notas de carisma (Tabela 3).
- **Pontos fortes:**
  - Busca ampla, com literatura não publicada e 204 pedidos a autores, o que reduz o viés de gaveta.
  - Critério deliberado contra o pior viés: excluíram desfechos da mesma fonte e desfechos endógenos.
  - Separam dimensões e escalas em vez de misturar tudo, e publicam os dados de entrada de cada amostra no Apêndice (dá para conferir, como fizemos).
  - Codificação com alta concordância; análise de sensibilidade "um estudo removido".
  - Limitações reconhecidas com franqueza (pp. 13 a 14), inclusive a impossibilidade de inferir causa: "another limitation to keep in mind is the inability to prove causality" (p. 14).
- **Limitações:**
  - **Medida circular:** todo o carisma vem de questionários de percepção do tipo MLQ, e estudos com medida objetiva foram excluídos. Notas de "carisma" dadas por liderados carregam a simpatia, o desempenho já observado e a imagem de líder ideal de quem responde.
  - **k pequeno onde importa:** a maioria das células de desfecho tem k de 2 a 5. Os próprios autores admitem que as distribuições são "noticeably smaller than the typical meta-analytic distribution" (p. 8).
  - **Heterogeneidade:** reportada por DP de ρ, intervalo de credibilidade de 80% e porcentagem de variância explicada por artefatos. Com k de 2 a 5, esses números dizem pouco: várias células mostram 99% e um intervalo de credibilidade colapsado num ponto, o que é efeito do k pequeno, e não prova de homogeneidade. A única célula de desempenho com k maior ("outras combinações") é muito heterogênea. Moderadores quase não puderam ser testados (pp. 13 a 14).
  - **Viés de publicação: não foi testado para nenhum desfecho de desempenho.** Foi testado só como exemplo para gênero (trim and fill, meta-análise cumulativa e modelo de seleção), com pouco ou nenhum viés (p. 7). A justificativa é que as outras distribuições tinham menos de 15 a 20 amostras.
  - **Robustez:** a análise "um estudo removido" mostra variação de 0,10 em "outras combinações" e de 0,02 em motivação inspiradora (p. 12).
  - **Corrige ou só descreve?** Corrige a confiabilidade das medidas (às vezes imputando a confiabilidade média quando o estudo não informava). **Não corrige** viés de método comum, efeito de pista de desempenho, variáveis omitidas, causalidade reversa nem viés de publicação nos desfechos; esses problemas são apenas **descritos** nas limitações. Também não corrige restrição de amplitude.
  - **Inconsistência:** excluíram uma estimativa por confiabilidade baixa (alfa de 0,42, p. 7), mas mantiveram Schriesheim et al. (2006), com confiabilidade do desfecho de 0,32, o que infla muito a correção (cálculo nosso: r = 0,28 vira cerca de 0,53 depois de corrigido).
  - Pequenas divergências entre texto e tabela: gênero e motivação inspiradora aparecem como k = 27, N = 22.863 no texto (p. 8) e k = 26, N = 22.802 na Tabela 2 (p. 10).
  - **Sem pré-registro** de protocolo mencionado.
  - **Generalização:** adultos em organizações, majoritariamente líderes de nível baixo, e "charismatic leadership is primarily studied in individualistic countries" (p. 14).
- **Exagero no próprio texto (com citação, se houver):**
  - Conclusão: "charisma in leaders proved to be an important predictor of supervisor-rated task performance as well as group- or firm-level performance" (p. 15). Para grupo ou empresa, ρ = 0,08 com intervalo de confiança que passa por zero, em 4 estudos.
  - Resultados: "Similar results were also found in support of hypothesis 7" (p. 10), para o mesmo dado não significativo.
  - Discussão: "charismatic leadership can lead to increases in positive follower behaviors (...) What's more, charismatic leadership may also result in higher levels of group- or firm-level performance" (p. 13). É linguagem causal sobre correlações.
  - "Purged of such biases" (p. 12), sobre os antecedentes, quando o próprio artigo diz que essas relações "could be explained by omitted variables or simultaneity" (p. 2).
  - "using the most precise measures (Antonakis et al., 2016)" (p. 15): as medidas são questionários do tipo MLQ, que o próprio Antonakis et al. (2016) critica.
  - "our review points at the reason why we remain enamored with charisma" (...) "a strong positive association with important outcomes" (p. 3): "strong" para correlações em torno de 0,2 e 0,08.
  - "we offer these results as the best estimates of the true population effect sizes" (p. 8), com k de 2 a 5 em muitas células.
- **Conflito de interesse ou financiamento:** o PDF não traz declaração de financiamento nem de conflito de interesse. Não há sinal de interesse comercial dos autores no resultado. O MLQ é um instrumento comercial (Mind Garden), mas não pertence aos autores.
- **Confiabilidade:** **Moderada** como mapa descritivo do que os questionários de carisma costumam correlacionar (busca ampla, dados abertos, k razoável em gênero e em alguns traços). **Baixa** como evidência de que carisma melhora desempenho: medidas de percepção, k pequeno, viés de publicação não testado nos desfechos, um dos três desfechos não significativo e nenhuma base causal.
- **O que este estudo prova:**
  - Em estudos de campo, líderes que os liderados avaliam como mais inspiradores ou visionários têm liderados com desempenho um pouco melhor na avaliação do chefe (correlação de cerca de 0,2) e mais comportamentos de cidadania.
  - As notas de "carisma" em questionário se associam modestamente a extroversão, amabilidade, abertura, inteligência e baixo neuroticismo; a diferença entre homens e mulheres é pequena (mulheres levemente acima).
  - A literatura com medidas consideradas menos enviesadas é pequena: os próprios autores ficaram "struck by how few studies exist that rigorously test antecedents and outcomes of charismatic leadership free from endogeneity bias" (p. 15).
- **O que este estudo NÃO prova:**
  - Que carisma **causa** desempenho: os estudos são correlacionais e os autores dizem isso.
  - Que carisma melhora o desempenho de grupos ou empresas: o resultado não foi significativo.
  - Que o carisma medido por comportamento (o que o líder diz e faz) se associe a desempenho: esse tipo de estudo foi excluído.
  - Que os 36.031 participantes sustentam a ligação com desempenho: essa ligação se apoia em cerca de 28 amostras e 5.900 pessoas, e em várias células em 2 a 5 estudos.
  - Que os efeitos estejam livres de viés de publicação nos desfechos: isso não foi testado.
- **Conferência do que o nosso relatório afirmou:** **corrigir:** os números estão certos (76 amostras, N = 36.031, como no resumo), e é verdade que a meta-análise se apoia em questionários do tipo criticado pela tese da circularidade. Mas a frase precisa de três ajustes.
  1. O N de 36.031 é o total de todas as análises, e quase metade vem de duas bases normativas usadas só para gênero. **A ligação com desempenho se apoia em cerca de 28 amostras e 5.900 pessoas**, com 2 a 11 estudos por célula.
  2. "Liga carisma a desempenho" vale para **desempenho individual do liderado avaliado pelo chefe** (ρ cerca de 0,20 a 0,21, ou 0,45 com 2 estudos) e para OCB. Para **desempenho de grupo ou empresa, o resultado não foi significativo** (ρ = 0,08; IC de -0,02 a 0,17; k = 4).
  3. Sobre a circularidade, acrescentar que é pior do que parecia e também um pouco atenuada: os autores **excluíram de propósito os estudos com medida objetiva** (discursos) e ficaram só com MLQ, Conger e Kanungo e Podsakoff; por outro lado, tentaram reduzir o viés aceitando apenas desfechos de outra fonte. O viés de método comum e o viés de publicação ficaram descritos, não corrigidos.
