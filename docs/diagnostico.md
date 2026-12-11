# Diagnóstico

O gargalo administrativo está na gestão do conhecimento entre ofertas. O programa da disciplina, a bibliografia e o plano da turma existem, mas ficam em sistemas que não se comunicam. Parte só aparece para quem já está matriculado, e quase nada se mantém de um semestre para o outro.

Este diagnóstico se apoia em um levantamento feito em **11/12/2026** com **101 componentes curriculares**: 64 sorteados em 16 departamentos com turmas em 2026.2 e 37 do percurso de um estudante de Ciência da Computação, ofertados por 7 departamentos. O protocolo está na [metodologia](metodologia.md) e os dados, um componente por linha, estão em [`dados/levantamento.csv`](dados/levantamento.csv).

As quatro dimensões do gargalo são a dependência de iniciativas individuais para disponibilizar materiais, as restrições ligadas à matrícula e às permissões das turmas, a fragmentação entre sistemas, grupos e arquivos pessoais e a descontinuidade das contribuições entre semestres.

## Evidência exploratória de 06/12/2026

### Resumos de Economia da Inovação

Em 2026.2, o professor de ADME99 disponibilizou diversos materiais e um plano de curso. A consulta ao portal público registrou ausência de programa cadastrado. O programa é o registro do componente curricular, enquanto o plano de curso se refere a uma oferta da disciplina.

Estudantes produziram resumos para a prova e compartilharam os materiais no grupo da turma. Segundo relato de um integrante, esse grupo é apagado e recriado a cada semestre. Os resumos podem, portanto, ficar indisponíveis para a próxima turma pelo canal original. O caso ilustra uma oportunidade de preservar a produção discente mesmo quando o professor disponibiliza materiais regularmente. É um relato pontual, sem medição de perda ou de demanda.

| Disciplina | Situação |
| --- | --- |
| ADME99 Economia da Inovação | O portal público diz que ela "não possui um programa cadastrado". A ementa tem uma linha. Na turma virtual, as Referências Básicas estão vazias e há 3 artigos complementares, nenhum ligado à biblioteca. É oferecida pela EADM para os cursos de Sistemas de Informação, Ciência da Computação e Ciência e Tecnologia. |
| MATA80 Laboratório de Programação II | Também sem programa cadastrado. |
| MATA02 Cálculo A | Programa completo (2025.2), com 16 referências, todas cadastradas como "Outros" e sem vínculo visível com o acervo. |

O levantamento de 11/12 ampliou esse recorte inicial.

## Resumo dos achados

| # | Afirmação | Indicador | Resultado |
| --- | --- | --- | --- |
| A1 | O programa e a bibliografia não são públicos de forma consistente | Componentes com programa no portal público do SIGAA | **43 de 101 (43%)**. Apenas **12 de 101 (12%)** têm ao menos uma referência bibliográfica |
| A2 | O plano da turma fica fechado para quem não está matriculado | Turmas virtuais com plano de curso, entre as que têm plano, sem programa público | **16 de 17 (94%)** |
| A3 | Não há continuidade entre ofertas | Turmas anteriores a 2025.2 com plano ou tópicos na turma virtual | **0 de 18**. As 19 turmas de 2025.2 em diante têm plano em 17 casos (89%) |
| A4 | O Moodle não resolve a consulta antes da matrícula | Ambientes do AVA para 36 disciplinas; ambientes que aceitam visitante | **428 ambientes**, uma média de 12 por disciplina. Visitante aceito em **0 de 30** |
| A5 | A bibliografia não está ligada ao acervo | Referências do SIGAA com vínculo ao acervo; disciplinas com Plano de Ensino no Pergamum | **0** referências com vínculo. Plano no Pergamum em **6 de 101 (6%)**, sendo **0 de 64** na amostra aleatória |
| A6 | A aprendizagem acontece entre unidades | Componentes cursados em Ciência da Computação ofertados fora do IC | **11 de 37 (30%)**, distribuídos em 4 unidades |
| A7 | O material já circula fora dos canais da UFBA | Documentos da UFBA em plataformas comerciais; repositórios no GitHub | **8.360** documentos no Studocu e **2.481** no Docsity. **369** repositórios no GitHub, em 35 das 36 disciplinas |

