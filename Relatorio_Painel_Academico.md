# Relatório do Painel Acadêmico

**Banco de Dados II · Data Analytics Challenge · Semestres 1 e 2 de
2026**

## Apresentação

Este relatório apresenta a análise realizada a partir do painel
acadêmico desenvolvido com o banco de dados `education_analytics`. A
proposta foi transformar os registros acadêmicos em informações que
ajudem a compreender melhor os resultados da instituição e apoiem
decisões do dia a dia. Ao longo do trabalho, buscamos responder a uma
pergunta central: em quais pontos a instituição está tendo bons
resultados, onde existem dificuldades e quais atitudes podem ser tomadas
a partir dessas informações? É importante destacar que os dados
utilizados são fictícios e foram organizados para a realização da
atividade.

## Conhecendo a base de dados

A análise foi construída a partir de três tabelas relacionadas entre si.
A tabela de cursos reúne seis cursos, com informações sobre seus nomes,
áreas e valores de mensalidade. A tabela de alunos contém 180 registros,
com dados como nome, idade e cidade. Já a tabela de matrículas reúne 360
registros, considerando que cada aluno possui uma matrícula em cada um
dos dois semestres analisados.

Nas matrículas, foram considerados o curso, o semestre, a situação do
aluno, a nota final, a frequência e o percentual de bolsa. A situação
pode ser aprovado, reprovado, cursando ou evadido. Como os alunos que
ainda estão cursando ou que evadiram podem não ter uma nota final ou
frequência registrada, esses campos também podem aparecer sem
preenchimento.

De forma geral, a base apresenta 180 alunos e 360 matrículas. Somando os
dois semestres, a receita líquida calculada foi de **R\$ 197.611,00**.
Também foram identificadas 34 matrículas com situação de evasão, o que
representa **9,44%** do total.

## Receita líquida dos cursos

O primeiro indicador procurou mostrar quais cursos geram maior e menor
receita para a instituição, considerando os descontos concedidos por
meio das bolsas. Para chegar a esse resultado, foi considerado o valor
da mensalidade com o desconto correspondente, e as matrículas de alunos
evadidos foram retiradas do cálculo, pois esses alunos deixam de
contribuir com a receita.

O curso de Análise e Desenvolvimento de Sistemas (ADS) apresentou a
maior receita líquida, com **R\$ 40.800,00**. Em seguida aparecem Redes,
com **R\$ 35.802,00**, e Design, com **R\$ 34.056,00**. Administração
registrou **R\$ 31.498,50**, Marketing ficou com **R\$ 28.340,00** e
Logística apresentou **R\$ 27.114,50**.

A diferença entre ADS e Logística é significativa: o valor líquido
gerado por ADS é cerca de 50% maior. Parte dessa diferença está
relacionada ao valor das mensalidades, que é de R\$ 850,00 em ADS e R\$
610,00 em Logística. Os três cursos com menor receita pertencem à área
de Gestão. Esse resultado ajuda a instituição a avaliar onde pode
concentrar ações de divulgação e quais cursos merecem uma análise mais
cuidadosa.

## Distribuição dos alunos por cidade

Também foi analisada a cidade de origem dos alunos para entender como a
instituição está alcançando a região. Pinhais aparece em primeiro lugar,
com 52 alunos. Curitiba conta com 44, Araucária tem 43 e Colombo
registra 41 alunos.

A diferença entre a cidade com maior número de alunos e aquela com menor
número é de apenas 11 pessoas. Isso mostra que a distribuição está
relativamente equilibrada e que nenhuma das quatro cidades concentra
sozinha a maior parte da base de alunos. Com isso, as ações de captação
podem continuar sendo realizadas de maneira distribuída, buscando
fortalecer parcerias e oportunidades em todas essas localidades.

## Matrículas por área de conhecimento

A análise das matrículas por área mostrou 60 registros em Criatividade,
120 em Tecnologia e 180 em Gestão. À primeira vista, Criatividade parece
ser a área menos procurada. No entanto, é necessário considerar que ela
possui apenas um curso, enquanto Tecnologia possui dois e Gestão possui
três.

Quando observamos a quantidade de matrículas por curso, percebemos que
todos apresentam exatamente 60 registros. Portanto, os números não
indicam falta de interesse por uma área específica. A diferença no total
acontece porque cada área reúne uma quantidade diferente de cursos. Essa
observação é importante para evitar decisões baseadas em uma
interpretação incompleta dos dados, como investir mais em divulgação
apenas porque uma área apresenta um total menor de matrículas.

## Desempenho dos alunos bolsistas

Outro ponto observado foi o desempenho dos alunos que recebem bolsas de
10% ou mais. Entre as maiores notas encontradas, dois alunos alcançaram
9,97. Um deles possui bolsa de 50% e o outro, de 25%. Também aparecem
resultados de 9,94, 9,87 e 9,85, associados a diferentes percentuais de
bolsa. Isso mostra que há alunos bolsistas com desempenho acadêmico
bastante elevado.

Por outro lado, a análise também identificou alunos bolsistas com notas
abaixo de 7. Considerando apenas as matrículas que possuem nota
registrada, foram encontrados 151 casos. Desse total, 68 ficaram abaixo
de 7, o equivalente a **45,03%**. Entre os alunos com bolsa de 10%,
foram 26 casos abaixo de 7 em um total de 55 registros com nota, ou
47,27%. Na faixa de 25%, foram 24 casos em 59 registros, representando
40,68%. Já na faixa de 50%, foram 18 casos em 37 registros, o que
corresponde a 48,65%.

