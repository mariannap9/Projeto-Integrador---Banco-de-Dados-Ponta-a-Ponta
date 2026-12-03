# Semana 4: População, Consultas SQL, Testes de Integridade e Apresentação Final

## 1. Identificação do Grupo e Cenário Escolhido

| Campo | Informação |
| ------ | ------ |
| **Projeto** | SGEA — Sistema de Gerenciamento de Eventos Acadêmicos |
| **Cenário Escolhido** | Cenário 4: Sistema de eventos acadêmicos |
| **Integrantes** | Luanna Naves de Oliveira, Marcelo Cabral Rodrigues, Marianna Peres Castro, Layse Teixeira |
| **Instituição / Disciplina** | IFTM (Campus Uberlândia Centro) — Banco de Dados |
| **Etapa** | Semana 4: População, Consultas SQL, Testes e Apresentação Final |

A quarta e última etapa do Projeto Integrador consolida a implementação prática do banco de dados relacional para o Sistema de Gerenciamento de Eventos Acadêmicos (SGEA). O objetivo principal é operacionalizar a base de dados hospedada no PostgreSQL/Supabase, inserindo um conjunto diversificado de dados fictícios coerentes, elaborando um acervo robusto de consultas SQL gerenciais, validando a integridade referencial por meio de testes automatizados com transações controladas e definindo o roteiro estruturado para a apresentação final do projeto.

---

## 2. Parte A — População do Banco de Dados (`02_populacao.sql`)

Para garantir que o banco de dados suporte análises gerenciais realistas, a base foi populada com **86 registros** distribuídos harmonicamente entre as 7 tabelas do sistema. O volume de dados atende com folga ao requisito mínimo de 60 registros, cobrindo cenários de eventos concluídos e em andamento, inscrições confirmadas e canceladas, presenças validadas e atividades com diferentes taxas de ocupação.

### Distribuição Quanti-Qualitativa dos Registros

A tabela a seguir apresenta a síntese da população efetuada por entidade do modelo conceitual/lógico:

| Tabela | Quantidade de Registros | Descrição e Diversidade dos Dados |
| ------ | ------ | ------ |
| `evento` | 4 | Congressos, semanas acadêmicas e workshops com períodos e locais variados. |
| `atividade` | 10 | Palestras, minicursos, mesas-redondas e seminários com cargas horárias diferenciadas. |
| `palestrante` | 8 | Docentes e pesquisadores de diversas instituições (IFTM, UFU, USP, UNICAMP). |
| `atividade_palestrante` | 12 | Associação N:N (atividades com múltiplos palestrantes e palestrantes atuando em múltiplos eventos). |
| `participante` | 15 | Estudantes, docentes e membros da comunidade externa com CPFs e e-mails únicos. |
| `inscricao` | 17 | Histórico de inscrições em eventos, incluindo situações 'Confirmada' e 'Cancelada'. |
| `presenca` | 20 | Registros de frequência presencial vinculados a inscrições confirmadas e atividades vigentes. |
| **Total Geral** | **86** | **Base completa e pronta para execução de consultas e validações de integridade.** |

### Script SQL de Carga Inicial (`02_populacao.sql`)

O script SQL a seguir deve ser executado no editor SQL do Supabase/PostgreSQL após a criação das tabelas efetuada na Semana 3 (`01_criacao.sql`).

