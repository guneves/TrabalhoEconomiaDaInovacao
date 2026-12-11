# Disciplina Aberta

**Grupo 2 · ADME99 Economia da Inovação · Universidade Federal da Bahia (UFBA) · 2026.2**

Tema: contexto da inovação na universidade. Apresentação em **14/12/2026**, com duração máxima de 30 minutos.

**Integrantes:** Anderson Reis, Guilherme Ribeiro, Isabela Gonçalves, José Vitor Sena, Pedro Henrique Moreira e Ruan Santos.

## Problema e objetivo

Onde encontrar materiais de uma disciplina antes da matrícula ou depois do semestre? Planos, provas autorizadas, listas e resumos podem estar distribuídos entre sistemas institucionais, ambientes de ensino, drives, grupos de mensagens e arquivos pessoais. A troca de turma ou docente pode dificultar o acesso. A dependência de veteranos, o acesso desigual, o retrabalho docente e as dificuldades de aprendizagem entre unidades são hipóteses a investigar.

Em ADME99, o professor disponibilizou materiais e plano de curso. Os resumos de estudantes circularam no grupo da turma, cujo acesso pode se perder entre semestres, conforme relato registrado no [diagnóstico](docs/diagnostico.md).

O gargalo administrativo envolve organizar, preservar e dar acesso ao conhecimento produzido ao longo das ofertas. As peças já existem, mas estão separadas: o programa no SIGAA, o plano na turma virtual (fechado), a bibliografia no Pergamum e os materiais no AVA. O grupo propõe um repositório aberto, gratuito, colaborativo e permanente, organizado **por disciplina**. Uma ficha reuniria ementa, planos, bibliografias, histórico de ofertas e docentes e materiais autorizados de estudantes e professores. O objetivo é democratizar a consulta antes, durante e depois da matrícula e facilitar o reaproveitamento entre semestres e unidades.

## O que os dados mostram

Em 11/12/2026, o grupo levantou 101 componentes curriculares: 64 sorteados em 16 departamentos e 37 de um percurso de Ciência da Computação. Só **43%** têm programa no portal público do SIGAA, e só **12%** exibem bibliografia. Na turma virtual, **16 de 17** planos de curso pertencem a componentes sem programa público, ou seja, o plano existe mas só o matriculado o vê. Nenhuma das 18 turmas anteriores a 2025.2 guarda plano. O AVA tem **428 ambientes** para 36 disciplinas, e nenhum aceita visitante. O módulo Plano de Ensino do Pergamum cobre **6%** dos componentes. Enquanto isso, o Studocu reúne **8.360** documentos da UFBA fora da universidade. Detalhes, limites e fontes estão no [diagnóstico](docs/diagnostico.md), e os dados em [docs/dados/levantamento.csv](docs/dados/levantamento.csv).

O desenvolvimento open source e a curadoria comunitária voluntária dão autonomia ao acervo.

## Entrega acadêmica

Em 09/12/2026, o professor confirmou por e-mail que um protótipo navegável atende ao trabalho de mapeamento de gargalos e soluções. A apresentação deve explicar o valor agregado frente ao Moodle e discutir por que a comunidade aderiria a uma ferramenta adicional.

A ficha pública por disciplina reúne materiais autorizados de várias ofertas, inclusive para quem ainda não se matriculou. O Moodle pode oferecer acesso público e colaboração conforme a configuração. O valor a demonstrar está na consulta contínua, na organização por disciplina e na curadoria. A adesão é uma hipótese, com teste definido no [plano de validação](docs/validacao.md). Os achados poderão informar melhorias no uso do Moodle mesmo se a plataforma independente não for validada.

Estudantes e docentes com vínculo verificado poderiam contribuir. A coordenação poderia apoiar a curadoria mediante acordo. O compartilhamento entre unidades é um benefício esperado. Trata-se de uma proposta estudantil, sem caráter oficial da UFBA.

Os números de cobertura e a situação de ADME99, MATA02, MATA80 e MATA48 vêm do levantamento. Planos, materiais, pedidos e decisões são demonstrativos. A entrega dispensa backend, banco, autenticação, armazenamento, uploads reais e integrações. Gestão administrativa, compras, notas, frequência, matrícula, avaliação docente e fóruns complexos estão fora do escopo.

## Como abrir

Abra [mvp/index.html](mvp/index.html) diretamente no navegador. O arquivo reúne HTML, CSS e JavaScript e funciona sem instalação ou serviços externos. Comece por **Cobertura**, que mostra os números reais do levantamento por departamento. Depois busque MATA48, MATA02 ou ADME99 para ver onde está hoje cada informação da disciplina e como a ficha a reúne.

Na entrega acadêmica, a contribuição pública dispensa login. O envio fica pendente até a moderação. Em **Acesso restrito**, entre com o perfil demonstrativo para publicar, rejeitar ou retirar um material. Os efeitos duram até recarregar a página. Essa simplificação permite demonstrar o processo sem coletar credenciais ou documentos reais.

## Documentação

- [Diagnóstico](docs/diagnostico.md) — levantamento de 101 componentes (SIGAA, AVA, Pergamum, plataformas externas), normas, alternativas e limites.
- [Fundamentação teórica](docs/fundamentacao-teorica.md) — conceitos de Economia da Inovação e materiais da disciplina.
- [Metodologia](docs/metodologia.md) — amostras, protocolo do levantamento, controles e próximos passos de validação.
- [Proposta](docs/proposta.md) — Moodle, adesão, governança, riscos e medidas futuras.
- [Protótipo](docs/prototipo.md) — o que é real e o que é exemplo, painel de cobertura, sinais de demanda e roteiro de demonstração.
- [Validação](docs/validacao.md) — hipóteses de demanda e adesão, questionário, conversas, piloto e critérios de decisão.
- [Apresentação](docs/apresentacao.md) — narrativa, ensaio e registro do planejamento original.
