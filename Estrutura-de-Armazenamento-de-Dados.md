# Estrutura de Armazenamento de Dados 

O Reddito utiliza-se de muitos dados provenientes de nossa [Aplicação](https://github.com/habdig7oficial/Reddito), para diversos fins como:

- Armazenar os dados de nossos usuários,
- Armazenar estatísticas de uso administrativo,
- Garantir a confiabilidade e segurança do sistema



Desta forma torna-se fundamental um sistema flexível e rápido de armazenamentos de dados, para sustentar a demanda da aplicação, por isso escolhemos um banco de dados [NoSQL (Não Relacional)](https://www.mongodb.com/nosql-explained/nosql-vs-sql), no caso o [MongoDB](https://www.mongodb.com/) que supre nossa necessidade de armazenagem de dados.

Utilizando-se da estrutura fornecida pelo Banco de Dados utilizamos o formato [“BSON”](https://www.mongodb.com/json-and-bson) uma variante do [“JSON”](https://www.json.org/json-pt.html) (Java Script Object Notation) que armazena os dados de modo Chave Valor.

## Models:

Apesar da flexibilidade fornecida por este método de armazenamento utilizamos uma estrutura para padronizar o armazenamento, as “models” (modelo), estes arquivos podem sem encontrados na pasta “.models”, confira o tópico de [“Estrutura de Diretórios
”](https://github.com/habdig7oficial/Reddito/wiki/Estrutura-de-Diret%C3%B3rios) para se aprofundar nos detalhes de nossa estrutura, mas abaixo deixaremos 2 exemplos:

```
/** @format */

import mongoose from "mongoose";

const model = new mongoose.Schema({
Nome: { type: String, required: true },
Email: { type: String, required: true },
JWT: { type: String, default: "" },
Password: { type: String, required: true },
Privilege: { type: Number, default: 0 },
Trys: [
{
Ip: String,
Date: { type: Date, default: Date.now() },
},
],
Data_cadastro: { type: Date, default: Date.now() },
});

export const users = mongoose.model("users", model);


```

```
/** @format */

import mongoose from "mongoose";

const model = new mongoose.Schema({
Titulo: { type: String, required: true },
Email: { type: String, required: true } /* De quem cadastrou */,
Descricao: { type: String, required: true, maxLength: 200 },
Tempo: Number,
Porcoes: Number,
Imagem: String,
Ingredientes: Array<String>,
Preparo: String,
Alterado: { type: Boolean, default: false },
Data_de_cadastro: { type: Date, default: Date.now() },
});

export const recipes = mongoose.model("recipes", model);


```


--------------------

# Dados Armazenados: 

Consideramos muito importante informar aos usuários e outros desenvolvedores, os dados coletados, em nosso site além de seu propósito afim de garantir o seu total controle aos seus respectivos detentores preservando a disponibilidade, integridade e confidencialidade (quando necessário) e conformidade (às normas de segurança) garantindo em nossos sistemas os pilares da segurança da informação.



#### Usuários “Model” (Sobre o usuário): 

| Campo | *Tipo* | Propósito | Obrigatório |
| --------- | ---------- | ----------- | -------------- |
| Nome | String | Nome do usuário | Sim |
| Email | String | E-mail do usuário que será usado como identificador único | Sim |
| JWT | String | identificador único do usuário logado no sistema | Não (Somente Quando logado) | 
| Password | String | Hash único da senha do usuário garantindo um login seguro |  Sim |
| Trys | Array | Tentativas de logins incorretas no usuário | Não 
| Data_Cadastro | Date | Data em que o usuário se cadastrou | Sim |




#### Receitas “Model” (Sobre as receitas dos usuários)

| Campo | *Tipo* | Propósito | Obrigatório |
| --------- | ---------- | ----------- | -------------- |
| Titulo | String | Titulo da receita cadastrada | Sim |
| Email | String | E-mail do proprietário da receita | Sim |
| Descricao | String | Descrição breve em 200 caracteres da receita | Sim |
| Tempo | Number | Tempo de Preparo da receita abordada | Não | 
| Porcoes | Number | Numero de Porções da receita padrão | Não | 
| Ingredientes | Array<String> | Lista de Ingredientes para se fazer a receita | Não | 
| Preparo | String | Modo de preparo da receita | Não | 
| Alterado | Boolean | Flag para alteração da receita desde sua publicação | Sim (com valor padrão false)  |
| Data_de_Cadastro | Date | Data de Cadastro da receita | Sim | 


###### informações para desenvolvedores estão marcadas em itálico 

-------------------------------

### Este documento é parte da documentação do Reddito
**Copyright (c) 2022 Anne dos Santos Ribeiro, Carolina Barbosa Pacífico de Almeida, Heloísa Real, Julie Missae Sanday, Maria Clara Gomes Gonçalves, Mateus Felipe da Silveira Vieira**

[![GFDL logo ](https://www.gnu.org/graphics/gfdl-logo.svg)](https://www.gnu.org/licenses/fdl-1.3.html)

Permissão concedida para copiar, distribuir e/ou modificar este documento sob os termos da Licença de Documentação Livre GNU, Versão 1.3 ou qualquer versão mais recente publicada pela Free Software Foundation; sem Seções Invariantes, Textos de Capa Frontal, e sem Textos de Contracapa. Uma cópia da licença está incluída na seção intitulada [“GNU Free Documentation License”](https://github.com/habdig7oficial/Reddito/wiki/GNU-Free-Documentation-License) ou no site oficial do GNU [(https://www.gnu.org/licenses/fdl-1.3.pt-br.html)](https://www.gnu.org/licenses/fdl-1.3.pt-br.html)
