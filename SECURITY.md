# Política de segurança

## Versões com suporte

| Versão | Suporte |
|---|---|
| 0.x (`main`) | sim |

## Como relatar uma vulnerabilidade

**Não abra uma issue pública.** Use o relato privado do GitHub:
[**Security → Report a vulnerability**](https://github.com/JonathanMar/burocracia-simulator/security/advisories/new).
A resposta inicial vem em até 7 dias. Pedimos que a falha não seja divulgada antes da correção.

## Escopo

O jogo roda **inteiramente no navegador**, sem servidor, login nem coleta de dados pessoais. O que interessa:

- Execução de script indesejada (XSS) a partir de conteúdo renderizado na tela.
- Integridade do build standalone (`index.html` único) distribuído na release.
- Dependências (React, Vite): mantê-las atualizadas.
