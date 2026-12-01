# Relatório de revisão e inspeção

Inspeção do código feita por pessoa diferente de quem o escreveu: revisão técnica de **24 a
28/11/2026** sobre o commit **`39f255b`**. Os itens abaixo foram conferidos **no código**, com apoio
de `ruff`, `bandit`, `vulture`, `radon`, `pip-audit` e dos testes.

**Inspetores da equipe:** ______________________ · **Confirmação pela equipe em:** ____/____/2026
(os inspetores devem reconferir os itens com ressalva e assinar este relatório).

## 1. Checklist

Marcado `[x]` = conferido no código. "Ressalva" aponta o item de `revisao-de-codigo.md` (R-xx).

### Regras de negócio
- [x] Aprovação usa `>=` e o mínimo do curso nunca fica abaixo de 70% (`services/avaliacao.py`)
- [x] A nota é truncada, não arredondada para cima (testes nos limites 69/70/71 e 79/80/81)
- [x] O limite de tentativas é verificado no servidor, também no envio (`routes/cursos.py`; gravação atômica)
- [x] O certificado só é emitido com atividades concluídas e nota suficiente (`services/certificado.py`)
- [x] A emissão é única por colaborador e curso (`UNIQUE` e transação; teste de concorrência)
- [x] Curso suspenso, arquivado ou fora do período bloqueia só novos inícios (A-08)

### Segurança
- [x] Todas as consultas SQL usam parâmetros. Ressalva R-25: três consultas em `services/banco.py` usam nomes de tabela e coluna lidos do próprio banco, com lista fechada, e há testes com nomes maliciosos
- [x] Senhas só aparecem como hash (`seed_data.py`, `auth.py`; evidência `CT-16-banco-logs-e-hash.txt`)
- [x] Toda rota restrita usa `login_required` ou `perfil_required` (OWASP A01, 14 verificações)
- [x] O colaborador só baixa o próprio certificado (acesso alheio devolve 404)
- [x] A consulta pública devolve o mínimo e valida o formato do código. Ressalva D-01: o código vai na URL
- [x] Os formulários que alteram dados têm token CSRF (OWASP A04/A07)
- [x] Nenhum segredo fixo no código; `SECRET_KEY` vem do ambiente (ou é gerada na partida)
- [x] Os logs não guardam senha nem o que foi digitado no login (OWASP A09)

### Qualidade do código
- [x] Funções pequenas e com uma responsabilidade. Ressalva: complexidade C em `validar_curso` (19), `validar_questao` (12), `emitir_certificado` (12) e `validar_troca_senha` (11), conforme `radon`
- [x] Regras de negócio fora das rotas (`services/`). Ressalva R-10: o catálogo passa funções ao template
- [x] Sem código duplicado ou morto. Ressalva R-07: `QUESTOES_POR_AVALIACAO` em `config.py` não é usada
- [x] Constantes de negócio em `config.py` (inclui os limites do bloqueio de login)
- [x] Mensagens de erro claras e sem detalhes internos. Ressalva R-14: a falha de CSRF mostra a página 400 padrão

### Testes
- [x] Cada regra de negócio tem teste nos valores limite
- [x] Os testes não usam o banco real (`conftest.py`: banco temporário por teste)
- [ ] Os casos CT-01 a CT-17 têm teste ou execução manual. **Parcial:** CT-14 (Lighthouse) e CT-15 (teclado, 360 px e navegadores) não foram executados por falta de navegador

## 2. Achados da inspeção

Os pontos completos estão em `revisao-de-codigo.md` (R-01 a R-33). Os principais, com a situação:

