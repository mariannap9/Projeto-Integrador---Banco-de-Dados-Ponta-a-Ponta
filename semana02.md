
## 1. Identificação do Grupo e Cenário

| Campo | Informação |
| :--- | :--- |
| **Projeto** | SGEA — Sistema de Gerenciamento de Eventos Acadêmicos |
| **Cenário Escolhido** | Cenário 4: Sistema de eventos acadêmicos |
| **Integrantes** | Layse Teixeira, Luanna Naves de Oliveira, Marcelo Cabral Rodrigues, Marianna Peres Castro |
| **Instituição / Disciplina** | IFTM (Campus Uberlândia Centro) — Banco de Dados |

---


1. **Unificação de Nomenclatura e Tipos de Dados:** Todos os atributos, tipos e tamanhos entre o DER, o Modelo Lógico, o Dicionário de Dados e os scripts SQL foram padronizados:
   - Todas as chaves primárias substitutas (`id`) e chaves estrangeiras (`*_id`) foram definidas como `INT` (`INTEGER`).
   - Em `atividade`, `carga_horaria` foi padronizada como `NUMERIC(4,1)` (suportando cargas horárias inteiras e fracionadas).
   - Em `inscricao`, `data_inscricao` foi padronizada como `TIMESTAMP` com `DEFAULT CURRENT_TIMESTAMP`.
   - Em `presenca`, o atributo de registro temporal foi padronizado como `data_hora` (`TIMESTAMP` com `DEFAULT CURRENT_TIMESTAMP`), eliminando a divergência anterior com `data_hora_registro`.
2. **Especificação Formal de Unicidade para Chaves Estrangeiras Compostas:** No PostgreSQL, uma chave estrangeira composta exige que as colunas referenciadas possuam restrição `PRIMARY KEY` ou `UNIQUE`. Foram formalizadas as restrições `UNIQUE (id, evento_id)` em `atividade` e `UNIQUE (id, evento_id)` em `inscricao`, viabilizando as chaves estrangeiras compostas em `presenca` e garantindo estruturalmente a **RN08**.
3. **Complementação das Participações Mínimas e Máximas:** Todas as cardinalidades foram explicitadas com notação `(mínima, máxima)`, esclarecendo a obrigatoriedade de associação entre atividades e palestrantes (**RN04**).
4. **Justificativa Formal da Normalização (1FN, 2FN e 3FN):** Documentação detalhada das dependências funcionais e das decisões de normalização.
5. **Revisão da Numeração das Regras de Negócio:** Mapeamento direto e consistente das regras `RN01` a `RN10` definidas na Semana 1 em todas as restrições do dicionário de dados.

---

## 3. Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    EVENTO {
        int id PK "Identificador único do evento"
        varchar nome "Nome oficial do evento"
        text descricao "Descrição e objetivos"
        date data_inicio "Data de início"
        date data_fim "Data de encerramento (>= data_inicio)"
        varchar local "Local ou campus de realização"
    }

    ATIVIDADE {
        int id PK "Identificador único da atividade"
        int evento_id FK "Evento ao qual pertence (UK composta com id)"
        varchar titulo "Título da atividade"
        varchar tipo "Palestra, Minicurso, Mesa-redonda, Seminário, Workshop"
        timestamp data_hora_inicio "Início da atividade"
        timestamp data_hora_fim "Término da atividade (> data_hora_inicio)"
        varchar sala "Sala ou auditório"
        int vagas_totais "Capacidade máxima (> 0)"
        numeric carga_horaria "Duração em horas (> 0)"
    }

    PALESTRANTE {
        int id PK "Identificador único do palestrante"
        varchar nome "Nome completo"
        varchar email UK "E-mail único de contato"
        varchar instituicao "Instituição de vínculo"
    }

    ATIVIDADE_PALESTRANTE {
        int atividade_id PK "FK -> atividade(id)"
        int palestrante_id PK "FK -> palestrante(id)"
    }

    PARTICIPANTE {
        int id PK "Identificador único do participante"
        varchar nome "Nome completo"
        varchar email UK "E-mail único"
        char cpf UK "CPF único (11 dígitos numéricos)"
        varchar instituicao "Instituição de origem"
    }

    INSCRICAO {
        int id PK "Identificador único da inscrição"
        int participante_id FK "FK -> participante(id) (UK com evento_id)"
        int evento_id FK "FK -> evento(id) (UK composta com id)"
        timestamp data_inscricao "Data/hora do registro"
        varchar situacao "Confirmada ou Cancelada"
    }

    PRESENCA {
        int id PK "Identificador único da presença"
        int atividade_id FK "FK composta -> atividade(id, evento_id)"
        int inscricao_id FK "FK composta -> inscricao(id, evento_id)"
        int evento_id FK "Garante mesmo evento entre atividade e inscrição"
        timestamp data_hora "Momento do registro de presença"
    }

    EVENTO ||--|{ ATIVIDADE : "possui (1,1 : 1,N)"
    EVENTO ||--o{ INSCRICAO : "recebe (1,1 : 0,N)"
    PARTICIPANTE ||--o{ INSCRICAO : "efetua (1,1 : 0,N)"
    ATIVIDADE ||--|{ ATIVIDADE_PALESTRANTE : "tem (1,1 : 1,N)"
    PALESTRANTE ||--o{ ATIVIDADE_PALESTRANTE : "conduz (1,1 : 0,N)"
    ATIVIDADE ||--o{ PRESENCA : "registra (1,1 : 0,N)"
    INSCRICAO ||--o{ PRESENCA : "comprova (1,1 : 0,N)"
