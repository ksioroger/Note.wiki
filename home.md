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

   `CREATE TABLE  IF NOT EXISTS senhas (
  id  INTEGER AUTO_INCREMENT,
        iduser INTEGER NOT NULL,
  nome CHAR(30) NOT NULL,
  usuario VARCHAR(50) NOT NULL,
  senha VARCHAR(50) NOT NULL,
  PRIMARY KEY (id)
);`

8. Crie a a tabela **senhas**

   `CREATE TABLE  IF NOT EXISTS senhas (
  id  INTEGER AUTO_INCREMENT,
        iduser INTEGER NOT NULL,
  nome CHAR(30) NOT NULL,
  usuario VARCHAR(50) NOT NULL,
  senha VARCHAR(50) NOT NULL,
  PRIMARY KEY (id)
);`

## Executar

Para executar o sistema no netbeans basta definir **_interfaces.Login_** como a classe principal e clicar F6, ou Menu Executar e opção Executar.

Pode se ainda encontrar o projeto já compilado em **_.jar_** ou **_.zip_** para execução online ou offline, é fortemente recomendado neste caso baixar o arquivo **_.zip_**.

### Executar offline(localhost ou banco de dados na mesma rede)

Caso deseje apenas executar o software sem a necessidade de uma IDE, pode-se usar o projeto já compilado em **_.jar_**, que se encontra em **_Note/src/Executável/Offline/_**, obtenha apenas o arquivo [Note.jar](https://github.com/ksioroger/Note/raw/master/src/executavel/offline/Note_F5enha_Offline_Localhost.jar), caso prefira é possível baixar um arquivo **_.zip_** que contém o **_.jar_** [aqui](https://github.com/ksioroger/Note/raw/master/src/executavel/offline/Note_F5enha_Offline_Localhost.zip).

### Executar com banco de dados on-line

Caso deseje apenas executar o software sem a necessidade de uma IDE e sem a necessidade de instalação e configuração do banco de dados, pode-se usar o projeto já compilado em **_.jar_**, que se encontra em **_Note/src/Executável/Online/_**, obtenha apenas o arquivo [Note.jar](https://github.com/ksioroger/Note/raw/master/src/executavel/online/Note_F5enha_Online.jar), caso prefira é possível baixar um arquivo **_.zip_** que contém o **_.jar_** [aqui](https://github.com/ksioroger/Note/raw/master/src/executavel/online/Note_F5enha_Online.zip).

### Conector do banco de dados

Caso escolha apenas executar pode ser necessário adicionar o conector do banco de dados, ele pode ser obtido [aqui](https://github.com/ksioroger/Note/raw/master/src/executavel/mysql-connector-java-5.1.42-bin.jar),
ele deve ser colocado no endereço a seguir **_C:\arquivos de programas\Java\jre1.8.0_151\lib\ext_**, onde **jre1.8.0_151** representa a versão do JRE(Java Runtime Environment), ele pode ser diferente do modelo citado, caso não encontre a pasta **Java** em seu sistema é pelo fato de não ter o Java instalado em seu sistema, acesse a página de [download](https://www.java.com/pt_BR/download/) do Java, instale o Java e cole o conector na pasta como recomendado acima.