```sql
-- ============================================================================
-- SGEA - Sistema de Gerenciamento de Eventos Acadêmicos
-- Script: 02_populacao.sql (Semana 4 - Carga Inicial de Dados)
-- Integrantes: Luanna Naves, Marcelo Cabral, Marianna Peres, Layse Teixeira
-- ============================================================================

BEGIN;

-- 1. POPULAÇÃO DA TABELA: evento (4 registros)
INSERT INTO evento (id, nome, descricao, data_inicio, data_fim, local) VALUES
(1, 'I Simpósio de Tecnologia e Inovação do Triângulo', 'Evento focado em inteligência artificial, computação em nuvem e desenvolvimento web.', '2026-10-10', '2026-10-12', 'Auditório Principal - IFTM Campus Uberlândia Centro'),
(2, 'VIII Semana Acadêmica de Computação (SEACOMP)', 'Semana acadêmica com minicursos práticos, hackathon e palestras técnicas.', '2026-11-03', '2026-11-07', 'Bloco B - Laboratórios de Informática'),
(3, 'Congresso Mineiro de Ciência de Dados', 'Encontro regional de pesquisadores e cientistas de dados da indústria e academia.', '2026-12-01', '2026-12-03', 'Centro de Convenções de Uberlândia'),
(4, 'Workshop de Engenharia de Software e Banco de Dados', 'Workshop focado em modelagem de dados, arquitetura de microsserviços e PostgreSQL.', '2026-12-15', '2026-12-16', 'Miniauditório IFTM');

-- 2. POPULAÇÃO DA TABELA: atividade (10 registros)
INSERT INTO atividade (id, evento_id, titulo, tipo, data_hora_inicio, data_hora_fim, sala, vagas_totais, carga_horaria) VALUES
(101, 1, 'Palestra de Abertura: O Futuro da IA Generativa', 'Palestra', '2026-10-10 09:00:00', '2026-10-10 11:00:00', 'Auditório Principal', 150, 2),
(102, 1, 'Mesa-Redonda: Ética e Regulação de Algoritmos', 'Mesa-redonda', '2026-10-10 14:00:00', '2026-10-10 17:00:00', 'Auditório Principal', 100, 3),
(103, 1, 'Minicurso: Introdução ao Docker e Kubernetes', 'Minicurso', '2026-10-11 08:30:00', '2026-10-11 12:30:00', 'Lab 03', 30, 4),
(104, 2, 'Minicurso: Modelagem de Bancos Relacionais com PostgreSQL', 'Minicurso', '2026-11-03 13:30:00', '2026-11-03 17:30:00', 'Lab 01', 25, 4),
(105, 2, 'Palestra: Carreira em Desenvolvimento Fullstack', 'Palestra', '2026-11-04 10:00:00', '2026-11-04 11:30:00', 'Auditório Principal', 120, 2),
(106, 2, 'Minicurso: Frontend Moderno com React e Tailwind CSS', 'Minicurso', '2026-11-05 08:00:00', '2026-11-05 12:00:00', 'Lab 02', 30, 4),
(107, 3, 'Palestra Magna: Deep Learning Aplicado à Saúde', 'Palestra', '2026-12-01 10:00:00', '2026-12-01 12:00:00', 'Salão Nobre', 200, 2),
(108, 3, 'Seminário de Pesquisa: Mineração de Dados em Redes Sociais', 'Seminario', '2026-12-02 14:00:00', '2026-12-02 18:00:00', 'Sala 204', 50, 4),
(109, 4, 'Minicurso: Otimização de Queries SQL no PostgreSQL', 'Minicurso', '2026-12-15 09:00:00', '2026-12-15 13:00:00', 'Lab 04', 20, 4),
(110, 4, 'Mesa-Redonda: Arquiteturas de TI Orientadas a Eventos', 'Mesa-redonda', '2026-12-16 14:00:00', '2026-12-16 17:00:00', 'Miniauditório', 40, 3);

-- 3. POPULAÇÃO DA TABELA: palestrante (8 registros)
INSERT INTO palestrante (id, nome, email, instituicao) VALUES
(1, 'Dr. Carlos Eduardo Silva', 'carlos.silva@iftm.edu.br', 'IFTM Campus Uberlândia Centro'),
(2, 'Dra. Ana Paula Mendes', 'ana.mendes@ufu.br', 'Universidade Federal de Uberlândia'),
(3, 'Prof. Roberto Alencar', 'roberto.alencar@usp.br', 'Universidade de São Paulo'),
(4, 'Eng. Juliana Costa', 'juliana.costa@techcorp.com', 'TechCorp Inovações'),
(5, 'Dr. Fernando Rocha', 'fernando.rocha@unicamp.br', 'Universidade Estadual de Campinas'),
(6, 'Me. Patricia Lima', 'patricia.lima@iftm.edu.br', 'IFTM Campus Uberlândia Centro'),
(7, 'Dr. Marcelo Tavares', 'marcelo.tavares@inpe.br', 'Instituto Nacional de Pesquisas Espaciais'),
(8, 'Eng. Beatriz Ramos', 'beatriz.ramos@dataworks.io', 'DataWorks Analytics');

-- 4. POPULAÇÃO DA TABELA: atividade_palestrante (12 vínculos)
INSERT INTO atividade_palestrante (atividade_id, palestrante_id) VALUES
(101, 1),
(101, 4), -- Palestra com múltiplos palestrantes
(102, 2),
(102, 3),
(103, 4),
(104, 1), -- Palestrante atuando em múltiplas atividades
(105, 6),
(106, 4),
(107, 5),
(108, 7),
(109, 1),
(110, 8);

-- 5. POPULAÇÃO DA TABELA: participante (15 registros)
INSERT INTO participante (id, nome, email, cpf, instituicao) VALUES
(1, 'Lucas Oliveira Santos', 'lucas.santos@estudante.iftm.edu.br', '11122233344', 'IFTM'),
(2, 'Mariana Ferreira Lima', 'mariana.lima@gmail.com', '22233344455', 'UFU'),
(3, 'Gabriel Souza Ribeiro', 'gabriel.ribeiro@hotmail.com', '33344455566', 'Comunidade Externa'),
(4, 'Camila Rodrigues Alves', 'camila.alves@estudante.iftm.edu.br', '44455566677', 'IFTM'),
(5, 'Rafael Barbosa Mendes', 'rafael.mendes@yahoo.com.br', '55566677788', 'UNIUBE'),
(6, 'Beatriz Castro Martins', 'beatriz.martins@estudante.iftm.edu.br', '66677788899', 'IFTM'),
(7, 'Thiago Almeida Rocha', 'thiago.rocha@outlook.com', '77788899900', 'UFU'),
(8, 'Fernanda Gomez Silva', 'fernanda.gomez@gmail.com', '88899900011', 'Comunidade Externa'),
(9, 'Matheus Duarte Pinto', 'matheus.pinto@estudante.iftm.edu.br', '99900011122', 'IFTM'),
(10, 'Larissa Carvalho Dias', 'larissa.dias@gmail.com', '00011122233', 'UFU'),
(11, 'Rodrigo Nogueira Melo', 'rodrigo.melo@estudante.iftm.edu.br', '12345678901', 'IFTM'),
(12, 'Vanessa Xavier Cardoso', 'vanessa.cardoso@gmail.com', '23456789012', 'Comunidade Externa'),
(13, 'Guilherme Ramos Freitas', 'guilherme.freitas@uora.br', '34567890123', 'UFU'),
(14, 'Isabela Teodoro Vieira', 'isabela.vieira@estudante.iftm.edu.br', '45678901234', 'IFTM'),
(15, 'Felipe Augusto Machado', 'felipe.machado@gmail.com', '56789012345', 'Comunidade Externa');

-- 6. POPULAÇÃO DA TABELA: inscricao (17 registros)
INSERT INTO inscricao (id, participante_id, evento_id, data_inscricao, situacao) VALUES
(1, 1, 1, '2026-09-15', 'Confirmada'),
(2, 2, 1, '2026-09-16', 'Confirmada'),
(3, 3, 1, '2026-09-18', 'Confirmada'),
(4, 4, 1, '2026-09-20', 'Cancelada'),
(5, 5, 1, '2026-09-21', 'Confirmada'),
(6, 6, 2, '2026-10-01', 'Confirmada'),
(7, 7, 2, '2026-10-02', 'Confirmada'),
(8, 8, 2, '2026-10-05', 'Confirmada'),
(9, 9, 2, '2026-10-06', 'Confirmada'),
(10, 10, 2, '2026-10-08', 'Cancelada'),
(11, 1, 2, '2026-10-09', 'Confirmada'), -- Participante 1 em outro evento
(12, 11, 3, '2026-11-10', 'Confirmada'),
(13, 12, 3, '2026-11-12', 'Confirmada'),
(14, 13, 3, '2026-11-15', 'Confirmada'),
(15, 14, 4, '2026-12-01', 'Confirmada'),
(16, 15, 4, '2026-12-02', 'Confirmada'),
(17, 2, 4, '2026-12-03', 'Confirmada');

-- 7. POPULAÇÃO DA TABELA: presenca (20 registros)
INSERT INTO presenca (id, atividade_id, inscricao_id, evento_id, data_hora) VALUES
(1, 101, 1, 1, '2026-10-10 09:05:00'),
(2, 101, 2, 1, '2026-10-10 09:10:00'),
(3, 101, 3, 1, '2026-10-10 09:12:00'),
(4, 101, 5, 1, '2026-10-10 09:15:00'),
(5, 102, 1, 1, '2026-10-10 14:02:00'),
(6, 102, 2, 1, '2026-10-10 14:08:00'),
(7, 103, 1, 1, '2026-10-11 08:31:00'), -- Participante 1 presente em 3 atividades do Evento 1 (100% frequencia)
(8, 104, 6, 2, '2026-11-03 13:32:00'),
(9, 104, 7, 2, '2026-11-03 13:35:00'),
(10, 104, 9, 2, '2026-11-03 13:40:00'),
(11, 104, 11, 2, '2026-11-03 13:42:00'),
(12, 105, 6, 2, '2026-11-04 10:01:00'),
(13, 105, 7, 2, '2026-11-04 10:05:00'),
(14, 106, 6, 2, '2026-11-05 08:05:00'),
(15, 107, 12, 3, '2026-12-01 10:02:00'),
(16, 107, 13, 3, '2026-12-01 10:10:00'),
(17, 108, 12, 3, '2026-12-02 14:05:00'),
(18, 109, 15, 4, '2026-12-15 09:02:00'),
(19, 109, 17, 4, '2026-12-15 09:05:00'),
(20, 110, 15, 4, '2026-12-16 14:01:00');

COMMIT;
```

