# Avaliação dos critérios de aceitação e dos atributos de qualidade

Item da **entrega final (02/12/2026)**: "avaliação de critérios de aceitação e atributos".

**Preenchimento proposto em 28/11/2026**, com base em `relatorio-de-testes-2026-11-18.md`, `relatorio-seguranca.md` e nos arquivos de `evidencias/`. A equipe deve **revisar cada situação** antes de entregar.

**Como usar:** a coluna "Base técnica" diz o que já existe no código e nos testes (fatos).
As colunas **Situação** e **Evidência** são da equipe e só devem ser preenchidas depois de
executar o caso correspondente (`docs/execucao-testes.md`).

**Situação permitida:** Atendido · Atendido em parte · Não atendido · Não avaliado (com o motivo).

## 1. Critérios de aceitação (CA-01 a CA-17)

| CA | Critério (resumo) | Casos | Base técnica (o que existe) | Situação | Evidência |
|---|---|---|---|---|---|
| CA-01 | Login válido libera; inválido ou vazio nega, sem dizer qual campo errou | CT-01 | `auth.py`; `tests/system/test_login.py` | Atendido | `CT-01-03-04-05-fluxo-http.txt`; `SEG-owasp-top10.txt`; `tests/system/test_login.py` |
| CA-02 | Colaborador não acessa a administração, nem pela URL | CT-02 | `perfil_required`; `tests/system/test_acesso.py` | Atendido | `CT-05-06-07-08-13-02-14-fluxo-http.txt`; `tests/system/test_acesso.py` |
| CA-03 | Catálogo por setor, obrigatórios marcados; suspenso/fora do período não inicia | CT-03 | `routes/cursos.py`; `test_catalogo_e_progresso.py` | Atendido | `CT-01-03-04-05-fluxo-http.txt` |
| CA-04 | Progresso correto (2 de 4 = 50%) | CT-04 | `avaliacao.progresso_percentual`; testes de progresso | Atendido | `CT-01-03-04-05-fluxo-http.txt` (25% a 100%) |
| CA-05 | Curso A: 7 aprova, 6 reprova. Curso B: 7 reprova, 8 aprova | CT-05, CT-17 | `services/avaliacao.py`; `tests/unit/test_avaliacao.py` | Atendido | `CT-01-03-04-05-fluxo-http.txt`; `CT-17-cobertura-avaliacao.txt` (100% de ramos) |
| CA-06 | Tentativa extra bloqueada; vale a maior nota | CT-06 | `registrar_tentativa_se_permitida`; `test_avaliacao_fluxo.py` | Atendido | `CT-05-06-07-08-13-02-14-fluxo-http.txt` (60, 80, 70; 4ª bloqueada) |
| CA-07 | PDF com nome, matrícula, curso, carga horária, data e código | CT-07 | `certificado.gerar_pdf`; `test_certificado.py::test_ct07_*` | Atendido | `CT-07-pdf-campos.txt`; `CT-07-certificado.pdf` |
| CA-08 | Certificado em até 5 s em 95% de 20 execuções | CT-08 | teste local de 20 emissões (A-04) | Atendido | `CT-08-tempo-emissao.txt` (20/20 em até 5 s; mediana 3,3 ms; ambiente local, A-04) |
| CA-09 | Reprovado ou com atividades incompletas não emite | CT-09 | `emitir_certificado` valida no servidor | Atendido | `CT-09-11-12-fluxo-http.txt` |
| CA-10 | 100 emissões sem código repetido | CT-10 | `secrets` + `UNIQUE`; `test_ct10_*` | Atendido | `execucao-completa-verbose.txt` (100 códigos distintos) |
| CA-11 | Código válido: Autêntico; inexistente: não encontrado | CT-11 | `routes/certificados.py::verificar` | Atendido | `CT-09-11-12-fluxo-http.txt` |
| CA-12 | Consulta sem dados pessoais; entradas maliciosas como texto | CT-12 | `mascarar_nome`; `test_verificacao_publica.py` | Atendido | `CT-09-11-12-fluxo-http.txt`; `SEG-owasp-top10.txt` (A03) |
| CA-13 | Arquivar mantém o histórico | CT-13 | `listar_historico`; `test_ct13_*` | Atendido | `CT-05-06-07-08-13-02-14-fluxo-http.txt` |
| CA-14 | Páginas em até 3 s | CT-14 | **sem medição formal (Lighthouse)** | Atendido em parte | Lighthouse **não executado** (sem navegador). Servidor responde em 1,2 a 2,8 ms (`CT-05-06-...-14`) |
| CA-15 | Só teclado, 360 px e três navegadores | CT-15 | 360 px e axe-core verificados no Chromium; **teclado completo e outros navegadores não** | Atendido em parte | `CT-15-acessibilidade-estatica.txt` (0 problemas em 8 páginas); teclado completo e outros navegadores **não executados** |
| CA-16 | Senhas em hash; logs de login, avaliação e emissão | CT-16 | `services/logs.py`; `test_ct16_*` | Atendido | `CT-16-banco-logs-e-hash.txt` |
| CA-17 | Gestor, relatório e aviso de vencimento | CT-18 | **não implementado** | Não avaliado: fora do escopo do protótipo (RF-11 e RF-12) | Plano, item de escopo |

