# Semana 3 — Implementação Física no PostgreSQL / Supabase

## 1. Resumo das Tabelas, Chaves e Restrições Implementadas

A implementação física (`sql/01_criacao.sql`) converte integralmente o modelo lógico relacional da Semana 2 para o PostgreSQL 15+ (hospedado no Supabase), contemplando 7 tabelas, chaves primárias substitutas e compostas, chaves estrangeiras simples e compostas, restrições de domínio (`CHECK`, `UNIQUE`, `NOT NULL`, `DEFAULT`), 2 gatilhos (`TRIGGER`) de integridade de negócio e 2 índices de desempenho[cite: 2, 3].

| Tabela | Chave Primária (PK) | Chaves Estrangeiras (FK) | Restrições Relevantes (`UNIQUE` / `CHECK`) | Política de Exclusão (`ON DELETE`) |
| :--- | :--- | :--- | :--- | :--- |
| `evento` | `id` | - | `chk_evento_datas` (`data_fim >= data_inicio`) | - |
| `atividade` | `id` | `evento_id -> evento(id)` | `uq_atividade_id_evento`, `chk_atividade_horario`, `chk_atividade_vagas`, `chk_atividade_carga`, `chk_atividade_tipo`, `trg_validar_periodo_atividade` | `CASCADE` (remove atividades se o evento for excluído) |
| `palestrante` | `id` | - | `palestrante_email_key` (`UNIQUE`) | - |
| `atividade_palestrante` | `(atividade_id, palestrante_id)` | `atividade_id -> atividade(id)`, `palestrante_id -> palestrante(id)` | Integridade composta da relação N:N | `CASCADE` em atividade; `RESTRICT` em palestrante |
| `participante` | `id` | - | `participante_email_key` (`UNIQUE`), `participante_cpf_key` (`UNIQUE`), `chk_participante_cpf` | - |
| `inscricao` | `id` | `participante_id -> participante(id)`, `evento_id -> evento(id)` | `uq_inscricao_participante_evento`, `uq_inscricao_id_evento`, `chk_inscricao_situacao` | `RESTRICT` (impede excluir participante ou evento com inscrições) |
| `presenca` | `id` | `(atividade_id, evento_id) -> atividade(id, evento_id)`, `(inscricao_id, evento_id) -> inscricao(id, evento_id)` | `uq_presenca_atividade_inscricao`, `trg_validar_presenca_confirmada` | `CASCADE` (remove presenças se a inscrição ou atividade for removida) |

## 2. Justificativa dos Índices Criados

1. **`idx_atividade_evento_id` em `atividade(evento_id)`:** O PostgreSQL cria índices automaticamente apenas para colunas `PRIMARY KEY` e `UNIQUE`. Como consultas de programação, contagem de atividades por evento e cálculo de frequência filtram e agrupam frequentemente por `evento_id`, este índice evita varreduras sequenciais (*Seq Scan*) na tabela `atividade`[cite: 3].
2. **`idx_inscricao_evento_situacao` em `inscricao(evento_id, situacao)`:** Índice composto que acelera relatórios gerenciais de total de inscritos confirmados versus cancelados por evento (Consultas 6, 7 e 11)[cite: 3].

## 3. Registro dos Testes de Integridade

Os 7 testes de integridade estão documentados e prontos para execução no arquivo `sql/04_testes.sql`, validando:
- **Teste 1 (`RN01`):** Bloqueio de evento com data de fim anterior ao início.
- **Teste 2 (`RN03`):** Bloqueio de atividade agendada fora das datas do evento.
- **Teste 3 (`RN10`):** Bloqueio de cadastro de participante com CPF já existente.
- **Teste 4 (`RN06`):** Bloqueio de inscrição duplicada de um mesmo participante no mesmo evento.
- **Teste 5 (`RN08`):** Bloqueio via **chave estrangeira composta** de tentativa de lançar presença unindo uma atividade do Evento 1 a uma inscrição do Evento 2.
- **Teste 6 (`RN08`):** Bloqueio via **trigger** de lançamento de presença para inscrição com situação `'Cancelada'`.
- **Teste 7 (`FK`):** Bloqueio de inserção de atividade vinculada a um `evento_id` inexistente[cite: 1, 2, 3].