---

## 3. Parte B — Consultas SQL Gerenciais (`03_consultas.sql`)

A elaboração das consultas SQL tem como propósito responder às perguntas estratégicas da Coordenação de Eventos do IATM/IFTM, além de demonstrar o domínio sobre os construtos da linguagem SQL. As 12 consultas a seguir estão organizadas rigorosamente de acordo com os 5 grupos de requisitos definidos na especificação da Semana 4.

### Resumo da Distribuição das Consultas

| Grupo de Requisito | Qtd. | Recursos Exigidos e Aplicados | Pergunta de Negócio Respondida |
| ------ | ------ | ------ | ------ |
| **Grupo 1: Filtros Básicos** | 3 | `SELECT`, `WHERE`, Operadores Lógicos, `ORDER BY`, `LIKE`. | Filtragem por instituição, atividades por carga horária e período de inscrições. |
| **Grupo 2: Junções** | 3 | `INNER JOIN`, `LEFT JOIN`, Junção de 3+ Tabelas. | Programação detalhada, relatório de presenças e auditoria de inscrições por evento. |
| **Grupo 3: Agregação** | 2 | `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`. | Total de inscritos confirmados por evento e ranking de atividades mais frequentadas. |
| **Grupo 4: Subconsultas** | 2 | Subconsulta Escalar e Subconsulta Relacionada (`IN` / `EXISTS`). | Participantes acima da média de presença e palestrantes atuantes em grandes eventos. |
| **Grupo 5: Negócio Combinado**| 2 | Divisão de agregações, `ROUND`, percentuais e taxa de ocupação. | Frequência percentual individual dos alunos e taxa de ocupação das salas. |

