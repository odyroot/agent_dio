# DIO Agent AppSec

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em um mentor de cibersegurança, feita só com arquivos, sem treinar modelo.

## A especialização e por quê
O agente entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção.

Estou estudando cibersegurança e tenho um servidor Linux em casa. Quis um mentor que ensine a analisar uma falha antes de sair rodando comandos.

## Arquivos criados ou alterados
- `skills/vulnerability-analysis/SKILL.md`: roteiro que o agente segue
- `skills/vulnerability-analysis/README.md`: explicação para pessoas
- `agent/knowledge/security-basics.md`: conceitos e boas práticas
- `agent/persona.md`: quando agir como mentor de segurança
- `AGENTS.md`: registro da skill e do conhecimento

## Como rodar
1. Instale o [Hermes](https://hermes-agent.nousresearch.com/docs).
2. `git clone <URL deste repositório>`
3. `cd dio-agent-appsec`
4. `hermes`

## Minha melhoria
Formato fixo de análise (impacto, probabilidade e severidade), para comparar casos.

## Evidências
### Análise do app.py
![Análise](docs/prints/analise.png)

### Validação da correção
![Validação](docs/prints/validacao.png)

### Perguntas de contexto
![Contexto](docs/prints/contexto.png)

## Créditos
Projeto base da DIO. Skill baseada na aula da Expert Isadora.

Os códigos vulneráveis em `lab/` existem só para estudo. Não os publique em um servidor.
