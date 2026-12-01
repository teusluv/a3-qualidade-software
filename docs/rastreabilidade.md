# Rastreabilidade: requisito → critério → caso de teste → teste automatizado

Fonte: plano da primeira entrega (casos CT-01 a CT-18, critérios CA-01 a CA-17).
A coluna "Teste automatizado" aponta onde o caso está implementado no código. A coluna
"Execução" é preenchida pela equipe em `docs/execucao-testes.md`.

| CT | CA | Requisitos | Nível | Onde está (automatizado) | Complemento manual |
|---|---|---|---|---|---|
| CT-01 | CA-01 | RF-01, RNF-07 | Sistema | `tests/system/test_login.py` | Prints do login válido e inválido |
| CT-02 | CA-02 | RF-01, RNF-06 | Sistema | `tests/system/test_acesso.py` | Print do 403 pela URL `/admin/` |
| CT-03 | CA-03 | RF-02, RF-03, RN-04 | Sistema | `tests/system/test_catalogo_e_progresso.py`, `tests/unit/test_cursos.py` | Print do catálogo e do bloqueio |
| CT-04 | CA-04 | RF-03 | Sistema | `tests/system/test_catalogo_e_progresso.py::test_progresso_de_2_de_4_atividades_e_50_por_cento` | Print do progresso de 50% |
| CT-05 | CA-05 | RF-05, RN-01 | Unidade e sistema | `tests/unit/test_avaliacao.py`, `tests/system/test_avaliacao_fluxo.py` | Prints dos resultados (A e B) |
| CT-06 | CA-06 | RF-06 | Sistema | `tests/system/test_avaliacao_fluxo.py::test_ct06_*` | Print da mensagem de bloqueio |
| CT-07 | CA-07 | RF-07 | Integração | `tests/integration/test_certificado.py::test_ct07_*` | Abrir o PDF e conferir os campos |
| CT-08 | CA-08 | RNF-02 | Sistema (desempenho) | `tests/integration/test_certificado.py::test_ct08_*` | Registrar condições do ambiente (A-04) |
| CT-09 | CA-09 | RN-02 | Integração | `tests/integration/test_certificado.py::test_ct09_*` | Print da emissão negada |
| CT-10 | CA-10 | RF-07, RN-03 | Integração | `tests/integration/test_certificado.py::test_ct10_*`, `tests/unit/test_certificado.py` | Saída do teste |
| CT-11 | CA-11 | RF-08 | Sistema | `tests/system/test_verificacao_publica.py::test_ct11_*` | Prints dos 3 cenários |
| CT-12 | CA-12 | RF-08, RN-03, RNF-07 | Sistema (segurança) | `tests/system/test_verificacao_publica.py::test_ct12_*` | Inspecionar a resposta no navegador (F12) |
| CT-13 | CA-13 | RF-09, RF-10, RN-05 | Integração | `tests/integration/test_certificado.py::test_ct13_*` | Print do histórico após arquivar |
| CT-14 | CA-14 | RNF-01 | Sistema (desempenho) | — (manual) | Relatório do Lighthouse |
| CT-15 | CA-15 | RNF-04, RNF-05 | Sistema | — (manual) | Teclado, 360 px e três navegadores |
| CT-16 | CA-16 | RNF-07 | Caixa-branca, inspeção | `tests/integration/test_certificado.py::test_ct16_*`, `tests/system/test_login.py` | Inspeção do banco (`instance/portal.db`) e do painel de eventos em `/admin/` |
| CT-17 | CA-05 | RF-05 | Unidade, caixa-branca | `tests/unit/test_avaliacao.py` | Relatório `pytest --cov` (≥ 80%) |
| CT-18 | CA-17 | RF-11, RF-12, RN-06 | Sistema | — (fora do escopo do protótipo) | Registrar como não executado, com o motivo |

## Segurança e qualidade (RNF-06, RNF-07, RNF-08)

| Tema | Onde está |
|---|---|
| Hash de senha, sem texto puro | `tests/system/test_login.py`, `tests/integration/test_certificado.py::test_ct16_nenhuma_senha_*` |
| Proteção CSRF | `tests/system/test_sessao_e_csrf.py`, `tests/system/test_fluxo_com_csrf.py` |
| Sessão (cookie, expiração, logout) | `tests/system/test_sessao_e_csrf.py`, `tests/system/test_login.py` |
| SQL injection e XSS | `tests/system/test_login.py`, `tests/system/test_verificacao_publica.py` |
| Controle de acesso por perfil e por dono | `tests/system/test_acesso.py`, `tests/integration/test_certificado.py` |
| Isolamento do banco de teste | `tests/integration/test_banco_e_seed.py` |
| Análise estática | `ruff check .` e `bandit -r app` |

## Administração: cadastro de curso e anexo de material (RF-09 ampliado)

| Função | Onde está (automatizado) |
|---|---|
| Validação do cadastro (nota mínima 70 a 100, datas, código, setor) | `tests/unit/test_cadastro.py` |
| Regras do upload (extensão e assinatura do arquivo) | `tests/unit/test_materiais.py` |
| Cadastro de curso, anexo, download só após iniciar, remoção, limite de 20 MB, perfil | `tests/system/test_cadastro_e_materiais.py` |
| Botões de voltar e login com erro limpando os campos | `tests/system/test_navegacao_e_login.py` |

## Gestão de curso, eventos e banco (25/11)

| Função | Onde está (automatizado) |
|---|---|
| Validação de links, perguntas, atividades e paginação | `tests/unit/test_conteudo.py` |
| Editar dados e código (repetido, nota < 70), excluir (com confirmação e bloqueio por histórico), atividades, perguntas e respostas, links, concluintes | `tests/system/test_gestao_curso.py` |
| Eventos em páginas de 20 (nada apagado) e banco somente leitura (hash oculto, nome de tabela malicioso, perfil) | `tests/system/test_eventos_e_banco.py` |

## Contas de usuário (25/11)

| Função | Onde está (automatizado) |
|---|---|
| Validação de matrícula (só números), nome, setor, perfil e senha | `tests/unit/test_usuarios.py` |
| Criar conta (colaborador e administrador) e a pessoa entrar, matrícula repetida, senha só em hash e fora do log, setor novo, redefinir senha, acesso só do administrador | `tests/system/test_usuarios_admin.py` |

## Situação das contas e troca de senha (25/11)

| Função | Onde está (automatizado) |
|---|---|
| Desativar e reativar (sessão aberta cai, mensagem genérica, histórico e certificado preservados, último administrador protegido), excluir só sem histórico, troca da própria senha, migração de banco antigo | `tests/system/test_contas_situacao_e_senha.py` |
| Regras da troca de senha (senha atual, política, diferente da atual, confirmação) | `tests/unit/test_usuarios.py` |

## Segurança: bloqueio de login e cabeçalhos (D-02 e D-03)

| Função | Onde está (automatizado) |
|---|---|
| Bloqueio por matrícula e por origem, resposta 429 igual para qualquer matrícula, cabeçalhos de segurança em toda resposta | `tests/system/test_seguranca.py` |
| Bateria OWASP Top 10 antes e depois das correções | `docs/evidencias/SEG-owasp-top10.txt`, `SEG-owasp-top10-apos-correcao.txt`; `docs/relatorio-seguranca.md` |
| Regressão após as correções | `docs/evidencias/REG-regressao-apos-correcao.txt` |
