# EXERCÍCIO DE REVISÃO – BANCO DE DADOS 02

*2º semestre – 2º bimestre de 2026 | Prof. Wellington*

**Aluno(a):** Isabella Saboia Serra

---

## 01) O que é Instância?

Instância é o conjunto de dados armazenados no banco em um determinado momento. Ela representa o estado atual do banco, ou seja, os registros que existem nas tabelas naquele instante. Quando um registro é inserido, alterado ou excluído, a instância muda.

## 02) Com relação à arquitetura do banco de dados, o que é nível externo?

É o nível que mostra como cada usuário ou aplicação enxerga o banco de dados. Cada usuário pode ter uma visão diferente, contendo apenas as informações necessárias para seu trabalho, sem precisar conhecer toda a estrutura do banco.

## 03) Com relação à arquitetura do banco de dados, o que é nível interno?

É o nível mais baixo da arquitetura. Ele descreve como os dados são armazenados fisicamente, incluindo arquivos, páginas, índices e formas de acesso. Esse nível se preocupa com o armazenamento e o desempenho.

## 04) Com relação à arquitetura do banco de dados, o que é nível conceitual?

É o nível que apresenta a estrutura lógica geral do banco de dados. Nele são definidos quais dados existem, suas tabelas, atributos, relacionamentos e restrições, sem detalhar como os dados são guardados fisicamente.

## 05) Explique o que é DDL.

DDL significa Data Definition Language (Linguagem de Definição de Dados). É usada para criar, modificar e excluir estruturas do banco, como bancos de dados, tabelas e índices. Exemplos: `CREATE`, `ALTER` e `DROP`.

## 06) Explique o que é DML.

DML significa Data Manipulation Language (Linguagem de Manipulação de Dados). É usada para consultar e modificar os registros armazenados nas tabelas. Exemplos: `SELECT`, `INSERT`, `UPDATE` e `DELETE`.

## 07) Explique o que é DCL.

DCL significa Data Control Language (Linguagem de Controle de Dados). É usada para controlar permissões de acesso aos objetos do banco, concedendo ou retirando privilégios dos usuários. Exemplos: `GRANT` e `REVOKE`.

## 08) O que é inconsistência de dados no banco de dados?

É quando existem informações incorretas, contraditórias ou diferentes para representar o mesmo fato no banco. Pode acontecer, por exemplo, quando um dado é atualizado em um lugar, mas não em outro. Restrições de integridade e uma boa modelagem ajudam a evitar esse problema.

## 09) Explique o banco de dados relacional.

É um modelo de banco de dados que organiza as informações em tabelas, formadas por linhas e colunas. As tabelas podem se relacionar por meio de chaves primárias e estrangeiras. Esse modelo facilita consultas, organização e manutenção dos dados.

## 10) Explique SGBD – regra: autocontenção.

Autocontenção significa que o próprio SGBD mantém, junto com os dados, informações sobre a estrutura do banco, como tabelas, colunas, tipos de dados, relacionamentos e permissões. Essas informações são chamadas de metadados e ficam em um catálogo ou dicionário de dados.

## 11) Explique SGBD – regra: independência dos dados.

É a capacidade de alterar a organização física ou parte da estrutura lógica do banco sem obrigar a reescrever todos os programas que o utilizam. Assim, mudanças internas podem ser feitas com pouco ou nenhum impacto nas aplicações.

## 12) Explique SGBD – regra: abstração dos dados.

É a capacidade de esconder os detalhes técnicos de armazenamento e apresentar aos usuários apenas as informações necessárias. O usuário trabalha com uma representação mais simples dos dados, sem precisar saber como eles são gravados nos arquivos.

## 13) Explique SGBD – regra: visões.

Visões são formas personalizadas de apresentar os dados de uma ou mais tabelas. Elas podem mostrar somente determinadas colunas ou registros, simplificando consultas e ajudando a controlar o acesso às informações.

## 14) Explique SGBD – regra: transações.

Transação é um conjunto de operações tratado pelo banco como uma única unidade de trabalho. Ela deve ser concluída corretamente ou desfeita, evitando que o banco fique em um estado incompleto. `COMMIT` confirma e `ROLLBACK` desfaz as alterações da transação.

## 15) Explique SGBD – regra: integridade referencial.

É a regra que mantém a coerência entre tabelas relacionadas. Uma chave estrangeira deve apontar para um registro existente na tabela referenciada (ou ser nula, quando permitido). Isso evita, por exemplo, que um funcionário seja associado a um setor que não existe.

## 16) Explique o que é ACID na transação do banco de dados.

ACID é um conjunto de quatro propriedades que garantem a confiabilidade das transações: Atomicidade, Consistência, Isolamento e Durabilidade. Elas ajudam a assegurar que as operações sejam executadas de forma completa, correta e segura, inclusive diante de falhas ou acessos simultâneos.

