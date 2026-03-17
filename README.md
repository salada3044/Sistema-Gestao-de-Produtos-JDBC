# 📦 Sistema de Gerenciamento de Produtos (JavaFX + JDBC)

## 📌 Sobre o Projeto

Este é um sistema desktop desenvolvido em **Java** utilizando **JavaFX** para interface gráfica e **JDBC** para persistência de dados em banco SQLite.

O objetivo do projeto é realizar o gerenciamento de produtos de forma simples e eficiente, permitindo operações completas de CRUD (Create, Read, Update, Delete).

---

## 🚀 Tecnologias Utilizadas

* ☕ Java
* 🎨 JavaFX
* 🔗 JDBC
* 🗄️ SQLite

---

## 🧱 Estrutura do Projeto

```
src/
├── ProdutoGUI.java        # Interface gráfica (JavaFX)
├── ProdutoDAO.java        # Acesso ao banco (CRUD)
├── Produto.java           # Modelo de dados
├── ConexaoDB.java         # Conexão com o banco
├── CriadorTabela.java     # Criação da tabela no banco
```

---

## ⚙️ Funcionalidades

* ➕ Adicionar produtos
* 📋 Listar produtos
* ✏️ Atualizar produtos
* ❌ Excluir produtos
* 📊 Visualização em tabela (TableView)

---

## 🗄️ Banco de Dados

Este projeto utiliza **SQLite**.

### 📌 Criação da tabela

Caso o banco não exista, execute a classe:

```
CriadorTabela.java
```

Ou utilize o script SQL abaixo:

```sql
CREATE TABLE produto (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    quantidade INTEGER NOT NULL,
    preco REAL NOT NULL,
    status TEXT NOT NULL
);
```

---

## ▶️ Como Executar o Projeto

### 🔧 Pré-requisitos

* Java JDK 8 ou superior
* JavaFX configurado

### ▶️ Execute o projeto

* Rode a classe `ProdutoGUI.java`

---

## 📷 Interface do Sistema

<img src="img/JDBC CRUD.png"/>

---

## ⚠️ Boas Práticas Aplicadas

* Separação em camadas (GUI, DAO, Model)
* Uso de JDBC para persistência
* Organização de código orientado a objetos

---

## 🔐 Segurança

* Arquivos sensíveis como banco de dados (`.db`) não são versionados
* Dependências externas não são incluídas diretamente no repositório

---

## 📌 Melhorias Futuras

* 🔄 Integração com Maven ou Gradle
* 🧪 Implementação de testes automatizados
* 🌐 Versão web do sistema
* 🔐 Sistema de autenticação de usuários

---

## 👨‍💻 Autor

Samuel Noberto de Sousa Santos

---

## 📄 Licença

Este projeto está sob a licença MIT.
