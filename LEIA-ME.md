# Diário de Classe – 6º ao 9º ano (SEMED Viseu/PA)

Endereço: https://semedviseu-ai.github.io/diario-69/  (ou pela página única: https://semedviseu-ai.github.io/)

- **Um código por turma e componente curricular** (69-XXXXXX, aba DIARIO_69 da central). O professor junta os seus códigos no mesmo aparelho e troca de turma em "Minhas turmas".
- **Chamada** com C, F e FJ (FJ conta como presença) e **C.H em horas-aula** (45 min): um dia com C.H 2 vale 2 presenças ou 2 faltas. No monitoramento, a frequência do estudante é a soma das horas-aula de todos os componentes.
- **Registro de atividades** por dia.
- **Notas** por bimestre: atividades de classe, extraclasse, variadas e outros — cada uma de 0 a 10, a soma (resultado acumulado) até 10.
- **1ª e 2ª recuperação**: chamada das aulas de recuperação e nota (média geral), que entra no lugar da menor nota do semestre se for maior. Liberadas para todos.
- **Ocorrências** da turma, com data.
- **Mapa final**: média anual = (1ª×2 + 2ª×3 + 3ª×2 + 4ª×3) ÷ 10.
- **Impressão** no modelo oficial do 6º ao 9º: capa, hino, relação dos estudantes, e por mês a frequência e a folha de registro com a avaliação do bimestre que termina no mês, recuperações, mapa final, ocorrências e orientações sobre avaliação.
- Vale o lançamento do gestor no monitoramento (o app só avisa).

Versões
- 1.0.0: primeira versão.
- 1.1.0: brasão da capa em vetor (nítido); uma marcação por hora-aula (ex.: FCC = faltou à 1ª e compareceu à 2ª e 3ª); campo "Avaliação" com o bimestre.
- 1.2.0: na folha de frequência, presenças e faltas acumuladas do bimestre do mês pelas datas do bimestre; notas do bimestre em todas as folhas do bimestre; quadro "Frequência por bimestre" na tela Frequência.
- 1.2.1: folha de frequência impressa sem a linha C.H (a quantidade de letras já indica as horas-aula do dia).
- 1.2.2: capa sem borrão (subir também paginas/capa.svg); traço diagonal "Dias / Nº" nítido na impressão.
- 1.3.0: vale sempre o último lançamento (do diário ou do gestor no monitoramento). Os avisos do app explicam isso.
- 1.3.1: o link do WhatsApp entra direto na turma também no 1º acesso (antes a página recarregava e pedia o código).
- 1.3.2: corrige "Importa is not defined" ao sincronizar (sobra do módulo de importação do 4º/5º).
- 1.3.3: a folha de frequência impressa mostra as 50 linhas (antes cortava na 43ª); reconhece também os códigos do diário da EJA (EJ-…).
- 1.4.0: o monitoramento passa a receber presenças, faltas e aulas dadas de cada componente (antes iam só no total, que os anos finais não usam); notas de Ed. Física, Est. Amazônicos e L. Inglesa na coluna certa (correção na central); relação dos estudantes com as 50 linhas na folha; reconhece os códigos da EJA 3ª/4ª (E3-…).
- 1.5.1: proteção contra clique repetido (o botão fica travado até a central responder; pedido igual não vai duas vezes; prazo máximo de 3 minutos). Não desfazer.
- 1.6.0: o INEP da escola já vem preenchido (lista `INEPS`, a mesma do Monitoramento) e o(a) diretor(a) vem da central (arquivo EscolaDiario.gs do Apps Script). O que vem pronto fica travado. Não desfazer.
- 1.7.0: topo no mesmo desenho dos outros sistemas da SEMED. No celular, a parte do logo sobe ao rolar e o nome da turma fica preso. Não desfazer.
- 1.8.0: revisão geral. Data ou hora errada do aparelho não faz perder lançamento; o diário ocupa cerca de um quarto do espaço no aparelho; duas janelas abertas não apagam uma o que a outra fez; quando a central está ocupada, avisa e tenta de novo sozinho. Não desfazer.
- 1.9.0: no celular, a frequência do mês cabe na largura da tela (uma tira por estudante, `tiraMes`; toque no estudante abre o mês dele, `verMes`); no computador continua a grade. Os botões de mês, componente e bimestre quebram a linha em vez de rolar. O Monitoramento passou a se chamar Escola em Dia. A folha impressa não mudou. Não desfazer.
- 1.11.0: nota e média sem arredondar (decisão do Robson, 31/12/2026). 5,0 ou mais aprova; 4,95 continua 4,95 e reprova. Não desfazer.
- 1.11.1: ícone novo do sistema, da série "Ícones dos sistemas da SEMED" (pedido do Robson, 01/01/2027). Não desfazer.