Os percentuais são relativamente próximos entre as três faixas. Por
isso, não é possível afirmar que um percentual maior de bolsa, por si
só, esteja relacionado a um desempenho melhor ou pior. Os resultados
mais altos também aparecem entre os bolsistas, o que reforça a
importância de observar cada situação e oferecer acompanhamento
acadêmico quando necessário.

É preciso considerar ainda que existem 215 matrículas de alunos
bolsistas, mas somente 151 possuem nota final registrada. As outras 64
correspondem a alunos que ainda estão cursando ou que evadiram. Esses
registros sem nota não devem ser tratados como notas zero nem incluídos
no cálculo de desempenho. Por isso, a comparação foi feita somente com
as matrículas que possuem uma nota válida.

## Evasão por curso

A taxa de evasão foi analisada para identificar em quais cursos a
instituição pode estar perdendo mais alunos e, consequentemente,
comprometendo parte da receita. Administração, Marketing e Logística
apresentaram sete matrículas evadidas cada, o que representa uma taxa de
**11,67%** em cada curso. Design registrou cinco evasões, com taxa de
8,33%. ADS e Redes tiveram quatro evasões cada, correspondendo a 6,67%.

Os resultados chamam a atenção porque os três cursos com maior evasão
também estão entre aqueles que apresentaram menor receita líquida. Isso
indica que a área de Gestão merece atenção especial. Antes de concentrar
esforços apenas em novas campanhas para atrair alunos, pode ser mais
importante compreender por que esses estudantes estão deixando os cursos
e desenvolver ações para melhorar a permanência.

## Como funciona o painel interativo

Os cinco indicadores foram reunidos em um painel web com identidade
visual inspirada no ambiente universitário, utilizando azul-marinho e
dourado, além de um modo escuro automático. O painel permite filtrar as
informações por semestre, área, curso, cidade e faixa de bolsa. Também
oferece a opção de limpar os filtros e voltar à visualização geral.

Uma das funcionalidades é a possibilidade de clicar diretamente em uma
barra de um gráfico para aplicar um filtro ao painel inteiro. Ao clicar
novamente na mesma barra, o filtro é removido. Quando uma seleção é
feita, os cartões de resumo, os cinco indicadores e a tabela com as
maiores notas são atualizados em conjunto. O painel também apresenta uma
leitura automática, com frases construídas a partir dos dados que estão
sendo exibidos.

Para facilitar a comparação, cada gráfico desconsidera o filtro
relacionado à sua própria dimensão, mantendo visíveis as demais opções.
Quando nenhum filtro está ativo, os valores apresentados no painel
correspondem aos resultados das consultas utilizadas neste relatório.

## Considerações finais

A análise mostra que ADS e Redes apresentam uma combinação favorável de
receita líquida e menor taxa de evasão. Por esse motivo, são cursos que
merecem atenção nas estratégias de divulgação e investimento. Em
contrapartida, Administração, Marketing e Logística precisam de um olhar
mais próximo, pois apresentam as menores receitas e as maiores taxas de
evasão. Nesse caso, ações de acompanhamento e retenção podem ser mais
importantes do que simplesmente ampliar a captação de novos alunos.

Os dados dos bolsistas também merecem acompanhamento. Embora existam
estudantes com notas muito altas, quase metade daqueles que possuem nota
registrada ficou abaixo de 7. Isso indica a importância de oferecer
apoio acadêmico e observar as necessidades dos estudantes, sem
considerar apenas o percentual de desconto recebido. Em relação à origem
dos alunos, a distribuição equilibrada entre Pinhais, Curitiba,
Araucária e Colombo sugere que a instituição pode manter uma estratégia
de captação regional, sem concentrar todos os esforços em uma única
cidade.

## Limitações da análise

Os resultados precisam ser interpretados com cuidado. Eles mostram
relações entre os dados, mas não explicam, sozinhos, as causas dos
acontecimentos. Por exemplo, a análise identificou uma evasão maior nos
cursos de Gestão, mas não permite afirmar por que esses alunos
abandonaram os estudos. Para entender isso, seria necessário investigar
outros fatores, como dificuldades financeiras, rotina de trabalho,
satisfação com o curso e motivos pessoais.

Outro ponto importante é que a receita apresentada reúne os dois
semestres e considera uma mensalidade por matrícula ativa. Portanto,
esse valor não deve ser interpretado como o faturamento anual da
instituição. Além disso, os dados são fictícios e todos os cursos
possuem exatamente 60 matrículas, o que torna a comparação da procura
mais simples do que seria em uma situação real. Por fim, o painel mantém
os dados diretamente em seu código. Assim, caso o banco de dados seja
alterado, as informações exibidas precisam ser atualizadas manualmente.

Mesmo com essas limitações, o trabalho demonstra como a organização e a
análise dos dados podem ajudar a transformar registros acadêmicos em
informações úteis. O painel facilita a visualização dos resultados e
oferece uma base para discutir estratégias de captação, retenção,
acompanhamento dos bolsistas e planejamento dos cursos.
