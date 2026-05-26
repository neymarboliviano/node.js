const express = require("express");

const app = express();

// Rota principal
app.get("/", (req, res) => {
  res.json({
    mensagem: "API funcionando"
  });
});

// Rota de produtos
app.get("/produtos", (req, res) => {
  res.json([
    "Notebook",
    "Mouse",
    "Teclado"
  ]);
});

// Rota de usuários
app.get("/usuarios", (req, res) => {
  res.json([
    "Carlos",
    "Ana",
    "João"
  ]);
});

// Nova rota
app.get("/pedidos", (req, res) => {
  res.json([
    "Pedido 1",
    "Pedido 2"
  ]);
});

// Nova rota
app.get("/categorias", (req, res) => {
  res.json([
    "Eletrônicos",
    "Acessórios"
  ]);
});

// Servidor
app.listen(3000, () => {
  console.log("Servidor rodando!");
  console.log("http://localhost:3000");
});
