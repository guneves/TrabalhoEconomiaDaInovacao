# Disciplina Aberta

Proposta de um repositório institucional por disciplina para a UFBA. Ele reúne em um só lugar o programa, a bibliografia (com a disponibilidade na biblioteca), quem já lecionou, provas e listas antigas e materiais feitos por alunos.

> Proposta acadêmica de estudantes. Não é um serviço oficial da UFBA.

| | |
| --- | --- |
| Disciplina | ADME99 Economia da Inovação, UFBA, 2026.2 |
| Tema | 2. Contexto da inovação na universidade |
| Entregável | Identificar um problema em uma área administrativa da universidade e propor um MVP para resolvê-lo |
| Equipe | Anderson Reis, Guilherme Ribeiro, Isabela Gonçalves, José Vitor Sena, Pedro Henrique Moreira, Juan Santos |
| Plano completo | [Plano do Trabalho: Repositório de Disciplinas](https://claude.ai/artifact/EzoVADvHbzEUehmwnPN79Z) |

---

## 1. Motivação

Todo estudante já passou por isto: antes de cursar uma disciplina, quer saber qual livro usar, como são as provas e o que revisar antes. A resposta quase nunca está num lugar oficial. Ela está num Drive de veteranos, num grupo de WhatsApp ou na memória de quem já cursou.

Isso tem três consequências:

- **O conhecimento se perde.** A cada troca de professor ou de turma, o que foi produzido some e é feito de novo do zero.
- **A informação é desigual.** Quem tem rede de veteranos chega mais preparado do que quem não tem.
- **A universidade não aprende consigo mesma.** Ela produz conhecimento sobre suas disciplinas todo semestre, mas não guarda esse conhecimento.

## 2. O problema e por que é administrativo

O problema não é "o aluno não acha material". É que **a universidade não guarda o conhecimento que ela mesma produz sobre suas disciplinas**. Isso é gestão do conhecimento institucional, e cada sintoma tem um dono na administração.

| Sintoma | Dono na gestão |
| --- | --- |
| Professor novo assume a disciplina sem o material de quem dava antes | Departamento |
| Programa e plano de ensino ausentes ou fechados na turma virtual | Coordenação de curso / PROGRAD |
| Ninguém tem o histórico de quem lecionou a disciplina e com qual bibliografia | Colegiado |
| A bibliografia não está ligada ao acervo da biblioteca | Biblioteca (SIBI) / coordenação |
| Disciplina oferecida por outra unidade muda sem o curso saber | Coordenação entre unidades |
| O aluno escolhe a turma sem informação | PROGRAD / sistema acadêmico |

**Ligação com o enunciado.** O exemplo dado pelo professor é "criar mecanismos para aprendizagem entre unidades de ensino". A própria ADME99 ilustra isso: ela é oferecida pela Escola de Administração (EADM) para cursos do Instituto de Computação e de Ciência e Tecnologia.

## 3. O que já existe na UFBA

A UFBA já publica parte das informações, mas em sistemas separados. Nenhum deles guarda provas, listas ou materiais de alunos.

| Fonte | O que oferece | O que falta |
| --- | --- | --- |
| SIGAA, consulta pública | Ementa e programa de cada componente | Em parte das disciplinas, o programa não está cadastrado |
| SIGAA, turma virtual | Plano de curso, cronograma, referências | Só quem está matriculado vê |
| Pergamum (SIBI) | Catálogo com a disponibilidade de exemplares | Não está ligado às bibliografias das disciplinas |
| REGPG (Resolução CAE 09/2024) | Distingue o programa da disciplina do plano de ensino-aprendizagem da turma | Não prevê arquivo de avaliações anteriores |
| Monitoria (PROGRAD) | Um projeto de monitoria por disciplina, com relatório | O material produzido não fica acumulado |
| Docsity, Drives, WhatsApp | Provas e resumos de alunos | Informal, comercial ou desigual; some quando a turma se forma |

### O que encontramos no SIGAA (consulta em 06/12/2026)

| Disciplina | Situação |
| --- | --- |
| ADME99 Economia da Inovação | O portal público diz que ela "não possui um programa cadastrado". A ementa tem uma linha. Na turma virtual, as Referências Básicas estão vazias e há 3 artigos complementares, nenhum ligado à biblioteca. É oferecida pela EADM para os cursos de Sistemas de Informação, Ciência da Computação e Ciência e Tecnologia. |
| MATA80 Laboratório de Programação II | Também sem programa cadastrado. |
| MATA02 Cálculo A | Programa completo (2025.2), com 16 referências, todas cadastradas como "Outros" e sem vínculo visível com o acervo. |

**Conclusão:** o problema não é falta de dados, é **fragmentação**. O SIGAA já tem os campos certos, inclusive um campo para indicar que a referência consta na biblioteca. Mas o preenchimento depende de cada departamento, e o plano de cada turma fica fechado na turma virtual.

## 4. Fundamentação teórica

| Conceito | Referência | Aplicação ao caso |
| --- | --- | --- |
| Conhecimento tácito vs. codificado | Polanyi (1966); Nonaka e Takeuchi (1995) | O saber do professor sai com ele. O repositório faz a externalização e a combinação desse saber. |
| Informação como bem não rival | Arrow (1962) | Uma prova serve a infinitos alunos sem custo extra, mas é refeita a cada semestre. |
| Assimetria de informação | Akerlof (1970) | O aluno escolhe turma às cegas. Mais informação significa decisões melhores. |
| Capacidade de absorção | Cohen e Levinthal (1990) | A organização aprende melhor quando o conhecimento acumulado está organizado. |
| Inovação no setor público | Manual de Oslo (OCDE, 2018); Mulgan e Albury (2003) | Inovação organizacional e de processo, incremental e de baixo custo. |
| Gestão de recursos comuns | Ostrom (1990) | O repositório é um bem comum e precisa de regras e incentivos contra o free-riding. |
| MVP e aprendizado validado | Ries (2011) | Mostrar a ideia com o menor produto possível antes de pedir sistema ou verba. |

## 5. Método

O trabalho **não faz pesquisa com alunos, entrevistas nem piloto**. O problema é demonstrado só com bases públicas da UFBA e com a visão de aluno no SIGAA.

1. **SIGAA, consulta pública:** verificar se cada disciplina tem programa, o tamanho da ementa e a bibliografia.
2. **SIGAA, turma virtual:** ver o que o plano de curso mostra e o que fica vazio.
3. **Pergamum:** procurar cada livro da bibliografia e anotar quantos exemplares existem.
4. **Normas:** REGPG e editais de monitoria da PROGRAD.
5. **Benchmarking:** comparar Docsity, Drives e grupos de turma, SIGAA e SIAC. Critérios: tem plano de ensino? Tem histórico de docentes? Cruza com a biblioteca? Tem moderação? Tem dono institucional?

- **Amostra:** 8 a 10 disciplinas dos cursos do grupo, pelo menos 3 delas oferecidas por outra unidade.
- **Produto:** uma tabela com as colunas disciplina × tem programa? × tem bibliografia? × livros no acervo × exemplares. Os percentuais dessa tabela são o dado central da apresentação.

## 6. O MVP: Disciplina Aberta

Um protótipo navegável que mostra como o repositório funcionaria.

**Nada funciona de fato.** Os botões apenas simulam as ações, nenhum dado é enviado, e os conteúdos marcados como "exemplo" são ilustrativos. O protótipo não será divulgado nem testado com usuários.

**Como abrir:** a versão de apresentação é o canvas de design [Disciplina Aberta — design do MVP](https://claude.ai/artifact/EJd2nQKegtcsNEWnyUBJyD), com cinco telas clicáveis (Início, Disciplina, Contribuir, Coordenação e Sobre) ligadas entre si; use o botão Play de cada tela. A versão de reserva, offline, é `mvp/index.html`, que abre em qualquer navegador sem instalação.

| Tela | O que demonstra |
| --- | --- |
| Início | Busca por código ou nome e filtros por unidade e curso. Cada disciplina aparece num cartão com selos como "sem programa no SIGAA". |
| Página da disciplina: Visão geral | Ficha da disciplina (código, carga horária, unidade, cursos atendidos), ementa e situação no SIGAA. |
| Página da disciplina: Bibliografia | Cada livro com seu status no Pergamum: disponível, poucos exemplares ou fora do acervo. |
| Página da disciplina: Docentes | Quem lecionou em cada semestre, com link para o plano de ensino. |
| Página da disciplina: Provas e listas | Avaliações antigas, só as autorizadas, com a fonte indicada. |
| Página da disciplina: Materiais de alunos | Resumos e listas resolvidas, com autor, semestre e selo "moderado". |
| Página da disciplina: Dicas | O que revisar antes, pré-requisitos reais, links úteis. |
| Contribuir | Formulário de envio com declaração de direito de compartilhar. O envio é simulado. |
| Painel da coordenação | Fila de moderação; indicadores (% de disciplinas com programa, % da bibliografia no acervo); lista de compra para a biblioteca. |
| Sobre | Proposta, governança e aviso de que o protótipo não é oficial. |

**Por que Notion ou HTML, e não um sistema:** custo zero e pronto em dias. O objetivo é demonstrar a proposta, não substituir o SIGAA.

**Caminho de evolução:** protótipo → piloto adotado por uma coordenação → integração ao SIGAA (programa e referências) e ao Pergamum (status do acervo).

## 7. Governança e incentivos

Um dono institucional é o que diferencia a proposta de um Drive de turma, que morre em dois semestres.

| Papel | Quem | Responsabilidade |
| --- | --- | --- |
| Dono | Coordenação de curso | Manter a ficha, o histórico e os planos atualizados a cada semestre |
| Moderadores | Monitores (Programa de Monitoria) e/ou diretório acadêmico | Revisar os envios em até 7 dias, checando autoria, direito de uso e qualidade |
| Docentes | Adesão voluntária | Enviar plano de ensino, provas e listas que autorizam publicar |
| Alunos | Toda a comunidade | Enviar resumos e materiais |
| Biblioteca | SIBI | Cruzar a bibliografia com o acervo e usar o resultado para planejar compras |

- **Fluxo de um material:** envio → moderação → publicação com crédito ao autor → revisão semestral.
- **Incentivos:**
  - horas de atividades complementares por contribuição aprovada (depende do colegiado, mas não custa nada);
  - crédito visível ao autor;
  - para o professor, menos retrabalho;
  - para o monitor, o material entra no relatório de atividades.

## 8. Métricas para uma futura implantação

O trabalho não mede resultados. Estas são as métricas que a coordenação usaria se adotasse a proposta.

| Métrica | Meta sugerida |
| --- | --- |
| Disciplinas com programa cadastrado no SIGAA | 100% |
| Livros da bibliografia básica no acervo | 100%, ou lista de compra para os que faltam |
| Disciplinas obrigatórias com página no repositório | 100% em 2 semestres |
| Materiais publicados por disciplina | 3 ou mais por semestre |
| Acessos no período de matrícula | Crescentes a cada semestre |

## 9. Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Direito autoral de provas e listas | Publicar só com autorização; declaração obrigatória no envio |
| Resistência docente ("facilita cola") | Adesão voluntária; as provas já circulam informalmente, e de forma desigual |
| LGPD e exposição de professores | Nenhuma avaliação ou ranking de docente; só dados de ensino |
| Material errado ou de baixa qualidade | Moderação; autor e semestre visíveis; botão "reportar erro" |
| Abandono depois da implantação | Coordenação como dona; revisão semestral; incentivos |
| Sobreposição com o SIGAA | A proposta complementa o SIGAA e, numa fase 2, alimenta os campos dele |

## 10. O que apresentar

São 12 slides, para cerca de 15 minutos.

| # | Slide | O que precisa mostrar |
| --- | --- | --- |
| 1 | Capa | Título e equipe |
| 2 | O problema em uma frase | Print do SIGAA: ADME99 "não possui um programa cadastrado" |
| 3 | Por que é administrativo | Tabela sintoma → dono na gestão |
| 4 | Teoria | Conhecimento tácito, bem não rival, assimetria de informação, inovação no setor público |
| 5 | Evidências: levantamento | Tabela da amostra (SIGAA + Pergamum) com os percentuais |
| 6 | Evidências: benchmarking | O que cada alternativa cobre e o que falta |
| 7 | A solução | Estrutura da página de disciplina |
| 8 | Demonstração | Navegação pelo `mvp/index.html`, com um vídeo de 1 minuto como reserva |
| 9 | Governança e incentivos | Papéis e fluxo de moderação |
| 10 | Métricas | Tabela de metas para uma implantação |
| 11 | Riscos e próximos passos | Piloto pela coordenação e integração ao SIGAA e ao Pergamum |
| 12 | Conclusão | De conhecimento espalhado para conhecimento institucional |

## 11. Divisão de tarefas e cronograma

| Frente | Responsáveis |
| --- | --- |
| Levantamento no SIGAA | Anderson Reis, Isabela Gonçalves |
| Cruzamento com o Pergamum e as normas | José Vitor Sena |
| Benchmarking e fundamentação teórica | Guilherme Ribeiro, Pedro Henrique Moreira |
| Protótipo | Juan Santos |
| Texto final e slides | Todos |

1. **Semana 1:** escolher a amostra; fazer o levantamento no SIGAA; iniciar o benchmarking.
2. **Semana 2:** cruzar com o Pergamum; ler o REGPG e os editais; fechar o benchmarking.
3. **Semana 3:** montar o protótipo; escrever diagnóstico, teoria e método.
4. **Semana 4:** fechar o texto e os slides; ensaiar.

## 12. Estrutura do repositório

```
README.md        este documento: visão geral do trabalho
mvp/index.html   protótipo navegável (não funcional) do Disciplina Aberta
```

## 13. Fontes

- [SIGAA UFBA: consulta pública de componentes curriculares](https://sigaa.ufba.br/sigaa/public/componentes/busca_componentes.jsf) (ADME99, MATA80 e MATA02, consultadas em 06/12/2026)
- SIGAA UFBA: turma virtual da ADME99 em 2026.2, visão do aluno (consultada em 06/12/2026)
- [UFBA SIM: como consultar turmas no portal público do SIGAA](https://ufbasim.ufba.br/alunoa-como-podemos-consultar-turmas-abertas-para-o-semestre-no-portal-p%C3%BAblico-do-sigaa)
- [SIBI: consulta ao acervo (Pergamum)](https://sibi.ufba.br/consulta-ao-acervo-emprestimo-renovacao-devolucao-e-reservas) e [FAQ](https://sibi.ufba.br/faq-page)
- [Resolução CAE 09/2024: REGPG](https://ingresso.ufba.br/sites/ingresso.ufba.br/files/resolucao_09.2024_-_regpg_cae_2024_final.pdf)
- [Edital PROGRAD/UFBA nº 001/2026: Programa de Monitoria](https://prograd.ufba.br/sites/prograd.ufba.br/files/edital_prograd_ufba_no_001_2026_-_programa_de_monitoria_2026.1.pdf)
- [Docsity: provas de Cálculo Numérico da UFBA](https://www.docsity.com/pt/universidade/br/universidade-federal-da-bahia-ufba/provas/calculo-numerico-ufba/)
- Plano completo do trabalho: <https://claude.ai/artifact/EzoVADvHbzEUehmwnPN79Z>

Referências teóricas: Polanyi (1966); Nonaka e Takeuchi (1995); Arrow (1962); Akerlof (1970); Cohen e Levinthal (1990); OCDE, Manual de Oslo (2018); Mulgan e Albury (2003); Ostrom (1990); Ries (2011). Confiram edição e páginas antes de citar.
