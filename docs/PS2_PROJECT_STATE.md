# Estado do Projeto (PS2_PROJECT_STATE)

Este arquivo é a “memória” do projeto. Ele registra o que já foi feito, o que foi validado, e qual é o próximo passo.
Atualize este arquivo sempre que um marco for concluído.

## Identificação
- Jogo: Crash Nitro Kart (PS2)
- ISO de desenvolvimento (local, NÃO versionada): `D:\CNK_Recomp_ps2\developing_and_test_recomp\PUT_YOUR_ISO_HERE\Crash_Nitro_Kart.iso`
- ISO padrão para usuários do repositório: `PUT_YOUR_ISO_HERE/Crash_Nitro_Kart.iso` (o usuário coloca a dele)

## Regras críticas (não quebrar)
- Nunca commitar ISO/ELF/assets extraídos/código gerado do jogo.
- Nunca editar arquivos gerados em `runner/` (quando existirem) — correções entram no runtime/patches.
- Desenvolver primeiro em `D:\CNK_Recomp_ps2\developing_and_test_recomp`, integrar no repositório só o que foi testado e é seguro.
- O repositório deve sempre conter apenas material próprio do projeto + instruções.

## Status atual (fase)
- [x] Workspace separado (desenvolvimento vs repositório)
- [x] ISO de desenvolvimento verificada (presente e legível)
- [x] Dependências clonadas em `external/` (PS2Recomp, ps2-recomp-Agent-SKILL) — local, não versionado
- [x] Repositório GitHub criado/configurado (pendente nesta etapa)
- [ ] Análise inicial do jogo (identificar ELF, entrypoint, módulos, SDK)
- [ ] Primeira recompilação (gerar runner/)
- [ ] Runtime mínimo capaz de iniciar
- [ ] Gráficos (GS) / entrada / áudio

## Ambiente / ferramentas detectadas
- OS: Windows (win32)
- Git: instalado
- GitHub CLI (`gh`): instalado e autenticado como `paralhama`
- Python: `py` / python disponíveis
- Ghidra: `C:\Users\lucas\Tools\ghidra_12.1.4_PUBLIC` (extensão EmotionEngine encontrada)
- JDK: `C:\Users\lucas\Tools\jdk-21.0.13+9`
- PCSX2: `D:\PCSX2`
- PCSX2-MCP: `C:\Users\lucas\Tools\PCSX2-MCP\PCSX2-MCP-v1.0.0-win64\pcsx2-mcp-server\dist\index.js`
- REA MCP: configurado no OpenCode
- PS2Recomp: `repository/external/PS2Recomp` (clonado localmente)
- Skill: `repository/external/ps2-recomp-Agent-SKILL` (clonado localmente)

## Descobertas do jogo (preencher)
- Região/Serial: (a confirmar)
- ELF principal: (a confirmar)
- Entrypoint: (a confirmar)
- Módulos/IRX: (a confirmar)

## Próximo passo concreto
1. Inicializar o repositório Git local em `repository/` e criar o repo público no GitHub `CNK_Recomp_ps2`.
2. Fazer o commit inicial (apenas arquivos seguros).
3. Criar a estrutura de desenvolvimento em `developing_and_test_recomp/` (work/, build/, extracted/, etc.).
4. Identificar o ELF do jogo a partir da ISO (sem extrair assets proprietários para o repo).

## Registro de marcos
- 2026-12-18: Workspace inspecionado. ISO de desenvolvimento verificada. Dependências PS2Recomp e skill clonadas localmente. Estrutura inicial do repositório criada.
