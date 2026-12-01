# Registro de defeitos

Registre **somente defeitos reais**, encontrados na execução dos testes, na inspeção ou na
análise estática. Cada defeito tem evidência (saída de comando, relatório, teste automatizado).

## Escalas

**Severidade** (impacto): Crítica (compromete segurança, dados ou o fluxo principal) · Alta
(funcionalidade importante falha) · Média (falha com alternativa) · Baixa (cosmético ou texto).

**Prioridade** (urgência de correção): P1 (corrigir antes da entrega) · P2 · P3.

**Situação:** Aberto · Corrigido · Verificado (reteste e regressão ok) · Rejeitado (não é defeito).

## Resumo (28/11/2026)

| | Críticos | Altos | Médios | Baixos | Total |
|---|---|---|---|---|---|
| Encontrados | 0 | 0 | 3 | 6 | 9 |
| Corrigidos e verificados | 0 | 0 | 3 | 4 | 7 |
| Abertos | 0 | 0 | 0 | 2 | 2 |

Os dois abertos são de baixa severidade: **D-01** (aceito, prioridade P3) e **D-04** (de implantação,
não de código). Nenhum defeito funcional foi encontrado nos casos CT-01 a CT-17.

## Registro

| ID | Título | Onde | Origem | Passos para reproduzir | Esperado × Obtido | Severidade | Prioridade | Evidência | Situação | Correção (commit) | Regressão |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-01 | Código do certificado trafega na URL da verificação | `/verificar` (formulário GET) | Execução de testes (18/11) | Consultar um código em "Verificar certificado" e olhar o log de acesso | Esperado: código fora de URL e de log. Obtido: `GET /verificar?codigo=...` no log do servidor e no histórico do navegador | Baixa | P3 | `evidencias/D-01-codigo-na-url.txt` | Aberto (aceito) | Sem correção; mitigado por `Referrer-Policy: no-referrer`. A correção seria enviar o formulário por POST | Não se aplica |
| D-02 | Login sem proteção contra força bruta | `app/auth.py` | Bateria OWASP (18/11) | Enviar 25 senhas erradas seguidas para a mesma matrícula | Esperado: atraso ou bloqueio. Obtido: 25 tentativas em 1,8 s, sem bloqueio | Média | P1 | `evidencias/SEG-owasp-top10.txt`, `SEG-owasp-top10-apos-correcao.txt` | Verificado | `038be98` e `39f255b` (limites atuais: 3 falhas por matrícula, 10 por origem, bloqueio de 5 min, HTTP 429) | `tests/system/test_seguranca.py`; `REG-regressao-apos-correcao.txt`; 471 testes em 27/11 |
| D-03 | Respostas sem cabeçalhos de segurança | `app/__init__.py` | Bateria OWASP (18/11) | Inspecionar os cabeçalhos de qualquer resposta | Esperado: CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy. Obtido: nenhum presente | Média | P1 | `evidencias/D-03-cabecalhos.txt` | Verificado | `038be98` (cinco cabeçalhos em toda resposta, inclusive 403 e 404) | `tests/system/test_seguranca.py`; `REG-regressao-apos-correcao.txt` |
| D-04 | Servidor anuncia a versão (`Server: Werkzeug/...`) | Servidor de desenvolvimento do Flask | Bateria OWASP (18/11) | Ler o cabeçalho `Server` de qualquer resposta | Esperado: sem versão. Obtido: `Werkzeug/3.1.9 Python/3.13.18` | Baixa | P3 | `relatorio-seguranca.md` (seções 2 e 4) | Aberto (implantação) | Não é do código: em produção, servidor WSGI atrás de proxy que remova o cabeçalho | Não se aplica |
| D-05 | Telas sem botão "Voltar" | Templates de curso, avaliação, histórico, verificação e administração | Execução manual pela equipe (24/11) | Entrar em um curso, abrir a avaliação ou o histórico | Esperado: voltar à tela anterior pela página. Obtido: só pelo menu | Baixa | P3 | Observação da equipe em 24/11 (sem captura) | Verificado | Incluída até `39f255b` | `tests/system/test_navegacao_e_login.py` |
| D-06 | Login com erro mantinha a matrícula digitada | `app/auth.py` | Execução manual pela equipe (24/11) | Entrar com senha errada | Esperado: matrícula e senha limpas. Obtido: matrícula permanecia no campo | Baixa | P3 | Observação da equipe em 24/11 (sem captura) | Verificado | Incluída até `39f255b` | `tests/system/test_navegacao_e_login.py::test_login_com_erro_limpa_matricula_e_senha` |
| D-07 | Sem cadastro de curso nem anexo de material pela interface | Área do administrador | Execução manual pela equipe (24/11) | Procurar onde cadastrar um curso e anexar material | Esperado: o administrador cadastra e anexa. Obtido: cursos só vinham do `seed.py` | Média | P2 | Observação da equipe em 24/11 (lacuna funcional, sem captura) | Verificado | Incluída até `39f255b` | `tests/system/test_cadastro_e_materiais.py` e `tests/system/test_gestao_curso.py` |
| D-08 | Gabarito de demonstração viciado | `app/seed_data.py` | Revisão de código (25/11) | Marcar "B" em todas as questões do curso A | Esperado: reprovar. Obtido: 8 das 10 respostas certas eram "B" (80%, aprovava) | Baixa | P3 | `revisao-de-codigo.md` (seção "Corrigido durante a revisão") | Verificado | Incluída até `39f255b` (respostas redistribuídas; tudo "B" agora dá 20%) | Testes de fluxo passam com o gabarito novo (471 aprovados) |
| D-09 | Dependência de teste com vulnerabilidades conhecidas | `requirements.txt` (`pypdf 5.9.0`) | Análise de dependências com `pip-audit` (25/11) | Rodar `pip-audit -r requirements.txt` | Esperado: sem vulnerabilidades. Obtido: vulnerabilidades conhecidas no `pypdf 5.9.0` (usado só nos testes) | Baixa | P3 | `revisao-de-codigo.md` (seção "Corrigido durante a revisão") | Verificado | Atualizado para `pypdf 7.1.0` | `pip-audit`: "No known vulnerabilities found" (28/11); 471 testes aprovados |

## Regras

- Um defeito por linha; IDs sequenciais (D-01, D-02...).
- Ao corrigir, anote o commit e reexecute o caso que o encontrou **e** os de prioridade alta.
- Defeito rejeitado continua na tabela, com o motivo.
- D-05 a D-07 foram observados em uso pela equipe e não têm captura de tela; a correção e a
  regressão estão comprovadas pelos testes automatizados indicados.
