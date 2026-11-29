# Documentação do LogicGates

Mod para **Hytale 0.7.7**, candidata **1.4.0-rc.21**, com Classroom em **SQLite v6**. Circuitos, administração de turmas, atividades versionadas, entregas de áreas e avaliação manual estão implementados. A verificação assistida compara quantidades e tabela verdade sobre a entrega salva; **não atribui nota automaticamente**.

## Por onde começar

| Necessidade | Documento |
| --- | --- |
| Instalar e conhecer o mod | [README do projeto](../README.md) |
| Criar turma, autorizar professor e administrar alunos | [Classroom administrativo](classroom.md) |
| Publicar atividades, entregar áreas e corrigir | [Atividades e entregas](classroom-learning.md) |
| Usar portas, ajuda, tabelas verdade e inspeção | [Ensino e comandos](teaching.md) |
| Encontrar componentes e fabricar na bancada | [Inventário e fabricação](crafting.md) |
| Conferir o estado de aceite e os testes necessários | [Aceite e roteiro únicos](classroom-acceptance.md) e [histórico de validação](validation.md) |

O [documento único de aceite do Classroom](classroom-acceptance.md) concentra o estado atual, as correções e melhorias abertas, os roteiros de cliente, a massa isolada, os critérios de fechamento e as extensões futuras já registradas. Atualizar esse arquivo nas próximas candidatas. [Validação](validation.md) e anexos de evidência conservam a cronologia e os resultados por build, sem manter outro checklist vigente.

## Manutenção e contribuição

| Documento | Quando consultar |
| --- | --- |
| [Regras e arquitetura](architecture.md) | Entender responsabilidades, simulação, persistência e autorização |
| [Desenvolvimento e automação](development.md) | Compilar, testar proporcionalmente à mudança e identificar o arquivo entregue |
| [Arte e arquivos gerados](assets.md) | Editar fontes de arte e regenerar recursos |
| [Desempenho](performance.md) | Reproduzir benchmarks e interpretar seus limites |
| [Compatibilidade Hytale](reference/hytale-074.md) | Consultar a referência histórica da API 0.7.4 e as limitações de Custom UI |
| [Fontes externas](reference/sources.md) | Localizar documentação primária e referências contextualizadas |
| [Changelog](../CHANGELOG.md) | Identificar mudanças por versão |

## Planejamento e registros

| Documento | Finalidade |
| --- | --- |
| [Objetivo educacional e prioridades](roadmap/README.md) | Separar o que existe das extensões futuras |
| [Plano Classroom](roadmap/classroom.md) | Regras aprovadas, incrementos e limites de escopo |
| [Contratos pedagógicos](roadmap/classroom-learning-contracts.md) | Publicações, entregas, correção e verificação assistida |
| [Conexões entre alturas](roadmap/vertical-connections.md) | Proposta ainda não implementada |
| [Revisão de otimização e testes](reviews/2026-10-25-optimization-and-verification.md) | Decisões anteriores sobre custo e verificações proporcionais |
| [Polimento técnico e documental](reviews/2026-10-27-project-polish.md) | Escopo da limpeza rc.16, remoções justificadas e contratos preservados |
| [Viabilidade de logging](reviews/2026-10-26-logging-feasibility.md) | Diagnóstico seletivo proposto, ainda no backlog |
| [Registros de validação](validation.md) e [histórico anterior](history/validation.md) | Resultados por build, com evidências e pendências preservadas |

Guias descrevem o uso atual; planos definem contratos; roteiros e evidências identificam versões específicas. Não interpretar uma pendência histórica como estado atual nem uma aprovação antiga como prova de uma compilação nova. Fontes de autoria ficam em `assets/`, recursos do jogo em `src/main/resources/`; `build/`, caches e mundos locais não são fontes ou documentação mantida.
