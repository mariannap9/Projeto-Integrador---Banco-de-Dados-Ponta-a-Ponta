# SGEA — Sistema de Gerenciamento de Eventos Acadêmicos

Projeto Integrador da disciplina de **Banco de Dados** desenvolvido pelo grupo do **IFTM — Campus Uberlândia Centro**, referente ao **Cenário 4 — Sistema de eventos acadêmicos**.

## Integrantes do Grupo
- Layse Teixeira
- Luanna Naves de Oliveira
- Marcelo Cabral Rodrigues[cite: 1, 2, 3]
- Marianna Peres Castro[cite: 1, 2, 3]

## Finalidade do Projeto
O SGEA centraliza o gerenciamento de eventos acadêmicos (congressos, seminários, workshops e semanas acadêmicas) promovidos pelo Instituto Acadêmico Triângulo Mineiro (IATM), eliminando controles manuais em planilhas dispersas[cite: 1, 3]. O banco de dados relacional implementado no **PostgreSQL (Supabase)** controla eventos, atividades, palestrantes, participantes, inscrições e registros de presença, assegurando integridade referencial rigorosa por meio de chaves estrangeiras compostas e restrições de domínio[cite: 1, 2, 3].

## Estrutura do Repositório

```text
projeto_banco_de_dados/
├── README.md
├── documentacao/
│   ├── semana01_requisitos.md
│   ├── semana02_modelagem_e_dicionario.md
│   ├── semana03_implementacao_fisica.md
│   └── semana04_operacao_e_consultas.md
├── sql/
│   ├── 01_criacao.sql
│   ├── 02_populacao.sql
│   ├── 03_consultas.sql
│   └── 04_testes.sql
└── evidencias/
    └── capturas_de_tela/