## 2. Atributos de qualidade

| Atributo | O que o protótipo faz (fatos) | O que ainda não foi medido | Avaliação da equipe | Evidência |
|---|---|---|---|---|
| Funcionalidade | Nota, aprovação, certificado e verificação implementados e testados; cobertura de ramos de 100% em `services/avaliacao.py` | Execução independente pela equipe | Atendido | 471 testes aprovados; 14 dos 16 critérios atendidos; CT-01 a CT-13, CT-16 e CT-17 aprovados |
| Confiabilidade | Histórico preservado ao arquivar; emissão única (transação + `UNIQUE`); limite de tentativas atômico | Disponibilidade de 99,5% (SQLite local, sem medição) | Atendido em parte | Histórico preservado ao arquivar (CT-13); emissão e tentativas atômicas. A disponibilidade de 99,5% não foi medida (SQLite local) |
| Usabilidade | Interface responsiva (Bootstrap); 360 px sem rolagem lateral; 0 violações no axe-core em 18 páginas, botões de voltar nas telas (ambiente do autor) | Lighthouse; fluxo inteiro só com teclado; teste com usuários | Atendido em parte | Checagem estática de acessibilidade sem problemas (`CT-15-acessibilidade-estatica.txt`); Lighthouse, teclado completo e teste com usuários não foram feitos |
| Eficiência | Teste local de 20 emissões (CT-08); login carregou em cerca de 0,1 s no ambiente do autor | Lighthouse (CT-14); carga de 500 acessos (RNF-01, fora do escopo) | Atendido | Emissão em 3,3 ms de mediana contra a meta de 5 s (`CT-08-tempo-emissao.txt`); carga de 500 acessos fora do escopo (RNF-01) |
| Manutenibilidade | Regras em `config.py`; `services/` sem Flask; ruff e bandit sem avisos; 471 testes | Métricas formais; os pontos de melhoria estão em `docs/revisao-de-codigo.md` | Atendido | `ruff`, `bandit` e `pip-audit` sem avisos; 97% de cobertura de ramos; regras em `services/`; 33 pontos de melhoria mapeados em `revisao-de-codigo.md` |
| Portabilidade | Verificado no Chromium, Python 3.12, Linux | Firefox, Edge, Windows, Python 3.11, celular real | Atendido em parte | Testes aprovados em Python 3.12 (CI) e 3.13 (local), em Linux; Windows, Firefox, Edge e Python 3.11 não confirmados |
| Segurança | Hash de senha, CSRF, sessão com HttpOnly/SameSite/expiração, perfil e dono verificados no servidor, SQL parametrizado, escape automático, logs sem senha, `pip-audit` sem vulnerabilidades | Bloqueio de força bruta, cabeçalhos de segurança e teste de invasão (ver revisão do código) | Atendido | Bateria OWASP: 83 verificações, 80 aprovadas; D-02 e D-03 corrigidos e verificados; 3 alertas dependem de HTTPS ou do servidor de produção (`relatorio-seguranca.md`) |

## 3. Metas do projeto

| Meta | Leitura para o protótipo | Evidência |
|---|---|---|
| M-01: certificado em até 5 s, no lugar de 15 a 30 dias | Demonstrável pelo CT-08 (ambiente local) | Atingida: 20 de 20 emissões em até 5 s, mediana de 3,3 ms (`CT-08-tempo-emissao.txt`) |
| M-02: conformidade nos registros de treinamentos obrigatórios | O protótipo mostra o mecanismo (histórico + certificado verificável); a conformidade em si é organizacional e não é medida aqui | Mecanismo demonstrado (CT-13, CT-11); a conformidade organizacional não é medida pelo protótipo |

## 4. Conclusão

Resumo: **14 de 16 critérios atendidos** (CA-01 a CA-13 e CA-16) · **2 em parte** (CA-14 e CA-15, por
falta de navegador) · **CA-17 fora do escopo**.

Atributos: 4 atendidos (funcionalidade, eficiência, manutenibilidade e segurança) e 3 em parte
(confiabilidade, usabilidade e portabilidade).

Principais riscos que permanecem: Lighthouse e teclado completo não executados; teste em outros
navegadores e no Windows; D-01 (código na URL) e D-04 (cabeçalho do servidor) abertos; contadores do
bloqueio de login em memória; SQLite sem validação de carga (RNF-01 fora do escopo).