### Script SQL das Consultas (`03_consultas.sql`)

```sql
-- ============================================================================
-- SGEA - Sistema de Gerenciamento de Eventos Acadêmicos
-- Script: 03_consultas.sql (Semana 4 - Consultas SQL Gerenciais)
-- Integrantes: Luanna Naves, Marcelo Cabral, Marianna Peres, Layse Teixeira
-- ============================================================================

-- ----------------------------------------------------------------------------
-- GRUPO 1: SELEÇÃO, FILTROS E ORDENAÇÃO (3 Consultas)
-- ----------------------------------------------------------------------------

-- Consulta 1: Listar participantes com e-mail institucional do IFTM ordenados por nome.
-- Objetivo: Identificar a comunidade discente/docente interna cadastrada no sistema.
SELECT id, nome, email, cpf, instituicao
FROM participante
WHERE email LIKE '%@estudante.iftm.edu.br' OR email LIKE '%@iftm.edu.br'
ORDER BY nome ASC;

-- Consulta 2: Listar minicurso e mesas-redondas com carga horária igual ou superior a 3 horas.
-- Objetivo: Mapear atividades de longa duração para alocação preferencial de salas.
SELECT id, titulo, tipo, carga_horaria, sala, vagas_totais
FROM atividade
WHERE tipo IN ('Minicurso', 'Mesa-redonda') 
  AND carga_horaria >= 3
ORDER BY carga_horaria DESC, titulo ASC;

-- Consulta 3: Listar inscrições realizadas no mês de setembro de 2026 com situação 'Confirmada'.
-- Objetivo: Monitorar o lote antecipado de inscrições para o Simpósio de Tecnologia.
SELECT id, participante_id, evento_id, data_inscricao, situacao
FROM inscricao
WHERE situacao = 'Confirmada'
  AND data_inscricao BETWEEN '2026-09-01' AND '2026-09-30'
ORDER BY data_inscricao ASC;


-- ----------------------------------------------------------------------------
-- GRUPO 2: JUNÇÕES (JOIN, LEFT JOIN, 3+ TABELAS) (3 Consultas)
-- ----------------------------------------------------------------------------

-- Consulta 4 (JOIN simples): Exibir a programação completa dos eventos com dados das atividades.
-- Objetivo: Gerar a grade de programação oficial para divulgação aos participantes.
SELECT 
    e.nome AS evento_nome,
    a.titulo AS atividade_titulo,
    a.tipo AS atividade_tipo,
    TO_CHAR(a.data_hora_inicio, 'DD/MM/YYYY HH24:MI') AS inicio,
    a.sala
FROM evento e
INNER JOIN atividade a ON e.id = a.evento_id
ORDER BY e.data_inicio ASC, a.data_hora_inicio ASC;

-- Consulta 5 (JOIN de 5 tabelas): Listar todos os registros de presença com dados completos.
-- Objetivo: Auditagem e emissão do relatório detalhado de comparecimento às atividades.
SELECT 
    pr.id AS presenca_id,
    par.nome AS participante_nome,
    par.cpf AS participante_cpf,
    e.nome AS evento_nome,
    a.titulo AS atividade_titulo,
    TO_CHAR(pr.data_hora, 'DD/MM/YYYY HH24:MI:SS') AS data_hora_presenca
FROM presenca pr
INNER JOIN inscricao i ON pr.inscricao_id = i.id
INNER JOIN participante par ON i.participante_id = par.id
INNER JOIN atividade a ON pr.atividade_id = a.id
INNER JOIN evento e ON pr.evento_id = e.id
ORDER BY pr.data_hora DESC;

-- Consulta 6 (LEFT JOIN): Listar todos os eventos registrados e a quantidade total de inscrições.
-- Objetivo: Identificar eventos que ainda não receberam inscrições ou possuem baixa procura.
SELECT 
    e.id AS evento_id,
    e.nome AS evento_nome,
    e.local,
    COUNT(i.id) AS total_inscricoes_geral,
    COUNT(CASE WHEN i.situacao = 'Confirmada' THEN 1 END) AS inscricoes_confirmadas
FROM evento e
LEFT JOIN inscricao i ON e.id = i.evento_id
GROUP BY e.id, e.nome, e.local
ORDER BY inscricoes_confirmadas DESC;


-- ----------------------------------------------------------------------------
-- GRUPO 3: AGREGAÇÃO, GROUP BY E HAVING (2 Consultas)
-- ----------------------------------------------------------------------------

-- Consulta 7: Consultar o total de participantes com inscrição 'Confirmada' por evento.
-- Objetivo: Responder à Pergunta Gerencial 1 da Semana 1 ("Quantos participantes por evento?").
SELECT 
    e.nome AS evento,
    COUNT(i.id) AS quantidade_inscritos_confirmados
FROM evento e
INNER JOIN inscricao i ON e.id = i.evento_id
WHERE i.situacao = 'Confirmada'
GROUP BY e.id, e.nome
ORDER BY quantidade_inscritos_confirmados DESC;

-- Consulta 8 (GROUP BY + HAVING): Atividades com maior participação (mínimo de 3 presenças).
-- Objetivo: Responder à Pergunta Gerencial 2 da Semana 1 ("Quais atividades possuem maior participação?").
SELECT 
    a.id AS atividade_id,
    a.titulo AS atividade_titulo,
    e.nome AS evento_nome,
    COUNT(pr.id) AS total_presencas
FROM atividade a
INNER JOIN presenca pr ON a.id = pr.atividade_id
INNER JOIN evento e ON a.evento_id = e.id
GROUP BY a.id, a.titulo, e.nome
HAVING COUNT(pr.id) >= 3
ORDER BY total_presencas DESC;


-- ----------------------------------------------------------------------------
-- GRUPO 4: SUBCONSULTAS E SUBCONSULTA ESCALAR (2 Consultas)
-- ----------------------------------------------------------------------------

-- Consulta 9 (Subconsulta Escalar): Listar atividades cujas presenças superam a média geral de presenças por atividade.
-- Objetivo: Identificar atividades com desempenho de público acima da média do sistema.
SELECT 
    a.titulo AS atividade,
    a.tipo,
    COUNT(pr.id) AS presencas_registradas
FROM atividade a
INNER JOIN presenca pr ON a.id = pr.atividade_id
GROUP BY a.id, a.titulo, a.tipo
HAVING COUNT(pr.id) > (
    -- Subconsulta escalar que calcula a média de presenças por atividade
    SELECT AVG(qtd_presencas)
    FROM (
        SELECT COUNT(id) AS qtd_presencas
        FROM presenca
        GROUP BY atividade_id
    ) AS sub
)
ORDER BY presencas_registradas DESC;

-- Consulta 10 (Subconsulta com IN): Listar palestrantes que conduzem atividades em eventos com mais de 3 atividades.
-- Objetivo: Mapear os docentes/palestrantes atuantes nos grandes congressos da instituição.
SELECT DISTINCT 
    p.nome AS palestrante_nome,
    p.email,
    p.instituicao
FROM palestrante p
INNER JOIN atividade_palestrante ap ON p.id = ap.palestrante_id
WHERE ap.atividade_id IN (
    -- Subconsulta que recupera IDs de atividades pertencentes a eventos grandes
    SELECT a.id
    FROM atividade a
    WHERE a.evento_id IN (
        SELECT evento_id
        FROM atividade
        GROUP BY evento_id
        HAVING COUNT(id) >= 3
    )
)
ORDER BY p.nome ASC;


-- ----------------------------------------------------------------------------
-- GRUPO 5: CONSULTAS DE NEGÓCIO COMBINADAS (2 Consultas)
-- ----------------------------------------------------------------------------

-- Consulta 11: Relatório de Frequência Percentual dos Participantes por Evento.
-- Objetivo: Responder à Pergunta Gerencial 3 da Semana 1 ("Quais participantes atingiram determinada frequência?").
SELECT 
    par.nome AS participante_nome,
    e.nome AS evento_nome,
    COUNT(DISTINCT pr.atividade_id) AS atividades_presentes,
    tot.total_atividades_evento,
    ROUND((COUNT(DISTINCT pr.atividade_id)::NUMERIC / tot.total_atividades_evento::NUMERIC) * 100, 2) AS percentual_frequencia
FROM participante par
INNER JOIN inscricao i ON par.id = i.participante_id
INNER JOIN evento e ON i.evento_id = e.id
INNER JOIN presenca pr ON i.id = pr.inscricao_id
INNER JOIN (
    -- Subconsulta com total de atividades de cada evento
    SELECT evento_id, COUNT(id) AS total_atividades_evento
    FROM atividade
    GROUP BY evento_id
) tot ON e.id = tot.evento_id
WHERE i.situacao = 'Confirmada'
GROUP BY par.id, par.nome, e.id, e.nome, tot.total_atividades_evento
ORDER BY percentual_frequencia DESC, par.nome ASC;

-- Consulta 12: Taxa de Ocupação por Atividade (Presenças Registradas vs Vagas Disponíveis).
-- Objetivo: Avaliar a eficiência na utilização do espaço físico e demanda por novas vagas.
SELECT 
    a.titulo AS atividade_titulo,
    a.sala,
    a.vagas_totais,
    COUNT(pr.id) AS presencas_confirmadas,
    (a.vagas_totais - COUNT(pr.id)) AS vagas_remanescentes,
    ROUND((COUNT(pr.id)::NUMERIC / a.vagas_totais::NUMERIC) * 100, 2) AS taxa_ocupacao_pct
FROM atividade a
LEFT JOIN presenca pr ON a.id = pr.atividade_id
GROUP BY a.id, a.titulo, a.sala, a.vagas_totais
ORDER BY taxa_ocupacao_pct DESC;
```