Conclusão: quem quer conhecer uma disciplina antes de se matricular encontra o programa em menos da metade dos casos e a bibliografia em cerca de um em cada dez. Somando SIGAA e Pergamum, **86 de 101 componentes (85%)** não têm bibliografia publicamente consultável em nenhum dos dois sistemas. O plano detalhado existe na maioria das turmas recentes, mas fica atrás do login do matriculado e não passa para a oferta seguinte.

## A1. Programa e bibliografia no portal público do SIGAA

| Amostra | Com programa | Com ao menos 1 referência |
| --- | --- | --- |
| Conveniência: componentes de Ciência da Computação (37) | 6 (16%) | 6 (16%) |
| Aleatória: 16 departamentos com turmas em 2026.2, 4 componentes cada (64) | 37 (58%) | 6 (9%) |
| **Total (101)** | **43 (43%)** | **12 (12%)** |

- Nenhum dos 26 componentes do IC da amostra de conveniência tem programa cadastrado. Os 6 programas encontrados são de Matemática e Estatística (IME) e de Sociologia (FFCH).
- Na amostra aleatória, 31 dos 37 programas (84%) não trazem nenhuma referência. Em 12 dos 16 departamentos sorteados, nenhum componente tem referência.
- A situação varia muito entre departamentos. Saúde da Família (FMB), Fonoaudiologia, Biointeração (ICS), Odontologia Social e Pediátrica, Economia e Análises Bromatológicas tiveram programa em 4 de 4 componentes. Química Orgânica, Medicina Veterinária Preventiva e Análises Clínicas tiveram em 0 de 4. A cobertura depende de cada departamento, e não existe uma regra que valha para todos.
- Todos os programas cadastrados são de 2025.1 em diante. O portal não exibe versões anteriores.

**Dado contrário.** Na amostra aleatória, mais da metade dos componentes (58%) tem programa. A falta de programa é mais grave no IC do que na média da universidade. O problema geral é a **bibliografia**: só 9% dos componentes da amostra aleatória a exibem.

## A2. O plano existe, mas só para o matriculado

Foram abertas, com login de estudante, as 37 turmas virtuais da amostra de conveniência.

- Nas turmas de 2025.2 em diante, **17 de 19** têm plano de curso (metodologia, cronograma, avaliação).
- Desses 17 planos, **16 pertencem a componentes sem programa público**. O documento que responderia "como é essa disciplina?" já existe, só que fica fechado para quem ainda não se matriculou.
- O REGPG/UFBA (art. 130) define que o plano de ensino é aprovado pelo departamento e que os critérios de avaliação devem ser divulgados aos estudantes até a segunda semana letiva. Isso acontece depois da matrícula.

## A3. Continuidade entre ofertas

