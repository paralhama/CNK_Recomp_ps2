# CNK_Recomp_ps2

Projeto open-source para criar um **port nativo de PC** (Windows, em primeiro estágio) de *Crash Nitro Kart* (PS2), usando recompilação estática com o PS2Recomp.

> **Importante (aviso legal):** este repositório **não** distribui o jogo.  
> Ele não contém ISO, ELF, arquivos extraídos, assets, texturas, sons, vídeos ou qualquer conteúdo proprietário do Crash Nitro Kart.

## O que este projeto é (em linguagem simples)

O PS2 original roda o jogo em um processador diferente do PC (MIPS R5900).  
Em vez de “simular o PS2 inteiro” o tempo todo, a recompilação estática tenta **traduzir** o código do jogo para C++ que pode ser compilado para PC, e então rodar esse código junto com um runtime (uma camada que implementa as funções que o jogo esperava encontrar no PS2).

Este projeto está sendo construído de forma limpa (“clean-room”): o código aqui é infraestrutura própria/original do projeto, e os dados do jogo são gerados **localmente** por cada usuário a partir do seu próprio dump.

## O que você precisa (usuário final)

- Ter comprado legalmente o jogo original *Crash Nitro Kart* (PS2).
- Fazer seu próprio dump da sua mídia original (ISO). **Não use ISO baixada da internet.**
- Colocar a ISO em: `PUT_YOUR_ISO_HERE/`
- Ter as ferramentas necessárias instaladas (o setup vai ser documentado conforme o projeto amadurece).

## Estrutura do repositório

- `src/` — código-fonte próprio do port/runtime.
- `docs/` — documentação do projeto.
- `config/` — configurações (ex.: `local.example.toml`).
- `scripts/` — scripts de automação.
- `tests/` — testes.
- `external/` — dependências clonadas localmente (não versionadas aqui): PS2Recomp e skill do agente.
- `PUT_YOUR_ISO_HERE/` — pasta onde **você** coloca sua ISO (a ISO é ignorada pelo Git).

## Ambiente do desenvolvedor (deste workspace)

Este projeto foi organizado em dois diretórios separados:

- `D:\CNK_Recomp_ps2\repository` → **este repositório** (somente código seguro para publicar).
- `D:\CNK_Recomp_ps2\developing_and_test_recomp` → ambiente de desenvolvimento/testes (pode conter ISO, extrações, código gerado e builds locais). **Nada disso deve ser copiado para o repositório.**

A ISO de desenvolvimento atual fica em:
`D:\CNK_Recomp_ps2\developing_and_test_recomp\PUT_YOUR_ISO_HERE\Crash_Nitro_Kart.iso`

Esse caminho é apenas do ambiente do desenvolvedor. Usuários que clonarem o GitHub devem usar a pasta `PUT_YOUR_ISO_HERE/` dentro do próprio repositório (ou configurar `config/local.toml`).

## Como configurar (inicial)

1. Clone este repositório.
2. Copie `config/local.example.toml` para `config/local.toml` e ajuste o caminho da ISO, se necessário.
3. Coloque sua ISO em `PUT_YOUR_ISO_HERE/` (nome sugerido: `Crash_Nitro_Kart.iso`).
4. Clone as dependências (quando necessário):
   - `git clone https://github.com/ran-j/PS2Recomp.git external/PS2Recomp`
   - `git clone https://github.com/hkmodd/ps2-recomp-Agent-SKILL.git external/ps2-recomp-Agent-SKILL`

## Status

Projeto em fase inicial (configuração de workspace, ferramentas e pipeline). Veja `docs/PS2_PROJECT_STATE.md`.

## Licença

O código original deste repositório será licenciado sob a licença definida no arquivo `LICENSE` (a definir/confirmar).  
As dependências em `external/` possuem suas próprias licenças.