---

## 4. Parte C — Manipulação de Dados e Testes de Integridade (`04_testes.sql`)

A validação da robustez do banco de dados abrange duas vertentes: a execução e verificação de operações DML básicas (`INSERT`, `UPDATE`, `DELETE`) e a realização de testes de integridade referencial para demonstrar que as restrições (`CHECK`, `UNIQUE`, `FOREIGN KEY` e Triggers) impedem a inserção de dados inconsistentes.

### Script SQL de Testes e Manipulação (`04_testes.sql`)

Para evitar a poluição da base definitiva durante as tentativas controladas de operações inválidas, todos os testes de violação foram encapsulados em blocos de transação com comandos `ROLLBACK`.

```sql
-- ============================================================================
-- SGEA - Sistema de Gerenciamento de Eventos Acadêmicos
-- Script: 04_testes.sql (Semana 4 - Manipulação e Testes de Integridade)
-- Integrantes: Luanna Naves, Marcelo Cabral, Marianna Peres, Layse Teixeira
-- ============================================================================

-- ----------------------------------------------------------------------------
-- PARTE C.1: OPERAÇÕES DE MANIPULAÇÃO DE DADOS (DML) COM VALIDAÇÃO
-- ----------------------------------------------------------------------------

-- 1. OPERAÇÃO DE INSERÇÃO (INSERT)
INSERT INTO participante (id, nome, email, cpf, instituicao) 
VALUES (16, 'Juliana Andrade Paes', 'juliana.paes@estudante.iftm.edu.br', '98765432100', 'IFTM');

-- Validação da inserção:
SELECT * FROM participante WHERE id = 16;

-- 2. OPERAÇÃO DE ATUALIZAÇÃO (UPDATE)
-- Alteração da situação da inscrição do participante 3 no Evento 1 de 'Confirmada' para 'Cancelada'
UPDATE inscricao 
SET situacao = 'Cancelada' 
WHERE id = 3;

-- Validação da atualização:
SELECT id, participante_id, evento_id, situacao FROM inscricao WHERE id = 3;

-- 3. OPERAÇÃO DE EXCLUSÃO (DELETE)
-- Exclusão de um registro de presença isolado (Presença ID = 20)
DELETE FROM presenca 
WHERE id = 20;

-- Validação da exclusão (deve retornar 0 linhas):
SELECT * FROM presenca WHERE id = 20;


-- ----------------------------------------------------------------------------
-- PARTE C.2: TESTES DE INTEGRIDADE REFERENCIAL E REGRAS DE NEGÓCIO
-- (Executados dentro de transações com ROLLBACK para preservar a base)
-- ----------------------------------------------------------------------------

-- TESTE 1: Tentativa de inserir Evento com data_fim anterior à data_inicio (Violação de CHECK RN01)
BEGIN;
-- Deve falhar com erro de Check Constraint
INSERT INTO evento (id, nome, descricao, data_inicio, data_fim, local) 
VALUES (99, 'Evento Inválido', 'Teste de datas', '2026-10-20', '2026-10-10', 'Auditório');
ROLLBACK;


-- TESTE 2: Tentativa de inserir Participante com CPF já existente (Violação de UNIQUE RN10)
BEGIN;
-- Deve falhar pois o CPF '11122233344' pertence ao participante 1
INSERT INTO participante (id, nome, email, cpf, instituicao) 
VALUES (99, 'Participante Duplicado', 'novo.email@gmail.com', '11122233344', 'IFTM');
ROLLBACK;


-- TESTE 3: Tentativa de inserir Inscrição duplicada para o mesmo participante no mesmo evento (Violação de UNIQUE RN06)
BEGIN;
-- Deve falhar pois o participante 1 já possui a inscrição 1 no evento 1
INSERT INTO inscricao (id, participante_id, evento_id, data_inscricao, situacao) 
VALUES (99, 1, 1, '2026-09-25', 'Confirmada');
ROLLBACK;


-- TESTE 4: Tentativa de inserir Presença associando Atividade e Inscrição de eventos DIFERENTES (Violação de FK Composta RN08)
BEGIN;
-- Atividade 101 pertence ao Evento 1. Inscrição 6 pertence ao Evento 2.
-- A restrição de FK composta em presenca (atividade_id, evento_id) obriga o evento_id a ser idêntico.
INSERT INTO presenca (id, atividade_id, inscricao_id, evento_id, data_hora) 
VALUES (99, 101, 6, 1, CURRENT_TIMESTAMP);
ROLLBACK;


-- TESTE 5: Tentativa de inserir Atividade vinculada a Evento inexistente (Violação de FOREIGN KEY)
BEGIN;
-- Deve falhar com erro de chave estrangeira
INSERT INTO atividade (id, evento_id, titulo, tipo, data_hora_inicio, data_hora_fim, sala, vagas_totais, carga_horaria) 
VALUES (999, 9999, 'Atividade Fantasma', 'Palestra', '2026-10-10 10:00:00', '2026-10-10 11:00:00', 'Sala X', 50, 1);
ROLLBACK;
```