- **Nenhuma das 18 turmas anteriores a 2025.2** tem plano de curso ou tópico de aula na turma virtual. O corte coincide com a implantação do SIGAA na graduação, que substituiu o SIAC a partir de 2025.2 ([A Tarde](https://atarde.com.br/salvador/estudantes-relatam-colapso-em-sistema-de-matriculas-da-ufba-1386755)). O que foi produzido antes da migração não está no sistema atual.
- No AVA, cada oferta é um ambiente separado: 428 ambientes para 36 disciplinas. MATA01 tem 72 ambientes, MATA02 tem 56 e MATA07 tem 51. Em 34 das 36 disciplinas convivem dois ou mais padrões de nome, e **42%** dos ambientes não indicam o semestre no nome. Quem procura o material de uma oferta anterior precisa adivinhar qual ambiente abrir, e depois depende de uma chave de inscrição (A4).

**Limite.** Não contamos quantos docentes diferentes ministraram cada componente. A falta de plano antes de 2025.2 indica perda de registro na migração, mas não prova que o material deixou de existir: ele pode estar no AVA, em drives ou com os docentes.

## A4. O Moodle (AVA) não cobre a consulta antes da matrícula

- Em 30 ambientes de 10 disciplinas nos quais o estudante não estava inscrito, **29 exigiam chave de inscrição** e 1 bloqueava a inscrição. **Nenhum aceitava visitante.**
- O estudante da amostra tinha acesso a apenas 3 ambientes, todos de 2026.2, e a nenhum ambiente de semestres anteriores.
- O Moodle permite acesso de visitante e colaboração quando o ambiente é configurado para isso. A questão é o uso: na prática, cada ambiente pertence a uma turma, é fechado e não é organizado por disciplina.

## A5. Bibliografia e acervo

- **SIGAA:** nenhuma das referências dos 12 programas com bibliografia tem vínculo com o acervo (a coluna "consta na biblioteca" está sempre vazia). As 16 referências de MATA02 estão cadastradas como "Outros".
- **Pergamum:** o catálogo da UFBA tem um módulo **Plano de Ensino** que liga disciplinas a obras do acervo ([pergamum.bib.ufba.br](https://pergamum.bib.ufba.br/plano_ensino)). Só **6 dos 101** componentes têm bibliografia nesse módulo (MATA01, MATA02, MATA07, MATA37, MATA40 e MATA48), todos da amostra de Computação. Na amostra aleatória são **0 de 64**, e 61 desses componentes nem constam na lista de disciplinas do módulo.
- Os dois sistemas não conversam. MATA37, MATA40 e MATA48 têm bibliografia no Pergamum e não têm programa no SIGAA. MATA02 tem 16 referências no SIGAA e 32 obras no Pergamum, e as duas listas são diferentes.
- Nas 121 obras dos 6 planos do Pergamum, todas têm ao menos um exemplar, mas **33 (27%) têm até 2 exemplares** no sistema inteiro.

**Dado contrário.** A integração entre disciplina e acervo já existe como funcionalidade do Pergamum na UFBA. A proposta, então, não é criar esse vínculo do zero: é **reutilizar o Plano de Ensino do Pergamum** e mostrá-lo junto do programa e do histórico da disciplina.

**Limite.** Não foi possível conferir, título a título, as referências do SIGAA no catálogo geral do Pergamum, porque a interface não permite consulta automatizada confiável.

## A6. Aprendizagem entre unidades

Dos 37 componentes cursados no percurso de Ciência da Computação, **11 (30%)** são ofertados fora do IC: 7 pelo IME, 2 pela Física, 1 pela FFCH e 1 pela EADM. É justamente nesses componentes de outras unidades que o estudante tem menos acesso informal a veteranos e docentes. ADME99, por exemplo, é ofertada pela EADM para Sistemas de Informação, Ciência da Computação e Ciência e Tecnologia.

**Limite.** O resultado vem de um único percurso curricular (n = 37), abaixo da meta de 40. Ele não deve ser generalizado para outros cursos.

## A7. Circulação fora dos canais da UFBA

| Fonte (consultada em 11/12/2026) | O que mostra |
| --- | --- |
| [Studocu, página da UFBA](https://www.studocu.com/pt-br/institution/universidade-federal-da-bahia/1452) | 8.360 documentos em 759 disciplinas (1.997 anotações de aula e 1.707 resumos). A página declara não ser afiliada à UFBA. O acesso completo exige conta ou assinatura |
| [Docsity, página da UFBA](https://www.docsity.com/pt/universidade/br/universidade-federal-da-bahia-ufba/) | 2.481 documentos. O download exige pontos ou assinatura |
| GitHub (busca pelo código da disciplina com "ufba") | 369 repositórios para 36 disciplinas. Os maiores números são MATA62 (48), MATA60 (33), MATA61 (33) e MATA55 (29) |

Estudantes já produzem e compartilham material em grande volume, mas isso acontece fora da UFBA, com paywall e sem curadoria nem autorização dos autores.

**Limite.** Número de documentos mede oferta, não demanda. A busca no GitHub conta repositórios que mencionam o código, e alguns podem ser homônimos ou irrelevantes.

## Normas que tornam o problema institucional

| Norma | O que exige | Relação com os achados |
| --- | --- | --- |
| [LDB, art. 47, § 1º](https://www.planalto.gov.br/ccivil_03/leis/l9394.htm) (red. [Lei 13.168/2015](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/Lei/L13168.htm)) | Informar aos interessados, **antes de cada período letivo**, os programas dos componentes curriculares, requisitos, qualificação dos professores, recursos disponíveis e critérios de avaliação, em página específica na internet | A1 e A2: o programa falta em 57% da amostra, e os critérios de avaliação só aparecem para o matriculado |
| [Res. CAE 03/2019](https://www.ufba.br/sites/portal.ufba.br/files/resolucoes/resoluo_03.2019_-_controle_de_alteraes_04.2020_0.pdf) e [REGPG/UFBA (2024)](https://www.ufba.br/sites/portal.ufba.br/files/regpg_cae_2024_final_0.pdf) | O programa inclui ementa, objetivos, conteúdo e bibliografia básica e complementar, e é aprovado pelo departamento | O documento já é obrigatório. A proposta publica e conecta o que já deveria existir |
| [PDI UFBA 2025–2034](https://proplan.ufba.br/sites/proplan.ufba.br/files/pdi-ufba_2025-2034_versao_conselho_1.pdf) | D3: recursos educacionais abertos. D6: bibliotecas como espaço de aprendizagem. D33: gestão da informação, transparência e acessibilidade dos dados | Alinhamento estratégico da proposta |
| Instrumento de avaliação de cursos INEP (2017), indicadores 3.6 e 3.7 | Bibliografia básica e complementar por unidade curricular, tombada e informatizada, com relatório de adequação do NDE | A5: a ligação entre bibliografia e acervo é verificada na avaliação externa |

O portal de dados abertos da UFBA ([dados.ufba.br](https://dados.ufba.br)) tinha 14 conjuntos de dados em 11/12/2026. Nenhum tratava de componentes curriculares, programas ou bibliografias.

## Alternativas

| Alternativa | O que os dados mostram | Implicação |
| --- | --- | --- |
| SIGAA, portal público | Tem o lugar certo para o programa, mas ele falta em 57% dos casos e a bibliografia em 88% | A ficha usa o programa do SIGAA quando ele existe e mostra quando ele falta |
| SIGAA, turma virtual | Tem o plano detalhado em 89% das turmas recentes, mas só para o matriculado e sem histórico anterior a 2025.2 | A ficha publica o plano com autorização do docente e preserva o histórico de semestres |
| Moodle (AVA) | 428 ambientes separados por turma, nenhum aceitando visitante | Pode melhorar com configuração; a ficha organiza por disciplina, não por turma |
| Pergamum, Plano de Ensino | Já liga disciplina ao acervo, mas cobre 6% da amostra e não aparece no SIGAA | A ficha reutiliza esse vínculo e induz a sua atualização |
| Studocu, Docsity, GitHub, drives | Grande volume de material, sem curadoria, sem autorização e muitas vezes pago | Mostra a demanda; a ficha oferece um canal gratuito, com autoria e autorização |

## Fontes

- [SIGAA UFBA: consulta pública de componentes curriculares](https://sigaa.ufba.br/sigaa/public/componentes/busca_componentes.jsf) (101 componentes, 11/12/2026)
- SIGAA UFBA: turmas virtuais em visão de estudante (37 turmas de 2024.1 a 2026.2, 11/12/2026)
- [AVA/Moodle UFBA](https://ava.ufba.br) (busca de ambientes e métodos de inscrição, 11/12/2026)
- [Pergamum UFBA: Plano de Ensino](https://pergamum.bib.ufba.br/plano_ensino) e [SIBI: consulta ao acervo](https://sibi.ufba.br/consulta-ao-acervo-emprestimo-renovacao-devolucao-e-reservas) (11/12/2026)
- [UFBA SIM: como consultar turmas no portal público do SIGAA](https://ufbasim.ufba.br/alunoa-como-podemos-consultar-turmas-abertas-para-o-semestre-no-portal-p%C3%BAblico-do-sigaa)
- [Edital PROGRAD/UFBA nº 001/2026: Programa de Monitoria](https://prograd.ufba.br/sites/prograd.ufba.br/files/edital_prograd_ufba_no_001_2026_-_programa_de_monitoria_2026.1.pdf)
- [A Tarde: estudantes relatam colapso no sistema de matrículas da UFBA](https://atarde.com.br/salvador/estudantes-relatam-colapso-em-sistema-de-matriculas-da-ufba-1386755)
- Plano inicial do trabalho (registro histórico): <https://claude.ai/artifact/EzoVADvHbzEUehmwnPN79Z>