## 17) Explique o que é transação – Atomicidade ACID.

Atomicidade significa que a transação é executada por completo ou não é executada. Se alguma etapa falhar, as alterações realizadas pela transação são desfeitas, evitando que apenas parte da operação seja gravada.

## 18) Explique o que é transação – Consistência ACID.

Consistência significa que uma transação deve levar o banco de um estado válido para outro estado válido, respeitando regras, restrições, chaves e demais condições definidas para os dados.

## 19) Explique o que é transação – Isolamento ACID.

Isolamento significa que transações executadas ao mesmo tempo não devem interferir de maneira incorreta umas nas outras. O SGBD controla o acesso simultâneo para evitar que uma operação enxergue resultados parciais de outra.

## 20) Explique o que é transação – Durabilidade ACID.

Durabilidade significa que, depois que uma transação é confirmada com `COMMIT`, suas alterações permanecem salvas, mesmo que ocorra uma falha ou reinicialização do sistema.

## 21) Explique o que significa SQL e foi criada para quê?

SQL significa Structured Query Language (Linguagem de Consulta Estruturada). Foi criada para definir estruturas de bancos relacionais e permitir consultar, inserir, alterar, excluir e controlar dados e permissões.

## 22) O que é álgebra relacional?

É uma linguagem formal de operações sobre relações (tabelas). Ela fornece a base teórica para consultas relacionais, usando operações como seleção (filtrar linhas), projeção (escolher colunas), união, diferença, produto cartesiano e junção.

---

# Parte prática – SQL Server

O diagrama da página 4 apresenta três tabelas: `tb_funcionario`, `tb_setor` e `tb_cargo`. A tabela de funcionários possui `matricula` como chave primária e códigos de setor e cargo como chaves estrangeiras.

## 23) Criar o banco de dados – bd_rh

```sql
CREATE DATABASE bd_rh;
USE bd_rh;
```

## 24) Criar a tabela – tb_funcionario

```sql
CREATE TABLE tb_funcionario (
    matricula INT PRIMARY KEY,
    funcionario CHAR(50),
    dt_nascimento DATE,
    cd_setor INT,
    cd_cargo INT,
    salario MONEY
);
```

## 25) Criar a tabela – tb_setor

```sql
CREATE TABLE tb_setor (
    cd_setor INT PRIMARY KEY,
    setor CHAR(20)
);
```

## 26) Criar a tabela – tb_cargo

```sql
CREATE TABLE tb_cargo (
    cd_cargo INT PRIMARY KEY,
    cargo CHAR(20)
);
```

## 27) Criar o relacionamento entre tb_funcionario e tb_setor

```sql
ALTER TABLE tb_funcionario
ADD CONSTRAINT FK_funcionario_setor
FOREIGN KEY (cd_setor) REFERENCES tb_setor(cd_setor);

-- O relacionamento com cargo também é necessário
-- para realizar a consulta solicitada na questão 36.
ALTER TABLE tb_funcionario
ADD CONSTRAINT FK_funcionario_cargo
FOREIGN KEY (cd_cargo) REFERENCES tb_cargo(cd_cargo);
```

## 28) Popular a tabela tb_cargo

```sql
INSERT INTO tb_cargo (cd_cargo, cargo)
VALUES
(1, 'Enfermeiro(a)'),
(2, 'Administrador(a)');
```

## 29) Popular a tabela tb_setor

```sql
INSERT INTO tb_setor (cd_setor, setor)
VALUES
(1, 'Enfermaria'),
(2, 'Administracao');
```

## 30) Popular a tabela tb_funcionario

```sql
INSERT INTO tb_funcionario
    (matricula, funcionario, dt_nascimento, cd_setor, cd_cargo, salario)
VALUES
    (1, 'Ana Clara', '1977-07-05', 1, 1, 3000.00),
    (2, 'Patricia Azevedo', '1984-07-04', 2, 1, 4000.00);
```

## 31) Alterar o cargo da Patricia (matricula = 2) de cd_cargo = 1 para cd_cargo = 2

```sql
UPDATE tb_funcionario
SET cd_cargo = 2
WHERE matricula = 2
  AND cd_cargo = 1;
```

## 32) Listar a tabela tb_funcionario em ordem de funcionário

```sql
SELECT *
FROM tb_funcionario
ORDER BY funcionario;
```

## 33) Listar funcionário, data de nascimento, idade e salário

```sql
SELECT
    funcionario,
    dt_nascimento,
    DATEDIFF(YEAR, dt_nascimento, GETDATE())
      - CASE
          WHEN DATEADD(YEAR, DATEDIFF(YEAR, dt_nascimento, GETDATE()),
                       dt_nascimento) > GETDATE()
          THEN 1 ELSE 0
        END AS idade,
    salario
FROM tb_funcionario;
```

