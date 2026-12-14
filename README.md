# 🚀 Guerra nas Estrelas: Missão Marte — Ultimate Edition

Um jogo de tiro espacial (*shoot 'em up* / *arcade*) desenvolvido em **HTML5 Canvas**, **CSS3** e **JavaScript puro (Vanilla JS)**, sem dependências externas. Combina estética vetorial *cel-shaded* moderna com recursos clássicos de engines de jogos *open-source*.

---

## ✨ Recursos Principais

* **🔊 Motor de Áudio Procedural (Web Audio API):** Efeitos sonoros de disparos laser, explosões com ruído filtrado, coleta de *power-ups* e impactos sintetizados em tempo real, sem necessidade de arquivos `.mp3` ou `.wav`.
* **⚡ Sistema de Combate e Power-Ups:**
  * **ARMA+:** Evolui o armamento do disparo duplo para tiro triplo em leque e cadência acelerada (até o Nível 3).
  * **ESCUDO:** Ativa uma barreira energética que absorve o próximo impacto sofrido.
  * **VIDA+:** Restaura 1 ponto de integridade da nave (até o máximo de 5 vidas).
* **👾 Classes de Inimigos e Batalha de Chefe:**
  * **Scout (Azul/Ciano):** Nave padrão ágil em esquadrões.
  * **Interceptor (Dourado):** Nave veloz com manobras evasivas.
  * **Heavy (Roxo/Magenta):** Nave blindada com maior resistência e poder de fogo.
  * **Nave-Mãe Marciana (Wave 5):** Chefe final com barra de vida dedicada e ataques em leque de 5 projéteis.
* **💥 Game Juice & Feedback Visual:**
  * Tremor de câmera dinâmico (*Screen Shake*) e micro-pausas de impacto (*Hit-Stop*).
  * Sistema de **Combos** (multiplicador até **x5**) com pontuação flutuante animada.
  * Cenário espacial com estrelas em *parallax* e sistema solar animado (Sol, Terra com Lua, Marte e Saturno).
* **📱 Suporte Multiplataforma (Desktop e Mobile):**
  * Controles responsivos via teclado no computador e **Trackpad Tático** integrado na parte inferior para dispositivos móveis em modo retrato.
* **🏆 Persistência Local (`localStorage`):** Salva automaticamente o maior recorde atingido no navegador.

---

## 🎮 Controles

| Plataforma | Ação | Comando |
| :--- | :--- | :--- |
| **Desktop** | Mover a nave | `Setas Direcionais` ou `W A S D` |
| **Desktop** | Disparar lasers | `Barra de Espaço` |
| **Desktop** | Pausar / Continuar | `P` ou `Esc` |
| **Desktop** | Iniciar / Reiniciar | `Enter` |
| **Mobile** | Mover e Atirar | Deslize o dedo no **Trackpad Tático** (tiro automático) |

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Canvas API** (Renderização 2D vetorial *cel-shaded* a 60 FPS)
* **Web Audio API** (Sintetização sonora procedural)
* **CSS3 Moderno** (Layout responsivo com `aspect-ratio`, *flexbox* e *media queries* para adaptação mobile)
* **Web Storage API** (`localStorage` para gravação de *High Score*)

---

## 🚀 Como Executar

Por ser um projeto construído em arquivo único (*single-file*) sem dependências externas:

1. Baixe ou clone este repositório.
2. Abra o arquivo `guerra-estelar-ultimate.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. Clique na tela ou pressione **Enter** para iniciar a missão.

---

## 📂 Estrutura do Projeto

```text
├── guerra-estelar-ultimate.html   # Código-fonte completo (HTML, CSS, Engine Canvas e Áudio)
└── README.md                      # Documentação do projeto
```

---

## 📄 Licença

Este projeto é de código aberto e está disponível para estudos, modificações e distribuição livre sob a licença **MIT**.