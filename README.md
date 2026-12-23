# MiniPyGE
Uma mini game engine em Python criada para desenvolvimento rápido, modular e organizado de jogos 2D.

MiniPyGE é uma engine minimalista construída sobre **Pygame**, focada em simplicidade, organização e extensibilidade.  
Ideal para quem quer estudar arquitetura de game engines, criar protótipos rápidos ou desenvolver jogos completos.

---

## 🚀 Como rodar

Você precisa ter o **Python 3** e o **Git** instalados.

```bash
git clone https://github.com/miggueldev/MiniPyGE.git
cd MiniPyGE
pip install pygame
python -m examples.test_scenes
```

Execute o último comando a partir da pasta raiz do projeto, para que os assets sejam encontrados.

Ele abre um menu com as cenas de teste. Clique em uma delas para entrar. Para voltar ao menu, feche a janela e rode o comando novamente.

---

## 📦 Recursos Principais

### 🔹 Sistema de Entidades
- `Entity` com posição, tamanho, física, renderização e hitbox.
- `EntityManager` para organizar, atualizar e desenhar por layers.
- Tags para filtragem rápida de entidades.

### 🔹 Sistema de Cenas
- Estrutura com `enter()`, `update()`, `draw()`, `exit()`.
- Gerenciador para trocar cenas com segurança.

### 🔹 Motor de Física
- `PhysicsBody` com gravidade, aceleração, velocidade e colisão.
- Aplicação de força horizontal e saltos.
- Atualização centralizada e independente da cena.

### 🔹 Sistema de Câmera
- Segue entidades dinamicamente.
- Suavização (lerp).
- Aplicação automática ao desenhar entidades.

### 🔹 Gerenciador de Inputs
- Mapeamento de ações → teclas (`move_left`, `jump`, etc).
- `is_key_pressed`, `is_key_held`, `is_key_released`.
- Acesso a teclas cruas.

### 🔹 Gerenciamento de Assets
Carregamento fácil com caching automático:
- Imagens  
- Sons  
- Música  
- Fontes  

A música é carregada e tocada com `play_music()`.

---
