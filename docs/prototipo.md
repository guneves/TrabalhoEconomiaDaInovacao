# Protótipo navegável

Abra [o arquivo HTML](../mvp/index.html) diretamente no navegador. HTML, CSS, fontes de sistema e JavaScript local dispensam rede, servidor e instalação.

## O que é real e o que é exemplo

| Real (levantamento de 11/12/2026) | Exemplo |
| --- | --- |
| Situação do programa no SIGAA para ADME99, MATA02, MATA80 e MATA48 | Planos das ofertas, nomes "Docente A" e "Estudante 1" |
| Referências de MATA02 no SIGAA e totais do Plano de Ensino do Pergamum (obras, exemplares, obras com até 2 exemplares) | Materiais, provas e dicas |
| Número de ambientes do AVA de cada disciplina | Pedidos, respostas "a ficha ajudou?" e decisões de curadoria |
| Todos os números do painel **Cobertura** | Disciplinas EXM110, EXM220 e EXM330, marcadas como exemplo |

## Consulta

O catálogo permite pesquisar por nome ou código e combinar filtros de curso e unidade. Cada ficha tem quatro abas:

- **Visão geral:** ementa e a tabela "Onde está cada informação hoje", que mostra para a disciplina a situação do programa no SIGAA, do plano na turma virtual, da bibliografia no Pergamum e dos ambientes no AVA.
- **Bibliografia:** obras com a origem (SIGAA ou Pergamum) e os exemplares. Obras com até 2 exemplares aparecem em vermelho, porque são o dado que o NDE precisa no relatório de adequação bibliográfica.
- **Ofertas e planos:** um plano por semestre, que continua consultável depois que a turma acaba.
- **Materiais:** itens publicados com autoria e semestre.

## Sinais de demanda

Quando o componente não tem programa público, a ficha mostra o aviso e o botão **Pedir o programa ao departamento**. Quando não há bibliografia no acervo, a aba Bibliografia oferece **Pedir à biblioteca o vínculo da bibliografia**. No fim de cada ficha, a pergunta **Esta ficha respondeu o que você precisava saber antes da matrícula?** registra sim ou não. Os sinais aparecem no painel Cobertura. Num piloto, eles mediriam a demanda que o levantamento não mediu (ver [validação](validacao.md)).

## Painel de cobertura

**Cobertura** mostra os números do levantamento: os quatro indicadores principais e, por departamento, quantos componentes têm programa e bibliografia, na amostra aleatória e no percurso de Computação. O painel responde à objeção "basta os departamentos preencherem o SIGAA": ele torna visível quem não preencheu, o que hoje ninguém vê.

## Contribuição e curadoria

Nesta entrega acadêmica, qualquer visitante pode preencher o formulário sem login. Título, disciplina, categoria, semestre, descrição, autoria e declaração de autorização identificam a contribuição. O envio entra na fila e só aparece na ficha após aprovação.

**Acesso restrito** abre o login demonstrativo, sem credenciais. Na fila, o moderador abre a prévia, consulta a autoria e a declaração de permissão e escolhe publicar ou rejeitar. Pode consultar os estados anteriores e retirar um item publicado. O estado se perde ao recarregar o arquivo.

## Demonstração em cinco minutos

1. **O problema (1 min).** Abrir **Cobertura** e mostrar 43% com programa, 12% com bibliografia e a variação entre departamentos.
2. **A ficha (1 min).** Buscar MATA48. Mostrar que não há programa no SIGAA, mas o Pergamum tem 11 obras: a informação existe, só que em outro sistema. Clicar em **Pedir o programa ao departamento**.
3. **A bibliografia (1 min).** Abrir MATA02, aba Bibliografia: as referências do SIGAA sem vínculo com o acervo, ao lado das obras do Pergamum com os exemplares.
4. **Contribuição (1 min).** Em ADME99, **Materiais** e depois **Contribuir nesta disciplina**. Enviar um resumo fictício com autoria e autorização.
5. **Curadoria e sinais (1 min).** Abrir **Acesso restrito**, publicar o item e voltar à ficha. Terminar em **Cobertura**, onde aparecem o pedido e as respostas da sessão.
