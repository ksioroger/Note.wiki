# Bem vindo ao Wiki do Note F5enha!

Note F5enha é um gerenciador de senhas desenvolvido em com o uso de Java JDK1.8 e banco de dados Mysql Ver 8.42 na porta TCP 3306.

* Classe Principal interfaces.Login

## Configurar Banco para utilização do sistema

Personalizar o arquivo [BD.java](https://github.com/ksioroger/Note/blob/master/src/persistência/BD.java), que se encontra na pasta _/src/persistência/_ com o **_endereço do banco_**, **_usuário_** e **_senha_**, ou prepare seu sistema para acessar o banco com as configurações já disponibilizadas, no [exemplo](https://github.com/ksioroger/Note/blob/master/src/criarBanco.sql).

Pode-se obter a lista completa de comandos acessando o arquivo [criarBanco.sql](https://github.com/ksioroger/Note/blob/master/src/criarBanco.sql).

## Lista de comandos básicos, para configurar o banco

1. Logue-se como **root**

   `mysql -u root -p`

2. Crie o usuário **note**

   `create user note@localhost identified by 'note';`

3. Forneça as permissões

   `grant all privileges on *.* to note@localhost;`

4. Atualize

   `flush privileges;`

5. Saia

   `exit;`

6. Crie o banco **note**

   `CREATE DATABASE IF NOT EXISTS note;`

7. Selecione o banco

   `USE note;`

8. Crie a a tabela **usuarios**

   `CREATE TABLE  IF NOT EXISTS usuarios (
	id  INTEGER AUTO_INCREMENT,
	chave CHAR(16) NOT NULL,
	usuario VARCHAR(50) NOT NULL,
	senha VARCHAR(50) NOT NULL,
	PRIMARY KEY (id)
);`

8. Crie a a tabela **senhas**

   `CREATE TABLE  IF NOT EXISTS senhas (
	id  INTEGER AUTO_INCREMENT,
	nome CHAR(30) NOT NULL,
	usuario VARCHAR(50) NOT NULL,
	senha VARCHAR(50) NOT NULL,
	PRIMARY KEY (id)
);`

## Executar

Para executar o sistema no netbeans basta definir **_interfaces.Login_** como a classe principal e clicar F6, ou Menu Executar e opção Executar.

Caso deseje apenas executar o software sem a necessidade de uma IDE, pode-se usar o projeto já compilado em **_.jar_**, que se encontra em **_/dist/_**, pode se obter apenas o arquivo [Note.jar](https://github.com/ksioroger/Note/raw/master/dist/Note.jar), caso prefira é possível baixar um arquivo **_.zip_** que contém o **_.jar_** [aqui](https://github.com/ksioroger/Note/raw/master/dist/Note.zip).