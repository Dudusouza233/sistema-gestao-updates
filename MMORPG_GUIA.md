# Guia prático: criar um MMORPG online com mapa e sprites

Este guia é focado em um projeto para jogar com amigos (escopo pequeno), evitando começar com infraestrutura de MMO gigante.

## 1) Escopo recomendado (MVP)

Para sair do papel rápido, faça primeiro:

- Login simples (nome + senha).
- 1 mapa 2D tile-based.
- 1 personagem por jogador (sprite animado).
- Movimento em tempo real.
- Outros jogadores visíveis no mapa.
- Chat global.

Deixe para depois:

- Inventário complexo.
- Sistema de guilda.
- Mercado/leilão.
- PvP ranqueado.

## 2) Stack sugerida (fácil e robusta)

### Cliente (front-end)
- **Phaser 3** (JS/TS): excelente para jogo 2D web.

### Servidor (tempo real)
- **Node.js + Colyseus**: servidor autoritativo para multiplayer em salas/mundo.
- Alternativa: Node.js + Socket.IO (mais manual).

### Banco de dados
- **PostgreSQL** para contas, personagens, progresso.
- **Redis** opcional para cache/sessões.

### Deploy
- Comece local com Docker.
- Depois use VPS (DigitalOcean/Hetzner/AWS Lightsail).

## 3) Arquitetura simples

- **Cliente** renderiza mapa/sprites e envia inputs (`up/down/left/right`, ataque etc.).
- **Servidor** valida estado real do jogo (posição, colisão, velocidade).
- **DB** salva progresso e dados persistentes.

Regra de ouro: **cliente nunca decide estado final**, só o servidor.

## 4) Mapa e sprites

## Ferramentas
- **Tiled** para criar mapas `.tmx`.
- Tilesets em pixel art (ex.: Kenney/OpenGameArt).
- Spritesheets com animações (idle/walk/attack).

## Pipeline
1. Criar mapa no Tiled (camadas: chão, colisão, decoração).
2. Exportar JSON.
3. Carregar no Phaser.
4. Definir colisões usando layer de bloqueio.
5. Criar animações por direção (`walk_up`, `walk_down` etc.).

## 5) Sincronização multiplayer (essencial)

Use tick de servidor (ex.: 20 ticks/s):

1. Cliente envia intenção de movimento.
2. Servidor processa física/colisão.
3. Servidor envia snapshot de estado para todos.
4. Cliente interpola posições para suavidade.

Isso reduz teleporte e evita trapaça fácil.

## 6) Segurança mínima

- Hash de senha com `bcrypt`.
- JWT com expiração curta + refresh.
- Rate limit no login/chat.
- Validação de todos os eventos no servidor.

## 7) Roadmap em 4 semanas

### Semana 1
- Projeto base (cliente + servidor).
- Login/registro.
- Mapa carregando no cliente.

### Semana 2
- Movimento local + colisão.
- Estado autoritativo no servidor.
- Ver outros jogadores online.

### Semana 3
- Chat.
- Persistência (posição, nível, XP).
- Spawn e reconexão.

### Semana 4
- Combate básico (hitbox + cooldown).
- Monstro simples (IA mínima).
- Deploy para VPS + testes com amigos.

## 8) Estrutura de pastas sugerida

```txt
/mmorpg
  /client        # Phaser
  /server        # Colyseus/Socket
  /shared        # tipos/eventos compartilhados
  /assets
    /tilesets
    /sprites
    /maps
  /infra         # docker compose, scripts deploy
```

## 9) Próximo passo prático

Se quiser, eu posso montar para você um **template inicial completo** com:

- Cliente Phaser com mapa + sprites animados.
- Servidor Node com sincronização básica multiplayer.
- Login simples.
- Docker Compose para subir tudo com 1 comando.

Com isso você já começa a jogar com seus amigos e evoluir por módulos.
