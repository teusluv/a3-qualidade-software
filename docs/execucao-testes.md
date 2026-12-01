# Registro de execução de testes

Preenchido a partir de `relatorio-de-testes-2026-11-18.md`, `relatorio-seguranca.md` e dos arquivos
de `evidencias/`. Cada linha aponta o arquivo que comprova o resultado.

Campos de cada registro: ID do caso, resultado esperado, resultado obtido, status e evidência.
**Status:** Aprovado · Reprovado · Parcial · Bloqueado · Não executado (com o motivo).

**Ambiente:** Linux x86_64 (contêiner) · Python 3.13.18 na execução local (a CI usa o 3.12) ·
**sem navegador gráfico**: o fluxo de tela foi exercitado por requisições HTTP reais, com CSRF,
cookies e sessão · execução de 18/11/2026 (pacote A3, antes do primeiro commit), regressão de
27/11/2026 (commit `39f255b`).

**Resumo:** 15 de 15 casos executáveis aprovados · 2 parciais (CT-14 e CT-15, por falta de
navegador) · 1 fora do escopo (CT-18) · 471 testes automatizados aprovados (execução de 27/11).

## Execução 1 (primeira entrega)

| ID | Tipo | Resultado esperado | Resultado obtido | Status | Evidência |
|---|---|---|---|---|---|
| CT-01 | Sistema | Válidas: acesso liberado. Inválidas: negado, com mensagem genérica. | 401 com a mesma mensagem para senha errada, matrícula inexistente e campos vazios; 5 payloads de SQL injection não autenticam. | Aprovado | `CT-01-03-04-05-fluxo-http.txt`, `SEG-owasp-top10.txt` |
| CT-02 | Sistema | Colaborador na URL de administração: acesso negado. | 403 pela URL `/admin/`; anônimo recebe 302 para o login; evento `acesso_negado` no log. | Aprovado | `CT-05-06-07-08-13-02-14-fluxo-http.txt` |
| CT-05 | Unidade e sistema | A: 7 = 70% Aprovado; 6 = 60% Reprovado. B: 7 Reprovado; 8 Aprovado. | Curso A: 6 acertos = 60% reprovado, 7 = 70% aprovado. Curso B: 7 reprova, 8 aprova. | Aprovado | `CT-01-03-04-05-fluxo-http.txt`, `execucao-completa-verbose.txt` |
| CT-06 | Sistema | Tentativa extra bloqueada; nota final 80% (notas 60, 80, 70). | Notas 60, 80 e 70 gravadas; a 4ª tentativa foi bloqueada; nota final 80%. | Aprovado | `CT-05-06-07-08-13-02-14-fluxo-http.txt` |
| CT-07 | Integração | PDF com todos os campos preenchidos. | Os 6 campos (nome, matrícula, curso, carga horária, data e código) conferidos no texto extraído do PDF. | Aprovado | `CT-07-pdf-campos.txt`, `CT-07-certificado.pdf` |
| CT-08 | Desempenho | Pelo menos 19 de 20 emissões em até 5 s. | 20 de 20 em até 5 s; mediana de 3,3 ms (ambiente local, ressalva A-04). | Aprovado | `CT-08-tempo-emissao.txt` |
| CT-09 | Integração | Emissão negada para reprovado e para atividades incompletas; nenhum PDF. | Mensagem clara, nenhum PDF gerado e evento `emissao_negada` no log. | Aprovado | `CT-09-11-12-fluxo-http.txt` |
| CT-10 | Integração | 100 códigos distintos. | 100 códigos distintos e não sequenciais. | Aprovado | `execucao-completa-verbose.txt` (teste automatizado) |
| CT-11 | Sistema | Autêntico; Certificado não encontrado; validação do campo vazio. | 200 Autêntico · 404 inexistente · 400 campo vazio. | Aprovado | `CT-09-11-12-fluxo-http.txt` |
| CT-12 | Segurança | Sem matrícula, CPF, e-mail ou senha; nome mascarado; entradas tratadas como texto. | Nome mascarado ("Carla M. L."); 4 entradas maliciosas recusadas com 400; nenhum dado pessoal na resposta. | Aprovado | `CT-09-11-12-fluxo-http.txt`, `SEG-owasp-top10.txt` |
| CT-16 | Caixa-branca | Senhas em hash; um log por evento. | Senhas em scrypt, nenhuma em texto puro; 10 tipos de evento registrados na tabela `log`. | Aprovado | `CT-16-banco-logs-e-hash.txt` |
| CT-17 | Unidade | Cobertura de decisão ≥ 80% em `services/avaliacao.py`; testes passam. | 100% de cobertura de ramos em `services/avaliacao.py`; 97% no pacote `app` (execução de 27/11). | Aprovado | `CT-17-cobertura-avaliacao.txt`, `CT-17-cobertura-geral.txt` |

