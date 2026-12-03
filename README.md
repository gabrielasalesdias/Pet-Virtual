<div align="center">

🐱 PET VIRTUAL
Simulador de cuidados com um gato virtual

Projeto acadêmico desenvolvido em C e SQL para a disciplina de Desenvolvimento de Sistemas.

!C !SQLite !SQL

</div>

SOBRE O PROJETO

O Pet Virtual é um programa desenvolvido em linguagem C que simula os cuidados com um gato de estimação.

O usuário pode interagir com seu pet por meio de um menu de opções, realizando atividades como alimentar, dormir e brincar.

O objetivo é manter os indicadores do animal equilibrados, acompanhando seu bem-estar ao longo dos dias.

FUNCIONALIDADES
Opção	Funcionalidade	Descrição
01	Alimentar	Diminui o nível de fome.
02	Dormir	Recupera a energia.
03	Brincar	Melhora o humor e consome energia.
04	Ver status	Exibe os indicadores do pet.
05	Passar dia	Atualiza os indicadores.
06	Histórico	Mostra os registros dos últimos sete dias.
07	Sair	Encerra o programa.
INDICADORES DO PET

O bem-estar do gato é definido por três indicadores principais:

Indicador	Funcionamento
Fome	Aumenta com a passagem dos dias e diminui ao alimentar.
Energia	Diminui com atividades e pode ser recuperada ao dormir.
Humor	Melhora ao brincar e diminui com a passagem dos dias.

O sistema também calcula a média de bem-estar e identifica o estado atual do animal.

BANCO DE DADOS

O projeto conta com um banco de dados desenvolvido em SQL, utilizando três tabelas principais:

Tabela	Descrição
pet	Armazena os dados e indicadores dos animais.
historico	Registra os indicadores dos pets ao longo dos dias.
acoes	Armazena as ações realizadas com os animais.

O banco também possui operações de:

INSERT — inserção de registros.
SELECT — consulta de dados.
UPDATE — atualização de informações.
DELETE — exclusão de registros.
ORDER BY — ordenação de resultados.
Funções de agregação — SUM, AVG, MIN e MAX.
TECNOLOGIAS UTILIZADAS

<div align="center">

!C !SQLite !GitHub

</div>

CONCEITOS APLICADOS
Estruturas (struct).
Funções e protótipos.
Vetores e matrizes.
Ponteiros.
Estruturas condicionais.
Estruturas de repetição.
Modelagem de banco de dados.
Comandos e consultas SQL.
ORGANIZAÇÃO DO REPOSITÓRIO
Arquivo	Conteúdo
pet_virtual.c	Código-fonte do programa em C.
banco_de_dados.sql	Estrutura, registros e consultas do banco de dados.
README.md	Documentação do projeto.
OBJETIVO

Aplicar os conhecimentos adquiridos durante a formação técnica em Desenvolvimento de Sistemas, desenvolvendo um programa interativo em C e um banco de dados para organizar informações relacionadas ao pet.

<div align="center">

🐾 PET VIRTUAL

Um pequeno projeto, muitos cuidados!

Projeto acadêmico — Desenvolvimento de Sistemas

</div>