## 34) Listar o total dos salários

```sql
SELECT SUM(salario) AS total_salario
FROM tb_funcionario;
```

## 35) Listar a média dos salários

```sql
SELECT AVG(salario) AS media_salario
FROM tb_funcionario;
```

## 36) Listar funcionário e cargo

```sql
SELECT f.funcionario, c.cargo
FROM tb_funcionario AS f
INNER JOIN tb_cargo AS c
    ON f.cd_cargo = c.cd_cargo;
```

## 37) Listar funcionários quando cd_cargo = 1 OU cd_setor = 1

```sql
SELECT *
FROM tb_funcionario
WHERE cd_cargo = 1 OR cd_setor = 1;
```

## 38) Listar funcionários quando cd_cargo = 1 E cd_setor = 1

```sql
SELECT *
FROM tb_funcionario
WHERE cd_cargo = 1 AND cd_setor = 1;
```

## 39) Criar uma view – Consulta_01 (Funcionário e Cargo)

```sql
CREATE VIEW Consulta_01 AS
SELECT f.funcionario, c.cargo
FROM tb_funcionario AS f
INNER JOIN tb_cargo AS c
    ON f.cd_cargo = c.cd_cargo;
GO

-- Para consultar:
SELECT * FROM Consulta_01;
```

## 40) Criar uma view – Consulta_02 (Funcionário e Setor)

```sql
CREATE VIEW Consulta_02 AS
SELECT f.funcionario, s.setor
FROM tb_funcionario AS f
INNER JOIN tb_setor AS s
    ON f.cd_setor = s.cd_setor;
GO

-- Para consultar:
SELECT * FROM Consulta_02;
```

## 41) Listar a quantidade de funcionários por setor

```sql
SELECT s.setor, COUNT(f.matricula) AS qtd_funcionarios
FROM tb_setor AS s
LEFT JOIN tb_funcionario AS f
    ON s.cd_setor = f.cd_setor
GROUP BY s.cd_setor, s.setor;
```

## 42) Listar os setores que não têm funcionário

```sql
SELECT s.cd_setor, s.setor
FROM tb_setor AS s
LEFT JOIN tb_funcionario AS f
    ON s.cd_setor = f.cd_setor
WHERE f.matricula IS NULL;
```

## 43) Listar os funcionários e a idade dos funcionários

```sql
SELECT
    funcionario,
    DATEDIFF(YEAR, dt_nascimento, GETDATE())
      - CASE
          WHEN DATEADD(YEAR, DATEDIFF(YEAR, dt_nascimento, GETDATE()),
                       dt_nascimento) > GETDATE()
          THEN 1 ELSE 0
        END AS idade
FROM tb_funcionario;
```

## 44) Transação – aumentar o salário em 10% e depois desfazer a transação

```sql
BEGIN TRANSACTION;

UPDATE tb_funcionario
SET salario = salario * 1.10;

-- Desfaz o aumento; os salários voltam aos valores anteriores.
ROLLBACK TRANSACTION;
```

## 45) Listar os funcionários com salário acima da média

```sql
SELECT funcionario, salario
FROM tb_funcionario
WHERE salario > (
    SELECT AVG(salario)
    FROM tb_funcionario
);
```

---

# Conceitos finais

## 46) O que é índice – árvore B-tree?

É uma estrutura de dados em árvore balanceada usada pelo SGBD para localizar registros com mais eficiência. Os valores ficam organizados e distribuídos em nós, permitindo reduzir a quantidade de páginas que precisam ser lidas em buscas, filtros e ordenações. Índices aceleram consultas, mas ocupam espaço e podem aumentar o custo de `INSERT`, `UPDATE` e `DELETE`.

## 47) O que é índice Clusterizado?

É um índice que define a organização física (ou a ordem de armazenamento das linhas nas páginas de dados) da tabela de acordo com a chave do índice. Em geral, uma tabela pode ter apenas um índice clusterizado, pois os dados só podem ter uma ordem física principal. No SQL Server, a chave primária não se torna clusterizada automaticamente em todos os casos: isso depende da definição e das opções usadas.

## 48) O que é Plano de execução?

É a representação das etapas que o SGBD escolhe para executar uma consulta SQL. Mostra operações como leitura de tabelas ou índices, filtros, junções e ordenações, além da ordem em que serão realizadas. É usado para analisar e melhorar o desempenho das consultas.

## 49) O que é Stored Procedure?

É um conjunto de comandos SQL armazenado no próprio banco de dados e executado quando é chamado. Pode receber parâmetros, realizar consultas e alterações e reunir várias etapas em uma rotina reutilizável. Ajuda a padronizar operações e centralizar regras de acesso aos dados.
