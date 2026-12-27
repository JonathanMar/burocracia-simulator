<div align="center">

# 🖨️ Burocracia Simulator

### Jogo de horror burocrático no navegador, inspirado em *Papers, Please*

Você trabalha na **Digitalizações Infernais Ltda.**: confira documentos, ache inconsistências, salve tudo na
pasta certa e sobreviva ao expediente — e à impressora emocionalmente instável.

![Release](https://img.shields.io/github/v/release/JonathanMar/burocracia-simulator?include_prereleases)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

[Jogar](#jogar) · [Como é](#como-é) · [O que tem](#o-que-tem) · [Rodar o projeto](#rodar-o-projeto) ·
*English: a browser-based bureaucratic horror / office game inspired by Papers, Please (React + Vite).*

</div>

---

> “São 08h47.
> A impressora já está irritada.
> O café acabou.
> E existem 47 documentos esperando por você.”

## Sobre o jogo

Um jogo de **horror burocrático** / simulador de escritório, inspirado em *Papers, Please*, no humor corporativo
absurdo, no caos administrativo brasileiro e em impressoras possuídas. Sua função é validar documentos, detectar
inconsistências, operar uma impressora instável, digitalizar arquivos, salvar tudo na pasta correta e sobreviver
até o fim do expediente.

<p align="center">
  <img src="docs/imagens/home.png" alt="Tela inicial do jogo, na empresa Digitalizações Infernais Ltda." width="100%">
</p>

Cuidado com CPFs inválidos, nomes divergentes, cidades incompatíveis, documentos vencidos, páginas faltando — e,
principalmente, com a impressora.

## Jogar

Não é preciso instalar nada. Baixe o **build standalone** da
[página de releases](https://github.com/JonathanMar/burocracia-simulator/releases/latest)
(`BurocraciaSimulator-vX.Y.Z-Standalone.zip`), extraia e dê um duplo-clique em `index.html`: todo o JavaScript, CSS,
imagens e sons ficam embutidos num único arquivo, sem servidor nem internet.

Para rodar a partir do código-fonte, veja [Rodar o projeto](#rodar-o-projeto).

## Como é

<table>
<tr>
<td width="50%" valign="top"><img src="docs/imagens/inspections.png" alt="Painel de inspeção de documento, conferindo CPF, validade, páginas, nomes e cidades"><br><b>Inspeção documental.</b> Confira CPF, validade, páginas, nomes e cidades.</td>
<td width="50%" valign="top"><img src="docs/imagens/printer.png" alt="Painel da impressora, que pode superaquecer, ficar sem toner e atolar"><br><b>Impressora dinâmica.</b> Superaquece, fica sem toner, atola e desenvolve sentimentos.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/imagens/denied.png" alt="Documento rejeitado por inconsistência"><br><b>Decisões.</b> Aprovar o válido e rejeitar o inválido dá pontos; errar tira.</td>
<td width="50%" valign="top"><img src="docs/imagens/progress.png" alt="Tela de progressão de dificuldade entre as fases"><br><b>Progressão.</b> Mais documentos, mais erros e uma impressora cada vez mais nervosa.</td>
</tr>
</table>

## O que tem

- **Inspeção documental:** verificação de CPF (com validação matemática), validade, páginas, nomes e cidades.
- **Impressora dinâmica:** superaquecimento, falta de toner, atolamento e “modo fantasma”.
- **Sistema de salvamento:** cada documento vai para a pasta certa; salvar errado custa pontos.
- **Pressão de tempo:** o expediente acaba, e cada segundo conta.
- **Progressão de dificuldade:** o caos administrativo aumenta a cada fase.
- **Áudio e eventos** para dar o clima de repartição amaldiçoada.

## Rodar o projeto

Precisa do **Node.js 22+** (há um `.nvmrc`) e do npm.

```bash
git clone https://github.com/JonathanMar/burocracia-simulator.git
cd burocracia-simulator
nvm use          # opcional: usa a versão do .nvmrc
npm install
npm run dev      # http://localhost:5173
```

### Build

```bash
npm run build              # build web (dist/), para Vercel, Netlify, etc.
npm run build:standalone   # arquivo único portátil (dist-standalone/index.html)
```

O build standalone embute JavaScript, CSS, imagens e sons num só `index.html` — ideal para ambientes sem Node.js
ou sem internet.

## Estrutura

```text
burocracia-simulator/
├── index.html
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── screens/          # intro, tutorial, jogo e fim de jogo
    ├── components/       # documento, jogo, modais, painéis e UI
    ├── constants/        # conquistas, eventos, impressora e história
    ├── game/             # geração de documentos e pontuação
    └── audio/            # música e efeitos
```

## Tecnologias

React 19 · Vite 5 · JavaScript (ESModules) · JSX · CSS.

## Inspirações

*Papers, Please*, *The Stanley Parable*, *Not For Broadcast*, a ironia corporativa brasileira, repartições públicas
e impressoras reais.

## Licença

[MIT](LICENSE). Feito por [Jonathan Marcon](https://www.linkedin.com/in/jonathan-marcon/).

> Nenhuma impressora foi ferida durante o desenvolvimento deste jogo. Provavelmente.
