# 🏅 Projeto Notas dos Atletas

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript)
![Node.js](https://img.shields.io/badge/Node.js-LTS-green?logo=node.js)
![GitHub](https://img.shields.io/badge/GitHub-Controle_de_Versão-black?logo=github)

---

## 📌 Descrição
Este projeto calcula a **média das notas de atletas** de ginástica artística, desconsiderando a maior e a menor nota de cada atleta. Cada atleta recebe cinco notas e a média válida é calculada com base nas **três notas do meio**.

O objetivo é apresentar no console:

- Nome do atleta  
- Notas obtidas  
- Média válida

---

## 💻 Tecnologias Utilizadas
- JavaScript (ES6)  
- Node.js (opcional, para execução no terminal)  
- Git e GitHub (para versionamento do projeto)  

---

## ⚙️ Código do Projeto

```javascript
let atletas = [
  { nome: "Cesar Abascal", notas: [10, 9.34, 8.42, 10, 7.88] },
  { nome: "Fernando Puntel", notas: [8, 10, 10, 7, 9.33] },
  { nome: "Daiane Jelinsky", notas: [7, 10, 9.5, 9.5, 8] },
  { nome: "Bruno Castro", notas: [10, 10, 10, 9, 9.5] }
];

function calcularMediaAtletas(atletas) {
  for (let i = 0; i < atletas.length; i++) {
    let atleta = atletas[i];
    let notasOrdenadas = atleta.notas.sort((a, b) => a - b);
    let notasComputadas = notasOrdenadas.slice(1, 4);
    let soma = notasComputadas.reduce((acc, nota) => acc + nota, 0);
    let media = soma / notasComputadas.length;
    
    console.log(`Atleta: ${atleta.nome}`);
    console.log(`Notas Obtidas: ${notasOrdenadas.join(',')}`);
    console.log(`Média Válida: ${media.toFixed(3)}`);
    console.log(''); // Linha em branco para separar
  }
}

calcularMediaAtletas(atletas);
