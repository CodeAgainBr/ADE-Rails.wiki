Release Notes V1.0
===================

Bug fix
--------

- Remoção de data de fundação: Foi solicitado que removêssemos a data de fundação dos clubes adversários por ser um dado desnecessário ao cliente;
- Alteração de número do clube: Foi solicitado a alteração da máscara para que fosse possível colocar um número de celular como telefone do clube;
- Redimencionar tabela de show de parentes: anteriormente ao acessar a tela de visualizar associado, é ir na aba parentes a tabela que mostrava estes parentes ocupava apenas 1/3 do espaço que deveria;
- Problemas com apagar dados: Ao tentar apagar:
	- Associado com relatório de associado;
	- Parente com relatório de participação de parente;
	- Clubes com relatório de jogo;
	- Jogo com relatório de jogo;
Gera um erro 500(Erro interno do servidor);
- Exibir placar de jogo na agenda: Foi solicitado que aparecesse o placar de jogo na agenda de jogos.
- Ordenação do select de clubes: Foi solicitado que o campo clubes no formulario de criação/edição de jogos fosse ordenado em ordem alfabética.
- Mês nulo em relatório de aniversários: No relatório de aniversários, anteriormente, ao clicar em gerar relatório de aniversário por mês sem ter preenchido o campo de mês (ao lado do botão), era gerado um erro 500(Erro interno do servidor).

Whats New?
-----------

- Data de ingresso de Associado: Foi solicitado que um novo campo, o campo de data de ingresso de Associado, nele deve ser informado a data de quando o Associado ingressou no Clube.

Problems
----------

- Atualmente (16/05/2019) tivemos um problema de erro 500(Erro interno do servidor) com o relatório de campanha, não houve perda de dados, estamos trabalhando para concerta-lo o mais breve possivel.