---

## 5. Parte D — Roteiro de Apresentação Final (10 Minutos)

Para a defesa do projeto integrador perante a banca examinadora e a turma, o grupo elaborou um roteiro cronometrado detalhando a dinâmica da apresentação de 10 minutos.

```
+-----------------------------------------------------------------------------------+
|                        ROTEIRO DA APRESENTAÇÃO FINAL (10 MIN)                     |
+-------------------+---------------------------------------------------------------+
| Tempo             | Tópico / Conteúdo Abordado                                    |
+-------------------+---------------------------------------------------------------+
| 00:00 - 02:00 min | 1. Problema e Requisitos Principais                           |
|                   |    - Apresentação da equipe e do cenário (SGEA - Cenário 4).  |
|                   |    - Contextualização das dificuldades do IATM com planilhas. |
|                   |    - Principais Requisitos Funcionais e Regras de Negócio.    |
+-------------------+---------------------------------------------------------------+
| 02:00 - 04:00 min | 2. Modelagem Lógica e DER Atualizado                          |
|                   |    - Exibição do Diagrama Entidade-Relacionamento no DrawDB.   |
|                   |    - Resolução da relação N:N (atividade_palestrante).        |
|                   |    - Justificativa das chaves compostas para garantia da      |
|                   |      presença no mesmo evento (RN08).                         |
+-------------------+---------------------------------------------------------------+
| 04:00 - 06:00 min | 3. Estrutura Implementada no Supabase                         |
|                   |    - Demonstração do ambiente PostgreSQL no Supabase.         |
|                   |    - Exibição do schema das tabelas, PKs, FKs e restrições.   |
|                   |    - Destaque para a carga inicial com 86 registros.          |
+-------------------+---------------------------------------------------------------+
| 06:00 - 08:00 min | 4. Execução Prática de Consultas SQL                          |
|                   |    - Execução ao vivo no SQL Editor de 3 consultas chaves:    |
|                   |      a) Consulta 5 (JOIN de 5 tabelas para relatório de presenças)|
|                   |      b) Consulta 8 (GROUP BY + HAVING para atividades populares)  |
|                   |      c) Consulta 11 (Frequência percentual dos alunos).       |
+-------------------+---------------------------------------------------------------+
| 08:00 - 10:00 min | 5. Dificuldades Encontradas, Soluções e Conclusão             |
|                   |    - Desafio da integridade de presença em sub-eventos.       |
|                   |    - Solução adotada (FK composta com evento_id).             |
|                   |    - Considerações finais e encerramento.                     |
+-------------------+---------------------------------------------------------------+
```

