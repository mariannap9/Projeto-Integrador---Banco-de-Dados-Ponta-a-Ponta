
# Semana 1 — Levantamento de Requisitos e Análise do Problema

## 1. Identificação do Grupo e Cenário Escolhido

| Campo | Informação |
| :--- | :--- |
| **Projeto** | SGEA — Sistema de Gerenciamento de Eventos Acadêmicos |
| **Cenário Escolhido** | Cenário 4: Sistema de eventos acadêmicos |
| **Integrantes** | Layse Teixeira, Luanna Naves de Oliveira, Marcelo Cabral Rodrigues, Marianna Peres Castro |
| **Instituição / Disciplina** | IFTM (Campus Uberlândia Centro) — Banco de Dados |

## 2. Contextualização e Descrição do Problema

### Organização Fictícia
O **Instituto Acadêmico Triângulo Mineiro (IATM)** é uma instituição de ensino superior fictícia que promove anualmente congressos, seminários, workshops e semanas acadêmicas abertos a estudantes, docentes, pesquisadores e comunidade externa. A Coordenação de Eventos do IATM é responsável por planejar a programação, cadastrar palestrantes, gerenciar inscrições e emitir certificados de participação.

### Problema Identificado
Atualmente, a Coordenação controla os dados em planilhas eletrônicas isoladas (uma para inscritos e outra para a programação) e utiliza listas impressas em papel para coleta de assinaturas de presença. Esse processo gera duplicidade cadastral, inconsistências entre listas, dificuldade para contabilizar inscritos confirmados por evento e insegurança na apuração da frequência mínima exigida para certificação.

### Objetivo do Banco de Dados
Centralizar em uma base relacional íntegra todas as informações de eventos, atividades, palestrantes, participantes, inscrições e registros de presença. Com o sistema, a Coordenação poderá consultar instantaneamente o total de inscritos, a ocupação das salas, as atividades com maior adesão e o percentual de frequência de cada participante.

### Informações Armazenadas
- **Eventos:** nome, descrição, data de início, data de fim e local.
- **Atividades:** evento vinculado, título, tipo (palestra, minicurso, mesa-redonda, seminário, workshop), horário de início e término, sala, vagas totais e carga horária.
- **Palestrantes:** nome, e-mail, instituição e atividades conduzidas.
- **Participantes:** nome, e-mail, CPF e instituição.
- **Inscrições:** participante, evento, data/hora de inscrição e situação.
- **Presenças:** atividade, inscrição vinculada, evento e data/hora do registro.

## 3. Requisitos Funcionais

| ID | Requisito Funcional |
| :--- | :--- |
| **RF01** | O sistema deverá permitir cadastrar, consultar e alterar eventos, contendo nome, descrição, data de início, data de fim e local. |
| **RF02** | O sistema deverá permitir cadastrar, consultar e alterar atividades de um evento, contendo título, tipo, data e hora de início e fim, sala, vagas totais e carga horária. |
| **RF03** | O sistema deverá permitir cadastrar palestrantes e associar um ou mais palestrantes a cada atividade. |
| **RF04** | O sistema deverá permitir cadastrar participantes com nome, e-mail, CPF e instituição. |
| **RF05** | O sistema deverá permitir inscrever um participante em um evento, registrando a data/hora e a situação da inscrição. |
| **RF06** | O sistema deverá permitir alterar a situação de uma inscrição entre Confirmada e Cancelada. |
| **RF07** | O sistema deverá permitir registrar a presença de um participante em uma atividade específica do evento em que está inscrito. |
| **RF08** | O sistema deverá permitir consultar o total de inscritos por evento, a participação por atividade, a taxa de ocupação de vagas e a frequência percentual de cada participante. |

## 4. Regras de Negócio

| ID | Regra de Negócio |
| :--- | :--- |
| **RN01** | Todo evento possui obrigatoriamente nome, data de início, data de fim e local, sendo que a data de fim não pode ser anterior à data de início (`data_fim >= data_inicio`). |
| **RN02** | Um evento pode possuir várias atividades, e toda atividade pertence obrigatoriamente a um único evento. |
| **RN03** | O horário de término de uma atividade deve ser posterior ao seu início (`data_hora_fim > data_hora_inicio`), e ambos devem ocorrer dentro do período do evento correspondente. |
| **RN04** | Uma atividade deve possuir pelo menos um palestrante associado, podendo ter vários; um palestrante pode conduzir zero, uma ou várias atividades. |
| **RN05** | Um participante pode se inscrever em vários eventos, e um evento pode receber vários participantes. |
| **RN06** | Um participante pode possuir no máximo uma inscrição por evento (`UNIQUE (participante_id, evento_id)`). |
| **RN07** | Toda inscrição deve possuir uma situação definida, restrita aos valores `'Confirmada'` ou `'Cancelada'`. |
| **RN08** | A presença deve estar vinculada a uma atividade e a uma inscrição com situação `'Confirmada'` pertencentes ao **mesmo evento**. |
| **RN09** | Um participante pode registrar no máximo uma presença por atividade (`UNIQUE (atividade_id, inscricao_id)`). |
| **RN10** | O CPF (11 dígitos numéricos) e o e-mail de cada participante, bem como o e-mail de cada palestrante, são únicos no sistema. |

## 5. Lista Preliminar de Entidades e Atributos

| Entidade | Principais Atributos | Relacionamentos |
| :--- | :--- | :--- |
| **Evento** | id, nome, descrição, data_inicio, data_fim, local | Possui N atividades e recebe N inscrições. |
| **Atividade** | id, evento_id, titulo, tipo, data_hora_inicio, data_hora_fim, sala, vagas_totais, carga_horaria | Pertence a 1 evento; possui N palestrantes e N presenças. |
| **Palestrante** | id, nome, email, instituicao | Conduz N atividades via `Atividade_Palestrante`. |
| **Atividade_Palestrante** | atividade_id, palestrante_id | Entidade associativa que resolve N:N entre Atividade e Palestrante. |
| **Participante** | id, nome, email, cpf, instituicao | Realiza N inscrições. |
| **Inscricao** | id, participante_id, evento_id, data_inscricao, situacao | Vincula 1 participante a 1 evento; possui N presenças. |
| **Presenca** | id, atividade_id, inscricao_id, evento_id, data_hora | Registra comparecimento de 1 inscrição em 1 atividade do mesmo eventO. |

## 6. Perguntas Gerenciais

1. Quantos participantes com inscrição confirmada estão inscritos em cada evento?
2. Quais atividades possuem maior participação presencial?
3. Quais participantes atingiram determinada frequência percentual em um evento?
4. Quais palestrantes conduzem mais atividades nos grandes eventos da instituição?
5. Qual é a taxa de ocupação das vagas de cada atividade em relação à capacidade da sala?