| # | Local | Evidência | Severidade | Recomendação | Defeito? |
|---|---|---|---|---|---|
| 1 | `app/auth.py` (`login`) | Sem limite de tentativas de login (R-01) | Média | Limitar por matrícula e por origem | Sim, **D-02**, corrigido |
| 2 | `app/__init__.py` | Sem cabeçalhos de segurança (R-02) | Média | `after_request` com CSP e demais | Sim, **D-03**, corrigido |
| 3 | `app/routes/usuarios.py` | Contas não podiam ser desativadas (R-27) | Média | Coluna `ativo` e bloqueio no login | Corrigido na inspeção |
| 4 | `app/routes/certificados.py` (`verificar`) | Código do certificado na URL (R-05) | Baixa | Enviar por POST | Sim, **D-01**, aberto (aceito) |
| 5 | `app/services/banco.py` | Visualizador do banco expõe dados pessoais a qualquer administrador (R-22) | Baixa | Restringir e registrar as consultas | Não: decisão de projeto |
| 6 | `app/config.py` | `QUESTOES_POR_AVALIACAO` sem uso (R-07) | Baixa | Usar ou remover | Não |
| 7 | `app/auth.py` | Contadores do bloqueio ficam na memória do processo (R-31) | Baixa | Armazenamento compartilhado em implantação com vários processos | Não: limitação conhecida |

## 3. Análise estática

Execução em 28/11/2026 sobre o commit `39f255b`.

| Ferramenta | Resultado | Local | Classificação | Justificativa |
|---|---|---|---|---|
| ruff | "All checks passed!" | Todo o projeto | Sem aviso | Evidência `estatica-ruff.txt` |
| bandit | "No issues identified" (2.068 linhas) | `app/` | Sem aviso | Evidência `estatica-bandit.txt` |
| bandit | 3 avisos B608 (SQL montado com texto) suprimidos com `nosec` | `app/services/banco.py` linhas 39, 49 e 55 | Aceito | Nomes de tabela e coluna vêm da lista do próprio banco (nunca da URL direta); testes cobrem nomes maliciosos. Reconferir a justificativa (R-25) |
| bandit | 4 mensagens "nosec encountered, but no failed test" | `app/services/banco.py` | Falso positivo | Ruído da ferramenta; o código de saída é 0 |
| pip-audit | "No known vulnerabilities found" | `requirements.txt` | Sem aviso | A versão antiga do `pypdf` foi atualizada (D-09) |
| radon | Complexidade C em 4 funções (11 a 19) | `cadastro.py`, `conteudo.py`, `certificado.py`, `usuarios.py` | Aceito com ressalva | São validações com muitos `if`; testadas nos limites (R-08) |
| vulture | Nada acima de 80% de confiança | `app/` | Sem aviso | Só a constante de R-07, com confiança menor |

## 4. Limitações conhecidas (declaradas pelo autor do código)

São pontos que a equipe já sabe que existem. Servem de roteiro para a inspeção e **não** são
defeitos descobertos por ela; a equipe decide o que classificar como defeito.

- O bloqueio de login existe (3 falhas por matrícula, 10 por origem, bloqueio de 5 minutos), mas os
  contadores ficam na memória: zeram ao reiniciar o servidor e, atrás de um proxy, a "origem" seria
  o IP do proxy. Três erros também travam aquela matrícula por 5 minutos para quem a usa de verdade.
- Sem limitação de requisições na consulta pública; a proteção contra adivinhar o código vem da
  entropia dele (`secrets.token_urlsafe(16)`).
- Sem "esqueci minha senha" por e-mail nem troca obrigatória no primeiro acesso.
- O cookie `Secure` fica desligado no uso local em HTTP (ligar com `SESSION_COOKIE_SECURE=1` em HTTPS).
- A tabela `log` cresce sem limite e sem rotação.
- As "atividades" só são marcadas como concluídas; não há conteúdo rastreado.
- O PDF não tem QR code e a assinatura é ilustrativa.
- O Bootstrap vem de CDN; sem internet a página perde o estilo.
- A medição dos 5 s do certificado vale para o ambiente local (A-04); o SQLite não valida os 500
  acessos simultâneos (RNF-01, fora do escopo).
- "Hoje" usa o relógio do servidor, sem fuso horário.
- A CSP libera `'unsafe-inline'` para estilos (as barras de progresso usam `style=`), mas não para scripts.
- **A confirmar em um navegador:** a CSP tem `object-src 'none'`; em alguns Chrome isso pode impedir
  a exibição do PDF do certificado dentro da página (o download funciona). Ver R-32.