---

## 6. Desafio Complementar (Recursos Avançados em SQL)

Em caráter facultativo, o grupo desenvolveu quatro funcionalidades avançadas em SQL para demonstrar o potencial analítico da base de dados e apoiar tomadas de decisão pela gestão acadêmica.

### 1. Consulta com Expressão de Tabela Comum (CTE - `WITH`)

Identificação dos participantes altamente engajados que participaram de mais de 2 atividades no mesmo evento.

```sql
WITH engajamento_participante AS (
    SELECT 
        par.id AS participante_id,
        par.nome AS participante_nome,
        pr.evento_id,
        COUNT(DISTINCT pr.atividade_id) AS total_presencas
    FROM participante par
    INNER JOIN inscricao i ON par.id = i.participante_id
    INNER JOIN presenca pr ON i.id = pr.inscricao_id
    GROUP BY par.id, par.nome, pr.evento_id
)
SELECT 
    ep.participante_nome,
    e.nome AS evento,
    ep.total_presencas,
    'Participante Alta Frequência' AS classificacao
FROM engajamento_participante ep
INNER JOIN evento e ON ep.evento_id = e.id
WHERE ep.total_presencas >= 2;
```

### 2. Criação de Visão Gerencial (`VIEW`) para Relatórios

Visão consolidada para simplificar a consulta de frequência discente sem necessidade de reescrever junções complexas.

