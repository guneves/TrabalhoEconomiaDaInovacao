# Metodologia

| Etapa | Estado e aplicação |
| --- | --- |
| Pesquisa desk | Levantamento de 101 componentes em 11/12/2026, cruzando SIGAA, turmas virtuais, AVA, Pergamum, plataformas externas e normas. Os resultados estão no [diagnóstico](diagnostico.md). |
| Definição | O grupo delimitou o problema como gestão do conhecimento entre ofertas. O levantamento mediu falta de publicidade (A1, A2), descontinuidade (A3, A4), desconexão com o acervo (A5) e circulação externa (A7). |
| Ideação e prototipação | O grupo propôs uma ficha pública por disciplina e produziu um HTML navegável com contribuição e curadoria simuladas. |
| Empatia e análise de causa | Ainda não realizada. O [plano de validação](validacao.md) traz o questionário para estudantes, o roteiro de conversas com docentes, biblioteca, NDE e monitores, e os 5 Porquês para examinar por que o programa não é cadastrado. |
| Teste e piloto | Ainda não realizado. O protótipo já simula os sinais que o piloto mediria (pedidos de programa, utilidade da ficha, cobertura por departamento). As metas para continuar estão no [plano de validação](validacao.md). |

O relato sobre os resumos de ADME99 complementa a consulta exploratória de três disciplinas em 06/12. O levantamento documental posterior ampliou a amostra. A demanda e a experiência de uso ainda precisam de validação com participantes.

## Protocolo do levantamento (11/12/2026)

Todas as consultas foram somente de leitura. Não houve inscrição, envio ou alteração de dados em nenhum sistema.

### Amostras

| Amostra | Como foi formada | n |
| --- | --- | --- |
| Conveniência | Os componentes cursados de 2024.1 a 2026.2 por um integrante do grupo, estudante de Ciência da Computação. São 7 departamentos de 5 unidades (IC, IME, Física, FFCH e EADM) | 37 |
| Aleatória | Departamentos com turmas de graduação em 2026.2 no SIGAA, embaralhados com semente fixa (`20261211`, gerador mulberry32 e Fisher-Yates). Foram usados os 16 primeiros departamentos com oferta, com 4 componentes sorteados em cada. Um departamento sem turmas em 2026.2 foi substituído pelo seguinte da ordem sorteada | 64 |

A amostra aleatória parte das turmas ofertadas em 2026.2. Assim, componentes desativados não inflam a contagem de ausências.

### Fontes e indicadores

| Afirmação | Fonte | Procedimento |
| --- | --- | --- |
| A1 | SIGAA, Consultar componente e "Programa atual" | Para cada componente: existe programa? quantas referências? qual o ano/período? qual o tamanho da ementa, dos objetivos e do conteúdo? |
| A2, A3 | SIGAA, turmas virtuais (visão de estudante) | Nas 37 turmas da amostra de conveniência: existe plano de curso? existem tópicos de aula? |
| A3, A4 | AVA/Moodle UFBA | Busca de ambientes pelo código da disciplina (36 disciplinas). Contagem de ambientes, padrões de nome e ambientes sem semestre no nome. Métodos de inscrição em 30 ambientes de 10 disciplinas nos quais o estudante não estava inscrito |
| A5 | SIGAA e Pergamum (módulo Plano de Ensino) | Vínculo "consta na biblioteca" nas referências do SIGAA. No Pergamum, para os 101 códigos: a disciplina está cadastrada no módulo? quantas obras e quantos exemplares estão vinculados? |
| A6 | SIGAA | Unidade ofertante de cada componente da amostra de conveniência |
| A7 | Studocu, Docsity e GitHub | Totais da página da UFBA em cada plataforma; busca de repositórios no GitHub com o código da disciplina e "ufba" |
| Normas | Planalto, UFBA (CAE, PROPLAN, PROGRAD), INEP | Leitura dos dispositivos citados no diagnóstico |

### Controles

- **Dupla conferência das ausências.** Para descartar mensagens antigas na tela, a leitura de "não possui programa" só valia quando a mensagem citava o código consultado. As turmas virtuais serviram de segunda fonte para os componentes sem programa público. Três componentes sorteados ao final (MEVA68, MATA51 e MATA52) foram reconsultados no portal público, sem login, e confirmaram o registro.
- **Pergamum.** Cada consulta usou uma sessão nova da API do catálogo, porque uma mesma sessão reaproveita o resultado anterior. Os casos positivos trouxeram obras coerentes com a disciplina (por exemplo, "Cálculo: funções de uma variável" em MATA02 e "Arquitetura de computadores" em MATA48). Uma consulta a código inexistente serviu de controle negativo.
- **Estado do formulário.** Antes de cada busca no SIGAA, todos os filtros eram desmarcados, para que um filtro de unidade herdado não produzisse falsos "não encontrado".
- **Plataformas externas.** Os números do Studocu e do Docsity foram lidos diretamente nas páginas, não em trechos de buscador.

### Privacidade

O arquivo [`dados/levantamento.csv`](dados/levantamento.csv) contém apenas indicadores (tem ou não tem, contagens). Ele não traz matrícula, notas, nomes de docentes, nem conteúdo de turmas virtuais ou do AVA, que são de acesso restrito. O período das turmas virtuais aparece só como "antes de 2025.2" ou "2025.2 em diante".

## Limites

- A amostra de conveniência vem de um único percurso de Ciência da Computação. Ela sustenta A2, A3 e A6 para esse percurso, sem generalização para a UFBA. A amostra aleatória (n = 64) sustenta A1 e A5 em escala maior, mas não é estratificada por unidade.
- A3 não inclui a contagem de docentes distintos por componente.
- A5 não conferiu título a título as referências do SIGAA no catálogo geral do Pergamum, porque a interface não permitiu consulta automatizada confiável.
- A7 mede o material disponível, não o uso. Não houve entrevistas, questionários nem testes com usuários. A demanda e a adesão continuam sendo hipóteses.
- Os dados retratam 11/12/2026. O SIGAA foi implantado na graduação recentemente, e a cobertura dos programas pode melhorar com o tempo.
