# modelagem-s9-a1-atividade
Atividade de Modelagem -  Cláusulas SELECT avançadas Aula 1 –Operadores de  conjunto
***
***

# Banco de Dados – SQL

## Atividade Prática: Utilizando UNION, INTERSECT e EXCEPT no MySQL

### **Solução COMPLETA, comentada e pronta para entrega**

**Nome:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
**Turma:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

***

## 1️⃣ Objetivo da Atividade

O objetivo desta atividade é **aplicar operadores de conjunto em SQL** para analisar dados de clientes de uma livraria, utilizando:

*   `UNION`
*   `INTERSECT`
*   `EXCEPT`

Além disso, compreender:

*   diferenças entre esses operadores;
*   limitações do MySQL;
*   alternativas com `JOIN` quando necessário.

Esta atividade simula uma **demanda real de negócio**, voltada para campanhas de marketing.

***

## 2️⃣ Preparação do Ambiente (Passo a Passo)

### ✅ IDE / Programa Recomendado

Use **MySQL Workbench**, pois:

*   é gratuito;
*   amplamente usado em cursos técnicos;
*   suporta bem operadores de conjunto e JOINs.

### ✅ Instalação

1.  Acesse:  
    <https://dev.mysql.com/downloads/>
2.  Baixe:
    *   MySQL Server
    *   MySQL Workbench
3.  Instale seguindo o assistente.
4.  Abra o **MySQL Workbench** e conecte:
    *   Host: `localhost`
    *   Usuário: `root`
    *   Senha: definida na instalação

***

## 3️⃣ Criação do Banco de Dados

```sql
CREATE DATABASE livraria;
USE livraria;
```

***

## 4️⃣ Criação das Tabelas

### 📘 Tabela: clientes\_online

```sql
CREATE TABLE clientes_online (
  id_cliente INT,
  nome VARCHAR(100),
  email VARCHAR(100),
  cidade VARCHAR(100)
);
```

### Inserção de Dados

```sql
INSERT INTO clientes_online (id_cliente, nome, email, cidade) VALUES
(1, 'Ana Silva', 'ana@email.com', 'São Paulo'),
(2, 'Carlos Santos', 'carlos@email.com', 'Rio de Janeiro'),
(3, 'Bia Oliveira', 'bia@email.com', 'Brasília');
```

***

### 📘 Tabela: clientes\_fisicos

```sql
CREATE TABLE clientes_fisicos (
  id_cliente INT,
  nome VARCHAR(100),
  email VARCHAR(100),
  cidade VARCHAR(100)
);
```

### Inserção de Dados

```sql
INSERT INTO clientes_fisicos (id_cliente, nome, email, cidade) VALUES
(2, 'Carlos Santos', 'carlos@email.com', 'Rio de Janeiro'),
(3, 'Bia Oliveira', 'bia@email.com', 'Brasília'),
(4, 'Denis Pereira', 'denis@email.com', 'Salvador');
```

***

## 5️⃣ TAREFA 1 – UNION

### Retornar todos os clientes que compraram em qualquer loja, **sem duplicar**

### Consulta SQL

```sql
SELECT nome, email, cidade
FROM clientes_online
UNION
SELECT nome, email, cidade
FROM clientes_fisicos;
```

### ✅ O que está acontecendo passo a passo

*   `SELECT` busca os dados das duas tabelas;
*   `UNION` combina os resultados;
*   registros duplicados são automaticamente removidos;
*   clientes que compraram nas duas lojas aparecem apenas **uma vez**.

### 📌 Resultado esperado

*   Ana Silva
*   Carlos Santos
*   Bia Oliveira
*   Denis Pereira

***

## 6️⃣ TAREFA 2 – INTERSECT

### Clientes que compraram **tanto on-line quanto fisicamente**

⚠️ **IMPORTANTE:**  
O MySQL **não suporta INTERSECT nativamente** até versões recentes.

### ✅ Forma teórica (conceitual):

```sql
SELECT nome, email, cidade
FROM clientes_online
INTERSECT
SELECT nome, email, cidade
FROM clientes_fisicos;
```

***

### ✅ Forma correta no MySQL – usando INNER JOIN

```sql
SELECT o.nome, o.email, o.cidade
FROM clientes_online o
INNER JOIN clientes_fisicos f
ON o.email = f.email;
```

### ✅ Explicação passo a passo

*   `INNER JOIN` retorna apenas registros presentes nas duas tabelas;
*   usamos o `email` como identificador único;
*   simula corretamente o comportamento do `INTERSECT`.

### 📌 Resultado esperado

*   Carlos Santos
*   Bia Oliveira

***

## 7️⃣ TAREFA 3 – EXCEPT

### Clientes que compraram **somente on-line**

⚠️ **IMPORTANTE:**  
MySQL também **não suporta EXCEPT diretamente**.

***

### ✅ Forma teórica (conceitual):

```sql
SELECT nome, email, cidade
FROM clientes_online
EXCEPT
SELECT nome, email, cidade
FROM clientes_fisicos;
```

***

### ✅ Forma correta no MySQL – usando LEFT JOIN

```sql
SELECT o.nome, o.email, o.cidade
FROM clientes_online o
LEFT JOIN clientes_fisicos f
ON o.email = f.email
WHERE f.email IS NULL;
```

### ✅ Explicação detalhada

*   `LEFT JOIN` mantém todos os clientes on-line;
*   quando não há correspondência na tabela física, retorna `NULL`;
*   o `WHERE f.email IS NULL` elimina quem comprou fisicamente;
*   simula perfeitamente o `EXCEPT`.

### 📌 Resultado esperado

*   Ana Silva

***

## 8️⃣ COMPARAÇÃO FINAL DOS OPERADORES

| Operador    | Função                                          |
| ----------- | ----------------------------------------------- |
| `UNION`     | Junta resultados e remove duplicados            |
| `INTERSECT` | Retorna apenas registros comuns                 |
| `EXCEPT`    | Retorna registros exclusivos da primeira tabela |

***

## 9️⃣ O QUE FOI ENSINADO NA ATIVIDADE

✅ Operadores de conjunto  
✅ Combinação de resultados  
✅ Eliminação de duplicatas  
✅ Simulações com JOIN  
✅ Análise de clientes para campanhas

***

## 🔟 Forma de Entrega da Atividade

📌 **Entrega recomendada:**

*   Documento **PDF ou DOCX** contendo:
    *   explicação do problema;
    *   criação das tabelas;
    *   todas as consultas SQL;
    *   explicação de cada etapa;
*   Nome e turma preenchidos;
*   Código SQL organizado e comentado.

***

## 1️⃣1️⃣ Conclusão

Esta atividade demonstrou como operadores de conjunto são essenciais para **análises comparativas de dados**, permitindo identificar comportamentos de clientes e apoiar decisões estratégicas de marketing. Mesmo com limitações do MySQL, alternativas com `JOIN` garantem os mesmos resultados de forma eficiente.

***