```sql
CREATE OR REPLACE VIEW vw_relatorio_frequencia_geral AS
SELECT 
    par.nome AS participante_nome,
    par.email AS participante_email,
    e.nome AS evento_nome,
    COUNT(DISTINCT pr.atividade_id) AS atividades_frequentadas,
    (SELECT COUNT(*) FROM atividade a WHERE a.evento_id = e.id) AS total_atividades_evento
FROM participante par
INNER JOIN inscricao i ON par.id = i.participante_id
INNER JOIN evento e ON i.evento_id = e.id
LEFT JOIN presenca pr ON i.id = pr.inscricao_id
WHERE i.situacao = 'Confirmada'
GROUP BY par.id, par.nome, par.email, e.id, e.nome;

-- Exemplo de utilização da VIEW:
SELECT * FROM vw_relatorio_frequencia_geral WHERE atividades_frequentadas > 0;
```

### 3. Transação Financeira/Inscrição Envolvendo Múltiplas Operações

Transação atômica que registra a inscrição de um participante e já efetua o lançamento automático da presença na palestra de abertura.

```sql
BEGIN;

-- Passo 1: Inserir nova inscrição no Evento 1
INSERT INTO inscricao (id, participante_id, evento_id, data_inscricao, situacao)
VALUES (100, 15, 1, CURRENT_DATE, 'Confirmada');

-- Passo 2: Registrar presença automática na palestra inaugural (Atividade 101)
INSERT INTO presenca (id, atividade_id, inscricao_id, evento_id, data_hora)
VALUES (100, 101, 100, 1, CURRENT_TIMESTAMP);

COMMIT;
```

### 4. Análise de Desempenho de Consulta (`EXPLAIN`)

Avaliação do plano de execução da Consulta 5 (relatório de presenças) para validar a utilização eficiente dos índices primários e estrangeiros pelo otimizador do PostgreSQL.

```sql
EXPLAIN ANALYZE
SELECT pr.id, par.nome, a.titulo, e.nome
FROM presenca pr
INNER JOIN inscricao i ON pr.inscricao_id = i.id
INNER JOIN participante par ON i.participante_id = par.id
INNER JOIN atividade a ON pr.atividade_id = a.id
INNER JOIN evento e ON pr.evento_id = e.id;
```

---

## 7. Estrutura de Arquivos para Entrega Final

Conforme estabelecido nas orientações gerais do projeto integrador, a entrega final via Google Classroom será submetida em uma pasta compactada contendo a seguinte organização:

```
projeto_banco_de_dados/
├── README.md
├── documentacao/
│   ├── requisitos.pdf
│   ├── regras_de_negocio.pdf
│   ├── der.pdf
│   ├── modelo_relacional.pdf
│   └── dicionario_de_dados.pdf
├── sql/
│   ├── 01_criacao.sql
│   ├── 02_populacao.sql
│   ├── 03_consultas.sql
│   └── 04_testes.sql
└── evidencias/
    └── capturas_de_tela/
```

### Ordem de Execução dos Scripts

1. **`01_criacao.sql`**: Cria a estrutura de schemas, tabelas, chaves primárias/estrangeiras e restrições.
2. **`02_populacao.sql`**: Executa a inserção dos 86 registros nas tabelas do sistema.
3. **`03_consultas.sql`**: Executa as 12 consultas SQL de análise gerencial.
4. **`04_testes.sql`**: Realiza os testes DML e as validações de integridade referencial.
