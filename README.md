# Rede_Social
# Projeto Rede Social - Banco de Dados

## Projeto de Banco de Dados

**Nome do projeto:** Rede Social

**Equipe de desenvolvimento:** Maria

---

## 1. Visão Geral

A **Rede Social** é um sistema que permite aos usuários criar contas, publicar conteúdos e comentar nas postagens de outras pessoas.

O banco de dados será responsável por armazenar usuários, postagens e comentários.

---

## 2. Regras de Negócios

**RN01:** O sistema deve permitir o cadastro de usuários com:

- Nome
- E-mail
- Senha

**RN02:** O sistema deve permitir que os usuários criem postagens.

**RN03:** O sistema deve permitir que os usuários façam comentários nas postagens.

**RN04:** Um usuário pode criar várias postagens e vários comentários.

**RN05:** Cada postagem pertence a um usuário e pode receber vários comentários.

---

## 3. Tabelas

O banco de dados será composto por:

- **Usuário**
- **Postagem**
- **Comentário**

O banco será desenvolvido utilizando **PostgreSQL** e o modelo lógico será criado no **DrawDB**.

---

## 4. Modelagem Conceitual

### Usuário
- id_usuario
- nome
- email
- senha

### Postagem
- id_postagem
- texto
- id_usuario

### Comentário
- id_comentario
- texto
- id_usuario
- id_postagem

---

## 5. Objetivo

Criar um banco de dados organizado para armazenar usuários, postagens e comentários de uma rede social.
<img width="401" height="262" alt="image" src="https://github.com/user-attachments/assets/5c187460-7796-44be-bcdc-8ea53ac0386a" />

