# Critérios de avaliação de confiabilidade

Contexto: o leitor é um palestrante e educador brasileiro que vai usar estes estudos para ensinar carisma. A preocupação explícita dele é com estudos feitos com poucas pessoas e "vendidos" como grandes achados. Seja rigoroso e cético, mas justo: não invente defeitos, e reconheça quando o desenho é bom.

## Como ler o artigo

1. Carregue a ferramenta com ToolSearch (query: `select:mcp__Google_Drive__read_file_content`) e leia o PDF pelo `fileId` informado. Leia o texto inteiro, incluindo método, resultados, tabelas, limitações e notas sobre financiamento ou conflito de interesse.
2. Se o texto vier truncado ou ilegível, diga exatamente que partes faltaram. Não preencha lacunas com memória sem marcar **[memória, não conferido no PDF]**.
3. Cite números exatamente como aparecem no PDF, com a página ou seção quando possível.

## O que extrair de cada artigo empírico

- **Tipo de estudo**: meta-análise; experimento randomizado de campo; experimento de laboratório; quase-experimento; pré e pós sem controle; correlacional ou observacional; arquivo histórico; estudo de caso.
- **Amostra**: N total, N por grupo ou condição, quem eram (estudantes, gerentes, país), e a unidade de análise (pessoas, discursos, avaliadores, palestras). Atenção a estudos em que o N de "observações" é grande mas o de pessoas é pequeno.
- **Grupo de controle e sorteio**: houve? Como?
- **Quem mediu o resultado**: os próprios participantes (autorrelato), avaliadores que sabiam a condição, avaliadores cegos, medida objetiva, ou ferramenta criada pelos próprios autores.
- **Tamanho do efeito**: valor reportado (d, r, beta, porcentagem) com intervalo de confiança se houver, e tradução em linguagem simples do que isso significa na prática.
- **Poder estatístico**: os autores calcularam? A amostra parece pequena para o efeito alegado?
- **Muitos desfechos ou análises**: testaram muitas coisas e destacaram as que deram certo?
- **Pré-registro**: as hipóteses e a análise foram registradas antes da coleta?
- **Generalização**: até onde o resultado pode ser levado (país, tipo de público, contexto presencial ou online, palco versus escritório).
- **Conflito de interesse**: os autores vendem treinamento, ferramenta ou consultoria ligada ao resultado? O artigo declara financiamento?
- **Exagero**: o resumo ou a conclusão afirmam mais do que os dados mostram? Cite o trecho.

## O que extrair de cada texto teórico ou de revisão conceitual

- Qual é a tese central, em duas ou três frases.
- Em que se apoia (dados próprios, revisão de outros estudos, argumento lógico).
- O que ela permite e o que não permite afirmar.
- Se possível, o que se sabe sobre testes posteriores dessa teoria (marque **[memória, não conferido]** se não estiver no PDF).
- Não dê nota de confiabilidade empírica a texto teórico. Use "Não se aplica (teórico)" e avalie a força do argumento e a utilidade para quem ensina.

## Escala de confiabilidade (para estudos empíricos)

- **Alta**: desenho forte (randomizado com controle, ou meta-análise bem feita, ou resultado replicado de forma independente), amostra adequada, medida independente ou objetiva, conclusões proporcionais aos dados.
- **Moderada**: desenho razoável com uma limitação importante (amostra pequena, sem replicação, medida autorrelatada, correlacional com bons controles).
- **Baixa**: várias limitações juntas (sem grupo controle, amostra muito pequena, medida dos próprios autores ou dos participantes, conclusões maiores que os dados).
- **Muito baixa**: não permite conclusão causal nem geral.

## Formato de saída por artigo

```
### [Autores (ano)]. Título
- Tipo:
- Amostra e unidade de análise:
- Controle e sorteio:
- Quem mediu:
- Resultado principal e tamanho do efeito (em linguagem simples):
- Pontos fortes:
- Limitações:
- Exagero no próprio texto (com citação, se houver):
- Conflito de interesse ou financiamento:
- Confiabilidade: [Alta | Moderada | Baixa | Muito baixa | Não se aplica (teórico)]
- O que este estudo prova:
- O que este estudo NÃO prova:
- Conferência do que o nosso relatório afirmou: [confirmado | corrigir: ...]
```

Escreva em português do Brasil. Não use travessão (—) nem meia-risca (–) em nenhum lugar; use vírgula, dois-pontos, parênteses ou ponto.
