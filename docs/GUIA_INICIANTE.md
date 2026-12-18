# Guia rápido (para iniciantes)

Este documento explica, em linguagem simples, como este projeto está organizado.

## Duas pastas, dois papéis

- **`repository/`**: é o “projeto oficial”. Só entra aqui o que pode ser publicado no GitHub (código nosso, scripts, docs, configs de exemplo).
- **`developing_and_test_recomp/`**: é a “oficina”. Aqui ficam a ISO, arquivos extraídos, código gerado e testes. Isso **não** vai para o GitHub.

## O que é “recompilação estática” (bem direto)

- O PS2 usa um processador diferente (MIPS). O PC usa outro (x86/ARM).
- A recompilação estática lê o código do jogo (ELF) e gera código C++ equivalente.
- Depois compilamos esse C++ no PC, junto com um “runtime” (uma camada que substitui funções do sistema do PS2).
- Resultado esperado: um executável nativo, sem precisar emular o PS2 inteiro.

## Regra de ouro

Se um arquivo veio do jogo (ISO, ELF, texturas, sons, código gerado a partir do ELF), ele **não** entra no Git.

