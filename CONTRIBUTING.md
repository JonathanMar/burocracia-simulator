# Como contribuir

Correções, balanceamento, novos documentos e eventos, acessibilidade e documentação são bem-vindos.

Ao participar, você concorda com o [Código de Conduta](CODE_OF_CONDUCT.md).

## Ambiente de desenvolvimento

Precisa do **Node.js 22+** (há um `.nvmrc`) e do npm.

```bash
git clone https://github.com/JonathanMar/burocracia-simulator.git
cd burocracia-simulator
nvm use          # opcional
npm install
npm run dev      # http://localhost:5173
```

## Build

```bash
npm run build              # build web (dist/)
npm run build:standalone   # arquivo único portátil (dist-standalone/index.html)
```

## Onde fica cada coisa

| Pasta | O que tem |
|---|---|
| `src/screens/` | telas (intro, tutorial, jogo, fim de jogo) |
| `src/components/` | documento, jogo, modais, painéis e UI |
| `src/constants/` | conquistas, eventos, impressora e história |
| `src/game/` | geração de documentos e pontuação |
| `src/audio/` | música e efeitos |

## Branches e commits

- Crie uma branch a partir da `main`: `fix/...`, `feat/...` ou `docs/...`.
- Mensagens no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), em português.
- Um pull request por assunto.