## Execução 2 (entrega final), incluindo regressão

| ID | Tipo | Resultado esperado | Resultado obtido | Status | Evidência |
|---|---|---|---|---|---|
| CT-03 | Sistema | Só cursos aplicáveis; obrigatórios identificados; início do suspenso bloqueado. | Catálogo por setor, obrigatório marcado, curso suspenso não inicia. | Aprovado | `CT-01-03-04-05-fluxo-http.txt` |
| CT-04 | Sistema | Progresso de 50% com 2 de 4 atividades. | Progresso 25% → 50% → 75% → 100%. | Aprovado | `CT-01-03-04-05-fluxo-http.txt` |
| CT-13 | Integração | Conclusões continuam visíveis após arquivar o curso. | Histórico e certificado preservados depois de arquivar. | Aprovado | `CT-05-06-07-08-13-02-14-fluxo-http.txt` |
| CT-14 | Desempenho | Páginas principais em até 3 s (Lighthouse). | **Lighthouse não executado** (sem navegador). Medição parcial: o servidor responde em 1,2 a 2,8 ms. | Parcial | `CT-05-06-07-08-13-02-14-fluxo-http.txt` |
| CT-15 | Acessibilidade | Fluxo só com teclado, em 360 px e em três navegadores. | Checagem estática de 8 páginas, 0 problemas. **Não executados:** teclado de ponta a ponta, 360 px real, Firefox e Edge. | Parcial | `CT-15-acessibilidade-estatica.txt` |
| CT-18 | Sistema | **Não executado:** RF-11 e RF-12 estão fora do escopo do protótipo. | Não se aplica | Não executado | Plano, item de escopo |
| Regressão | Todos | Reexecutar os casos de prioridade alta e os afetados por correções. | Depois das correções D-02 e D-03: 205 testes aprovados (18/11). Em 27/11, a suíte completa (471 testes) passou duas vezes seguidas. | Aprovado | `REG-regressao-apos-correcao.txt`, `relatorio-seguranca.md` (seção 6.3) |
| Segurança (OWASP Top 10) | Segurança | Nenhuma falha que permita entrar sem senha, ver dado alheio, alterar nota ou emitir certificado indevido. | 83 verificações, 80 aprovadas; 3 alertas que dependem de HTTPS ou do servidor de produção. | Aprovado | `SEG-owasp-top10.txt`, `SEG-owasp-top10-apos-correcao.txt` |

## Complemento: conferência independente do repositório (28/11/2026, commit `39f255b`)

Feita pelo autor do código, em outro ambiente: 471 testes aprovados (226 de unidade, 21 de
integração e 224 de sistema), `ruff` sem avisos, `bandit` sem problemas (3 supressões `nosec`
justificadas), `pip-audit` sem vulnerabilidades conhecidas, cobertura de ramos de 97% no pacote e
100% em `avaliacao.py`. Detalhes em `verificacao-do-autor.md`.

## Como gerar as evidências automatizadas

```bash
pytest -v                                    # lista cada teste e o resultado
pytest --cov=app --cov-branch --cov-report=term-missing
pytest --cov=app.services.avaliacao --cov-branch --cov-report=term-missing   # CT-17
ruff check .
bandit -r app
```

Salve a saída em `docs/evidencias/`, com nome começando pelo ID do caso (ex.: `CT-17-cobertura.txt`).
