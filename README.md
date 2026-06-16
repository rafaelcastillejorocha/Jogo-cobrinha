# 🐍 Snake Game

Um jogo clássico da cobrinha desenvolvido com **HTML5, CSS3 e JavaScript Vanilla**, totalmente executado no navegador sem dependências externas.

## 🎮 Sobre o Projeto

O **Snake Game** é uma recriação moderna do famoso jogo da cobrinha, apresentando uma interface limpa, visual moderno e jogabilidade simples e intuitiva.

O objetivo é controlar a cobra, coletar alimentos espalhados pelo mapa e aumentar sua pontuação sem colidir com as paredes ou com o próprio corpo.

---

## ✨ Funcionalidades

✅ Interface moderna e responsiva

✅ Sistema de pontuação em tempo real

✅ Sistema de recorde (High Score)

✅ Armazenamento do recorde utilizando Local Storage

✅ Menu inicial

✅ Tela de Game Over

✅ Reinício rápido da partida

✅ Movimentação fluida através do teclado

✅ Favicon personalizado em formato SVG

✅ Sem necessidade de bibliotecas externas

---

## 🕹️ Controles

| Tecla | Ação                |
| ----- | ------------------- |
| ⬆️    | Mover para cima     |
| ⬇️    | Mover para baixo    |
| ⬅️    | Mover para esquerda |
| ➡️    | Mover para direita  |

---

## 🎯 Objetivo

O jogador deve:

* 🍎 Comer os alimentos espalhados pelo mapa.
* 📈 Aumentar sua pontuação.
* 🐍 Crescer o tamanho da cobra.
* 🚫 Evitar colisões com:

  * As bordas do mapa.
  * O próprio corpo da cobra.

Ao colidir, a partida termina imediatamente.

---

## 🏆 Sistema de Recorde

O jogo possui um sistema de recorde permanente utilizando:

```javascript
localStorage
```

Isso permite que o melhor resultado do jogador seja salvo mesmo após fechar ou atualizar a página.

---

## 🛠️ Tecnologias Utilizadas

### Front-end

* HTML5
* CSS3
* JavaScript (Vanilla)

### APIs do Navegador

* Canvas API
* Local Storage API

---

## 📂 Estrutura do Projeto

```text
SnakeGame/
│
├── index.html
│
├── HTML
│   ├── Interface do jogo
│   ├── Menus
│   └── Canvas
│
├── CSS
│   ├── Layout
│   ├── Responsividade
│   ├── Animações
│   └── Estilização
│
└── JavaScript
    ├── Controle da cobra
    ├── Geração da comida
    ├── Sistema de pontuação
    ├── Sistema de recorde
    ├── Colisões
    ├── Game Over
    └── Reinício do jogo
```

---

## ⚙️ Como Executar

### Método 1 — Abrir diretamente

Basta abrir o arquivo:

```text
index.html
```

em qualquer navegador moderno.

---

### Método 2 — Servidor Local

Utilizando VS Code com Live Server:

1. Instale a extensão Live Server.
2. Clique com o botão direito em `index.html`.
3. Selecione:

```text
Open with Live Server
```

---

## 🎨 Características Visuais

* 🌙 Tema escuro moderno
* 🟢 Destaques em verde neon
* 🔴 Comida destacada em vermelho
* ✨ Efeito glow no tabuleiro
* 📱 Interface minimalista
* 🎯 Foco total na jogabilidade

---

## 🚀 Possíveis Melhorias Futuras

* 🔊 Efeitos sonoros
* 🎵 Música de fundo
* 📱 Suporte para dispositivos móveis
* ⚡ Sistema de níveis
* 🏅 Conquistas
* 🌎 Ranking online
* 🎨 Temas personalizáveis
* 🐍 Skins para a cobra
* ⏸️ Sistema de pausa

---

## 📸 Preview

```text
🐍 Snake Game

Pontos: 12
Recorde: 25

┌─────────────────┐
│                 │
│       🍎        │
│      🟩🟩        │
│       🟩         │
│                 │
└─────────────────┘
```

---

## 📄 Licença

Este projeto é de código aberto e pode ser utilizado para fins educacionais, estudos e aprimoramento de habilidades em desenvolvimento web.

---

### 👨‍💻 Desenvolvido com HTML, CSS e JavaScript
