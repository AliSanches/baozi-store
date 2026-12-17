# Guia: instalacao projeto, rodar a API

## 1. Instalar as ferramentas

Abra o **PowerShell** e rode os comandos abaixo:

winget install Microsoft.OpenJDK.21
winget install Git.Git

Feche e abra o PowerShell de novo e confira:

java -version
git --version

Precisa aparecer "openjdk version 21..." e "git version ...".

Editor de codigo: No **VS Code**. Precisa instalar a extencao **Extension Pack for Java** (Microsoft) para abrir o codigo com cores e autocompletar.

Nao e necessario instalar Maven nem MySQL: o projeto vem com o Maven Wrapper (`mvnw.cmd`) e usa o banco **H2**.

## 2. Rodar a API

1. Entre na pasta do projeto `baozi-store` pelo PowerShell (ex.: `cd $HOME\Documents\baozi-store`).
2. Rode:
   .\mvnw.cmd spring-boot:run
   Pode demorar um pouco.
3. Quando aparecer `Started BaoziStoreApplication`, a API esta no ar em `http://localhost:8080`.
4. Deixe essa janela aberta enquanto testa. Para parar: `Ctrl + C`.

## 3. Postman: importar a colecao

1. Abra o Postman
2. **Import** > Selecione o arquivo `BaoziStore.postman_collection.json`.
3. Clique na colecao **Baozi Store API** > aba **Variables** e troque:
   - `clienteNome` padrao esta como `Alison Fernand5151480`
   - `produtoNome`, `produtoPreco` e `quantidade` ja esta como Baozi de Porco, 8.50 e quantidade 6

## 4. Ordem dos prints (Ordem que funciona)

Rode cada requisicao com **Send** e tire print da tela inteira do Postman (Win + Shift + S), mostrando a URL, o metodo, o corpo enviado e a resposta com o status.

| #  | Requisicao      | Status esperado                                 | Criterio do PDF |
|----|-----------------|----------------------------|--------------------------------------|
| 1  | 1. Cliente> POST Criar Cliente | 201 Created | POST cliente       / Criar Cliente   |
| 2  | 2. Produto> POST Criar Produto | 201 Created | POST produto       / Criar Produto   |
| 3  | 3. Pedido > POST Criar Pedido  | 201 Created | POST pedido        / Criar Pedido    |
| 4  | GET         Listar Clientes    | 200 OK | GET geral  |
| 5  | GET         Listar Produtos    | 200 OK | GET geral  |
| 6  | GET         Listar Pedidos     | 200 OK | GET geral  |
| 7  | GET         Cliente por ID     | 200 OK | GET por ID |
| 8  | GET         Produto por ID     | 200 OK | GET por ID |
| 9  | GET         Pedido por ID      | 200 OK | GET por ID |
| 10 | DELETE      Pedido             | 204 No Content | DELETE |
| 11 | GET         Listar Pedidos     | 200 OK, lista vazia `[]`| prova que apagou |

Dica: o DELETE apaga o pedido. Por isso ele vem por ultimo.

O seu nome+RU, o nome do produto e a quantidade **precisam aparecer** nos prints (o enunciado exige isso).

## 5. Subir para o GitHub

1. Crie conta em https://github.com (se nao tiver).
2. Crie um repositorio novo chamado `baozi-store` (publico, sem README).
3. No PowerShell, dentro da pasta do projeto:
   git init
   git add .
   git commit -m "API REST Baozi Store"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/baozi-store.git
   git push -u origin main
4. O link `https://github.com/SEU-USUARIO/baozi-store` vai no item 5 do PDF.
