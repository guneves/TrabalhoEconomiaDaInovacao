# Validação da demanda e da adesão

O [levantamento](diagnostico.md) mede a **oferta** de informação: o que falta publicar e onde está cada peça. Ele não mede a **demanda**: se estudantes e docentes sentem essa falta e se usariam a ficha. Este documento transforma esse ponto fraco num plano de teste com critérios de decisão definidos antes da coleta.

## O que já sugere demanda (indícios, não prova)

| Indício | Dado | Por que não basta |
| --- | --- | --- |
| Material produzido por estudantes fora da UFBA | 8.360 documentos da UFBA no Studocu, em 759 disciplinas; 2.481 no Docsity | Mede o que foi enviado, não quantas pessoas consultam |
| Repositórios no GitHub | 369 repositórios para 36 disciplinas | Concentrados em disciplinas de programação |
| Fragmentação do AVA | Até 72 ambientes por disciplina (MATA01) | Mostra o custo de achar o material, não a vontade de achar |
| Obrigação legal | LDB, art. 47, § 1º | Cria demanda institucional, não demanda dos estudantes |

## Hipóteses a testar

| # | Hipótese | Evidência que a confirma | Evidência que a derruba |
| --- | --- | --- | --- |
| H1 | Estudantes procuram informação sobre a disciplina antes da matrícula e não a encontram em canais oficiais | Maioria relata buscar e recorrer a veteranos, grupos ou sites externos | Maioria diz não buscar, ou diz achar tudo no SIGAA |
| H2 | A falta de informação pesa mais para quem não tem contatos (primeira geração, ingressantes, disciplinas de outra unidade) | Diferença entre esses grupos e os demais | Nenhuma diferença |
| H3 | Docentes autorizariam publicar o plano e provas já aplicadas se houver crédito e possibilidade de retirada | Ao menos 1 em cada 3 docentes consultados aceita um piloto | Recusa generalizada |
| H4 | Alguém aceita manter a ficha (monitor, coordenação ou biblioteca) | Uma instância aceita o piloto de um semestre | Nenhuma aceita |

## Instrumento 1: questionário para estudantes (5 minutos)

Anônimo, sem coleta de nome, matrícula ou e-mail. Divulgação por centros acadêmicos e monitores.

1. Curso e semestre de ingresso (faixas).
2. Você é a primeira pessoa da família a cursar uma graduação? (sim / não / prefiro não dizer)
3. Antes de se matricular numa disciplina, você procura saber como ela é? (sempre / às vezes / nunca)
4. Onde procura? (marque todas: SIGAA, AVA, veteranos, grupos de mensagem, drives, Studocu ou Docsity, páginas de professores, não procuro)
5. Encontrou o programa ou a bibliografia da última disciplina que cursou antes de se matricular? (sim / não / não procurei)
6. Já precisou de prova ou lista antiga e não conseguiu? (sim / não)
7. Já pagou ou se cadastrou num site para baixar material de disciplina da UFBA? (sim / não)
8. Numa escala de 1 a 5, quanto uma ficha pública por disciplina, com programa, planos anteriores e bibliografia com exemplares, ajudaria você?
9. Você enviaria um resumo seu, com seu nome como autor, para essa ficha? (sim / talvez / não)

**Leitura dos resultados.** H1 se sustenta se mais da metade responder "sempre" ou "às vezes" na questão 3 e citar uma fonte não oficial na questão 4. H2 se sustenta se a taxa de "não encontrei" na questão 5 for maior entre quem marcou "sim" na questão 2.

## Instrumento 2: conversas curtas (10 a 15 minutos)

| Público | Perguntas |
| --- | --- |
| Docentes (3 a 5, de unidades diferentes) | Por que o programa não está no SIGAA? O que impede publicar o plano antes da matrícula? Autorizaria publicar provas já aplicadas? Com quais condições? |
| Bibliotecário do SIBI (1) | Quem alimenta o módulo Plano de Ensino do Pergamum? Por que cobre poucas disciplinas? A biblioteca receberia pedidos de vínculo vindos da ficha? |
| Coordenação de colegiado ou NDE (1) | Como o curso produz hoje o relatório de adequação bibliográfica exigido pelo INEP (indicadores 3.6 e 3.7)? Um painel de cobertura ajudaria? |
| Monitores (2 a 3) | Quanto tempo por semana dedicariam à curadoria? O que precisaria contar como atividade de monitoria? |

Usar os 5 Porquês na pergunta "por que o programa não está no SIGAA?" para separar causa técnica (migração, permissão), de processo (quem cadastra) e de incentivo (ninguém cobra).

## Instrumento 3: sinais dentro do protótipo

O [protótipo](../mvp/index.html) já simula a coleta. Num piloto, ela seria real e anônima:

- **"Pedir o programa ao departamento"** e **"Pedir à biblioteca o vínculo da bibliografia"**: contam pedidos por disciplina. Medem demanda por informação que falta e criam pressão para preenchê-la.
- **"Esta ficha respondeu o que você precisava saber antes da matrícula?"**: mede utilidade por disciplina.
- **Painel de cobertura**: acompanha, semestre a semestre, se a publicação de programas e bibliografias melhora.

## Piloto e critérios de decisão

**Escopo sugerido:** um semestre, de 6 a 10 disciplinas do IC e do IME. O IC tem a pior cobertura (nenhum programa em 26 componentes). O IME atende vários cursos, o que testa o uso entre unidades.

| Medida | Meta para continuar | Se ficar abaixo |
| --- | --- | --- |
| Fichas com programa e plano publicados | 80% das disciplinas do piloto | Rever o fluxo com os departamentos antes de ampliar |
| Respostas "sim" à pergunta de utilidade | 60% das respostas | Rever o conteúdo da ficha |
| Visitas no período de matrícula | Pelo menos uma por vaga ofertada nas disciplinas do piloto | Rever a divulgação |
| Tempo de curadoria | Até 2 horas por semana por monitor | Reduzir o escopo de materiais voluntários |
| Retiradas por problema de autorização | Nenhuma | Endurecer o termo de autorização |

As metas são pontos de partida para discussão, não valores derivados de dados. Se o piloto não atingir as metas, o diagnóstico continua útil para propor uma configuração aberta por disciplina no próprio Moodle e a atualização do Plano de Ensino do Pergamum.

## Ética e privacidade

- O questionário é anônimo e não pede dados que identifiquem a pessoa.
- Uma pesquisa para publicação acadêmica passaria antes pelo Comitê de Ética em Pesquisa. A consulta feita só para a disciplina segue o mínimo necessário (LGPD, art. 6º, III).
