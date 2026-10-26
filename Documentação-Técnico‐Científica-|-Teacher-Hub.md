<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teacher Hub — Documentação Técnico-Científica</h1>
<p><strong>Módulo de Autenticação, Criptografia, Conformidade com a LGPD e Auditoria</strong></p>

  |  
-- | --
Projeto | Teacher Hub (Projeto Integrador) — Release 1.5
Equipe | Igor Thebas Souza Santos; Maria Fernanda da Silva Pires; Uriel Erick Menezes de Oliveira
Disciplina / Professor | Projeto Integrador / Trabalho de Graduação em Engenharia de Software — Fabiano Bezerra Menegidio
Instituição | UMC - Universidade de Mogi das Cruzes
Repositório | https://github.com/mafesilvapires/Projeto-Integrador
Aplicação publicada | teacherhub-ttff.onrender.com


<h2>Apêndice B — Comandos úteis</h2>
<pre><code class="language-bash">pip install -r requirements.txt
python manage.py migrate
python manage.py verify_logs
</code></pre></body></html><!--EndFragment-->
</body>
</html># Teacher Hub — Documentação Técnico-Científica

**Módulo de Autenticação, Criptografia, Conformidade com a LGPD e Auditoria**

| | |
|---|---|
| **Projeto** | Teacher Hub (Projeto Integrador) — Release 1.5 |
| **Equipe** | Igor Thebas Souza Santos; Maria Fernanda da Silva Pires; Uriel Erick Menezes de Oliveira |
| **Disciplina / Professor** | Projeto Integrador / Trabalho de Graduação em Engenharia de Software — Fabiano Bezerra Menegidio |
| **Instituição** | UMC - Universidade de Mogi das Cruzes |
| **Repositório** | https://github.com/mafesilvapires/Projeto-Integrador |
| **Aplicação publicada** | teacherhub-ttff.onrender.com |

**Legenda:** ✅ implementado · ⚠️ parcial (ver observação) · ❌ não implementado

---

## 0. Resumo Científico

O Teacher Hub é uma plataforma web voltada à rotina de professores, desenvolvida como Projeto Integrador. Este trabalho documenta o módulo de segurança e privacidade da release 1.5, cujo objetivo é proteger o acesso dos usuários e os dados pessoais tratados, em conformidade com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018). A aplicação foi implementada em Python com o framework Django e banco de dados MySQL, e a documentação foi elaborada a partir da análise direta do código-fonte, relacionando cada mecanismo aos requisitos de segurança estabelecidos. As senhas são armazenadas com PBKDF2-HMAC-SHA256, 600.000 iterações e salt individual. A autenticação ocorre em duas etapas: credenciais seguidas de senha de uso único baseada em tempo (TOTP, RFC 6238), cujo segredo é cifrado em repouso com Fernet (AES-128-CBC com HMAC-SHA256). O sistema limita tentativas de login com a biblioteca django-axes (cinco falhas), expira sessões em 900 segundos e implementa recuperação de senha com token de uso único e validade de 3.600 segundos. Em produção, o tráfego é redirecionado para HTTPS, com HSTS e cookies seguros. Eventos de autenticação são registrados em arquivo e em tabela de auditoria com encadeamento de hashes HMAC-SHA256, verificável por comando dedicado. Quanto à LGPD, a plataforma registra o consentimento com data, permite sua revogação, a consulta, a exportação em CSV e a exclusão da conta pelo titular. Os testes realizados confirmaram o funcionamento dos mecanismos e evidenciaram limitações remanescentes, tratadas como riscos residuais.

**Palavras-chave:** autenticação em dois fatores; PBKDF2; criptografia em repouso; LGPD; auditoria de logs.

---

## 1. Visão Geral do Sistema

O Teacher Hub é uma plataforma de gestão voltada ao professor. O objetivo geral é centralizar atividades da rotina docente (turmas, avaliações, banco de questões, correção, planejamento e relatórios).

**Escopo da release 1.5:** cadastro, login, logout, 2FA (TOTP), recuperação e alteração de senha, central de privacidade (LGPD) e log de auditoria com integridade. As funcionalidades de gestão (turmas, avaliações etc.) não fazem parte desta release; esta documentação cobre apenas os módulos implementados.

**Stack tecnológica**

| Camada | Tecnologia |
|---|---|
| Linguagem / framework | Python, Django 6.1 |
| Front-end | Templates Django, HTML5, CSS3, JavaScript |
| Banco de dados | MySQL |
| Autenticação / 2FA | `django.contrib.auth`, PyOTP, qrcode |
| Força bruta | django-axes |
| Criptografia | cryptography (Fernet) |
| Servidor / estáticos | gunicorn, whitenoise |
| E-mail | SMTP com TLS |
| Hospedagem | Render |

**Ambientes:** o `settings.py` usa a variável `APP_STATE`. Com `APP_STATE=True` (produção) ativam-se HTTPS, HSTS e cookies seguros; caso contrário (desenvolvimento) essas proteções ficam desligadas.

---

## 2. Arquitetura

**Arquitetura em três camadas: cliente (navegador e app autenticador), aplicação (Django, django-axes, WhiteNoise, SMTP) e dados/segurança (MySQL, `logs/acesso.log`, variáveis de ambiente).**

| Componente | Responsabilidade |
|---|---|
| `config_app` | Configurações, rotas raiz e hasher de senha personalizado |
| `authenticate_user` | Cadastro, login, 2FA, QR Code, logout, recuperação de senha, criptografia do segredo TOTP e log de integridade |
| `compliance` | Central de privacidade: consulta, consentimento, exportação CSV e exclusão de conta |
| `axes` | Contagem de falhas de login e bloqueio |

Figura 1 — Diagrama de arquitetura do Teacher Hub

<img width="1222" height="302" alt="Diagrama de Arquitetura Visual _ Visão C4" src="https://github.com/user-attachments/assets/b06f933d-0221-43af-9154-3366a82ec8df" />


---

## 3. Ativos

| ID | Ativo | Onde reside | Proteção |
|---|---|---|---|
| A1 | Senha do usuário | `auth_user.password` | Hash PBKDF2-SHA256 com salt |
| A2 | Segredo TOTP | `PerfilTOTP.secret` | Cifrado com Fernet |
| A3 | Dados pessoais (nome, e-mail) | `auth_user` | Controle de acesso por sessão |
| A4 | Consentimentos | `PerfilTOTP` | Controle de acesso por sessão |
| A5 | Sessão autenticada | Cookie + `django_session` | Expiração de 900 s; cookie `Secure` |
| A6 | Token de recuperação | Link no e-mail | HMAC, expiração e invalidação após uso |
| A7 | Logs de auditoria | `acesso.log` e `IntegridadeLog` | Cadeia HMAC-SHA256 (tabela) |
| A8 | Chaves e segredos | Variáveis de ambiente | `.env` no `.gitignore` |
| A9 | Disponibilidade do login | Aplicação | Bloqueio por tentativas (axes) |

---

## 4. Autenticação e Gestão de Credenciais

### 4.1 Armazenamento de senhas

`PASSWORD_HASHERS` contém apenas `CustomPBKDF2PasswordHasher`, subclasse do hasher do Django com 600.000 iterações (PBKDF2-HMAC-SHA256).

```python
# config_app/hashers.py
class CustomPBKDF2PasswordHasher(PBKDF2PasswordHasher):
    iterations = 600_000
```

O Django gera um salt aleatório por senha e grava tudo no campo `password` no formato `pbkdf2_sha256$600000$<salt>$<hash>`.

**Justificativa:** PBKDF2 é padronizado (RFC 8018, NIST SP 800-132) e 600.000 iterações é o mínimo recomendado pelo OWASP Password Storage Cheat Sheet para PBKDF2-HMAC-SHA256, equilibrando resistência a ataques offline e tempo de resposta do login.

![[Figura 2 — Senhas em PBKDF2 com salts diferentes](https://claude.ai/chat/imagens/fig02-hash-banco.png)](imagens/fig02-hash-banco.png)

### 4.2 Cadastro

O cadastro coleta nome completo, e-mail, senha e aceite dos termos (mais o aceite opcional de comunicações). O e-mail é normalizado e verificado quanto à unicidade; o `username` interno é um UUID, não o e-mail. Os validadores de senha do Django estão configurados, mas **não são chamados no cadastro** (ver L3).

### 4.3 Autenticação em dois fatores (TOTP)

1. No cadastro, `pyotp.random_base32()` gera o segredo, que é cifrado e gravado em `PerfilTOTP.secret`.
2. A rota `/auth/qrcode/<username>/` decifra o segredo e exibe o QR Code para o app autenticador.
3. No login, o código de 6 dígitos é validado com `pyotp.TOTP(secret).verify(codigo)` (30 s por intervalo).

### 4.4 Fluxo de autenticação

1. `POST /auth/login/` com e-mail e senha. Em caso de falha: evento `LOGIN_FALHA` e mensagem genérica.
2. Senha correta: evento `LOGIN` e gravação de `pre_2fa_user_id` na sessão. **O usuário ainda não está autenticado.**
3. `/auth/verificar-2fa/`: sem `pre_2fa_user_id`, retorna "Sessão expirada".
4. Código correto: `auth_login` cria a sessão autenticada, registra `MFA_APROVADO` e redireciona para `/auth/plataforma`.
5. Código incorreto: registra `MFA_FALHA` e retorna à tela do código.
6. Logout: registra `LOGOUT` e executa `auth_logout`.

![[Figura 3 — Fluxograma da autenticação (senha + TOTP)](https://claude.ai/chat/imagens/fig03-fluxo-login-2fa.jpg)](imagens/fig03-fluxo-login-2fa.jpg)

### 4.5 Sessões e força bruta

| Parâmetro | Valor |
|---|---|
| `SESSION_COOKIE_AGE` | 900 s (15 min) |
| `SESSION_EXPIRE_AT_BROWSER_CLOSE` | `True` |
| `SESSION_COOKIE_SECURE` | `True` em produção |
| `AXES_FAILURE_LIMIT` | 5 falhas |
| `AXES_COOLOFF_TIME` | 1 hora |
| `AXES_LOCKOUT_PARAMETERS` | usuário e IP |

Após 5 falhas de senha, o django-axes bloqueia novas tentativas por 1 hora (usuário/IP). O bloqueio atua apenas na etapa de senha (ver L2).

### 4.6 Requisitos 1.1 a 1.12

| Nº | Requisito | Situação |
|---|---|---|
| 1.1 – 1.4 | Hash seguro, custo justificado, salt único, armazenamento correto | ✅ |
| 1.5 – 1.6 | 2FA implementado e validado após a autenticação primária | ✅ |
| 1.7 | Fluxo documentado | ✅ |
| 1.8 | Evidências funcionais | ✅ (Figs. 5 a 8) |
| 1.9 – 1.10 | Expiração de sessão e invalidação no logout | ✅ |
| 1.11 | Proteção contra força bruta | ⚠️ Só na etapa de senha |
| 1.12 | Justificativas técnicas | ✅ |

![[Figura 5 — Cadastro e QR Code](https://claude.ai/chat/imagens/fig05-tela-cadastro-qrcode.png)](imagens/fig05-tela-cadastro-qrcode.png)

![[Figura 6 — Verificação 2FA (sucesso e falha)](https://claude.ai/chat/imagens/fig06-tela-2fa.png)](imagens/fig06-tela-2fa.png)

![[Figura 7 — Bloqueio por força bruta (django-axes)](https://claude.ai/chat/imagens/fig07-bloqueio-axes.png)](imagens/fig07-bloqueio-axes.png)

![[Figura 8 — Sessão expirada e logout](https://claude.ai/chat/imagens/fig08-sessao-logout.png)](imagens/fig08-sessao-logout.png)

---

## 5. Recuperação de Senha

**Fluxo:**
1. O usuário informa o e-mail em `/auth/password_reset/`; o sistema registra `SOLICITACAO_RECUPERACAO_SENHA` e envia o link se o e-mail existir (a resposta na tela é sempre a mesma).
2. O link `/auth/reset/<uidb64>/<token>/` leva ao formulário de nova senha.
3. Token válido e senha aceita: `REDEFINICAO_DE_SENHA_SUCEDIDA`. Senha rejeitada: `REDEFINICAO_SENHA_FALHA`.
4. Token inválido ou expirado: mensagem "O link de redefinição de senha é inválido ou já expirou".

**Token:** gerador padrão do Django, HMAC-SHA256 com a `SECRET_KEY`, validade de 3.600 s (`PASSWORD_RESET_TIMEOUT`). Como o hash da senha entra no cálculo, a troca de senha invalida o link já usado, sem necessidade de guardar o token em banco.

| Nº | Requisito | Situação |
|---|---|---|
| 2.1 – 2.5 | Recuperação, token seguro, expiração, invalidação após uso, falha em token expirado | ✅ |
| 2.6 | Log da solicitação | ✅ |
| 2.7 | Log de sucesso/falha | ⚠️ Acesso com link inválido não gera log |

![[Figura 10 — E-mail de recuperação](https://claude.ai/chat/imagens/fig10-email-recuperacao.png)](imagens/fig10-email-recuperacao.png)

![[Figura 11 — Link inválido ou expirado](https://claude.ai/chat/imagens/fig11-token-expirado.png)](imagens/fig11-token-expirado.png)

![[Figura 12 — Logs da recuperação](https://claude.ai/chat/imagens/fig12-logs-recuperacao.png)](imagens/fig12-logs-recuperacao.png)

---

## 6. Criptografia e Comunicação Segura

### 6.1 Visão geral

| Dado / canal | Técnica |
|---|---|
| Senhas | PBKDF2-HMAC-SHA256, 600.000 iterações, salt por senha |
| Segredo TOTP em repouso | Fernet (AES-128-CBC + HMAC-SHA256) |
| Token de recuperação | HMAC-SHA256 com `SECRET_KEY` |
| Integridade dos logs | HMAC-SHA256 encadeado |
| Tráfego cliente ↔ aplicação | HTTPS (TLS) em produção |
| Envio de e-mail | SMTP com TLS |

### 6.2 Criptografia em repouso

O segredo TOTP precisa ser recuperável (o servidor recalcula o código esperado), por isso é cifrado de forma reversível com Fernet, construção de alto nível que evita erros de parametrização. A chave vem da variável `CHAVE_CRIPTOGRAFIA`. Nome, e-mail e consentimentos ficam sem criptografia em nível de aplicação, protegidos por controle de acesso.

### 6.3 Proteção das chaves

`DJANGO_SECRET`, `CHAVE_CRIPTOGRAFIA`, `LOG_INTEGRITY_KEY` e credenciais de banco e SMTP são lidos de variáveis de ambiente; `.env` está no `.gitignore`. Em produção, as variáveis ficam configuradas no painel do provedor de hospedagem. Não há rotação de chaves nem cofre de segredos (ver L13).

### 6.4 HTTPS

Com `APP_STATE=True`:

| Parâmetro | Valor |
|---|---|
| `SECURE_SSL_REDIRECT` | `True` (HTTP → HTTPS) |
| `SECURE_PROXY_SSL_HEADER` | `HTTP_X_FORWARDED_PROTO` |
| `SESSION_COOKIE_SECURE` / `CSRF_COOKIE_SECURE` | `True` |
| `SECURE_HSTS_SECONDS` | 3600, com subdomínios e preload |
| `DEBUG` | `False` |

Em produção, o TLS é terminado pelo provedor de hospedagem, e a aplicação reconhece HTTPS pelo cabeçalho do proxy. O bloqueio de conexões não seguras é feito por redirecionamento, reforçado por HSTS e cookies `Secure`.

### 6.5 Requisitos 3.1 a 3.8

| Nº | Requisito | Situação |
|---|---|---|
| 3.1 – 3.2 | HTTPS e bloqueio de conexões não seguras | ✅ |
| 3.3 | Evidência de tráfego cifrado | ✅ (Figs. 13 e 14) |
| 3.4 | Dados sensíveis cifrados em repouso | ⚠️ Segredo TOTP cifrado e senhas em hash; demais dados sem cifra de aplicação |
| 3.5 | Algoritmo adequado | ✅ |
| 3.6 | Chaves protegidas | ⚠️ Em variáveis de ambiente, sem rotação |
| 3.7 – 3.8 | Estratégia e justificativa documentadas | ✅ |

![[Figura 13 — HTTPS ativo e redirecionamento](https://claude.ai/chat/imagens/fig13-https.png)](imagens/fig13-https.png)

![[Figura 14 — Captura de tráfego cifrado](https://claude.ai/chat/imagens/fig14-captura-trafego.png)](imagens/fig14-captura-trafego.png)

![[Figura 15 — Segredo TOTP cifrado no banco](https://claude.ai/chat/imagens/fig15-secret-cifrado.png)](imagens/fig15-secret-cifrado.png)

---

## 7. Conformidade com a LGPD

### 7.1 Dados pessoais e finalidades

| Dado | Armazenamento | Finalidade |
|---|---|---|
| Nome completo | `auth_user.first_name` | Exibição na plataforma e no e-mail de recuperação |
| E-mail | `auth_user.email` | Login, recuperação de senha, comunicações (se consentidas) |
| Senha | `auth_user.password` (hash + salt) | Autenticação |
| Segredo TOTP | `PerfilTOTP.secret` (cifrado) | Segundo fator |
| Preferência e datas de consentimento | `PerfilTOTP` | Registro do consentimento de comunicações |
| Data de cadastro e último acesso | `auth_user` | Controle da conta |
| E-mail e IP em eventos | `acesso.log`, `IntegridadeLog` | Auditoria e segurança |

**Minimização:** o cadastro pede só nome, e-mail e senha; o identificador interno é um UUID; a senha só existe como hash; e o consentimento de comunicações é opcional e inicia desmarcado.

### 7.2 Consentimento

| Aspecto | Situação |
|---|---|
| Consentimento de comunicações (opcional, ligado à finalidade) | ✅ |
| Revogação em `/compliance/data/` | ✅ |
| Data do consentimento (`data_consentimento`, `data_atualizacao_consentimento`) | ✅ |
| Aceite dos termos | ⚠️ Obrigatório no HTML, mas não persistido no servidor |
| Versão do consentimento | ❌ Não armazenada (ver L5) |

### 7.3 Direitos do titular

| Direito | Rota | Situação | Observação |
|---|---|---|---|
| Consulta | `/compliance/data/` | ✅ | |
| Exportação | `/compliance/data/export/` | ⚠️ | CSV com nome, e-mail e preferência de comunicações |
| Revogação | `/compliance/data/` | ✅ | |
| Exclusão | `/compliance/delete-account/` | ⚠️ | Usuário e perfil são removidos; logs permanecem (preservam a cadeia de integridade) |

**Fluxo de atendimento:** o titular autenticado acessa *Privacidade e Dados* (`/compliance/`), com três opções: *Meus Dados e Consentimentos*, *Portabilidade* e *Encerramento de Conta*. Solicitações fora da plataforma são atendidas por e-mail, conforme os Termos de Uso.

![[Figura 17 — Consentimento no cadastro](https://claude.ai/chat/imagens/fig17-consentimento-cadastro.png)](imagens/fig17-consentimento-cadastro.png)

![[Figura 18 — Central de privacidade e Meus Dados](https://claude.ai/chat/imagens/fig18-central-privacidade.png)](imagens/fig18-central-privacidade.png)

![[Figura 19 — CSV exportado](https://claude.ai/chat/imagens/fig19-export-csv.png)](imagens/fig19-export-csv.png)

![[Figura 20 — Exclusão de conta](https://claude.ai/chat/imagens/fig20-exclusao-conta.png)](imagens/fig20-exclusao-conta.png)

### 7.4 Requisitos 4.1 a 4.11

| Nº | Requisito | Situação |
|---|---|---|
| 4.1 – 4.3 | Listagem de dados, finalidades e minimização | ✅ |
| 4.4 – 4.6 | Registro explícito, associado à finalidade, com revogação | ✅ (comunicações) |
| 4.7 | Data e versão do consentimento | ⚠️ Data sim, versão não |
| 4.8 | Consulta | ✅ |
| 4.9 | Exportação | ⚠️ Campos limitados |
| 4.10 | Exclusão | ⚠️ Logs permanecem |
| 4.11 | Fluxo documentado | ✅ |

---

## 8. Auditoria e Logs

### 8.1 Mecanismos

1. **`logs/acesso.log`:** arquivo de texto com data, nível e mensagem.
2. **Tabela `IntegridadeLog`:** registro estruturado com cadeia de hashes (função `event_register`).

### 8.2 Eventos registrados

| Evento | Quando ocorre |
|---|---|
| `LOGIN` | Senha validada (antes do 2FA) |
| `LOGIN_FALHA` | E-mail ou senha inválidos |
| `MFA_APROVADO` / `MFA_FALHA` | Código TOTP correto / incorreto |
| `LOGOUT` | Saída do usuário |
| `SOLICITACAO_RECUPERACAO_SENHA` | Pedido de redefinição |
| `REDEFINICAO_DE_SENHA_SUCEDIDA` / `REDEFINICAO_SENHA_FALHA` | Resultado da nova senha |

Cada registro guarda e-mail e IP. Cadastro, consulta/exportação de dados, mudança de consentimento e exclusão de conta não são registrados (ver L9).

### 8.3 Proteção contra alteração

Cada registro de `IntegridadeLog` guarda `timestamp`, `event`, `data`, `previous_hash` e `actual_hash`, em que:

- `actual_hash = HMAC-SHA256(LOG_INTEGRITY_KEY, JSON canônico de {timestamp, event, data, previous_hash})`;
- `previous_hash` é o hash do registro anterior (o primeiro usa 64 zeros);
- a gravação é feita em transação com `select_for_update()`, evitando bifurcação da cadeia.

O comando `python manage.py verify_logs` percorre a cadeia, confere o encadeamento e recalcula cada HMAC. Ele **detecta** alteração e remoção de registros intermediários, mas não impede a escrita nem detecta a remoção dos últimos registros.

![[Figura 23 — verify_logs com a cadeia íntegra](https://claude.ai/chat/imagens/fig23-verify-ok.png)](imagens/fig23-verify-ok.png)

![[Figura 24 — verify_logs detecta adulteração](https://claude.ai/chat/imagens/fig24-verify-erro.png)](imagens/fig24-verify-erro.png)

### 8.4 Exemplo de análise de logs

![[Figura 22 — Trecho do acesso.log](https://claude.ai/chat/imagens/fig22-trecho-log.png)](imagens/fig22-trecho-log.png)

| Pergunta | Resposta |
|---|---|
| Sequência observada | 5× `LOGIN_FALHA` do mesmo e-mail e IP em poucos minutos |
| Hipótese | Tentativa de força bruta ou *credential stuffing* contra a conta |
| Evidência complementar | Registros do django-axes (contador de falhas e bloqueio) e IP de origem |
| Ação | Manter o bloqueio do axes, avisar o titular e, se repetido, bloquear o IP |

### 8.5 Requisitos 5.1 a 5.4

| Nº | Requisito | Situação |
|---|---|---|
| 5.1 – 5.2 | Logs de autenticação, falhas e 2FA | ✅ |
| 5.3 | Proteção contra alteração | ⚠️ Detecção na tabela; arquivo sem proteção |
| 5.4 | Exemplo de análise | ✅ |

---

## 9. Fluxos de Dados

| Dado | Processamento | Armazenamento | Saída |
|---|---|---|---|
| Senha | Hash PBKDF2 + salt | `auth_user.password` | Nunca devolvida |
| Segredo TOTP | Cifrado (Fernet) ao gravar; decifrado em memória | `PerfilTOTP.secret` | QR Code no cadastro |
| Nome, e-mail | Normalização do e-mail | `auth_user` | Telas, e-mail de recuperação, CSV |
| Consentimento | Booleano + datas | `PerfilTOTP` | Tela "Meus Dados", CSV |
| Eventos de autenticação | JSON canônico + HMAC encadeado | `IntegridadeLog` e `acesso.log` | `verify_logs` |
| Link de recuperação | Token HMAC | Não armazenado | E-mail via SMTP (TLS) |

Figura 25 — Diagrama de fluxo de dados

<img width="562" height="782" alt="Diagrama de Fluxo e Sequência" src="https://github.com/user-attachments/assets/1daf43b7-0a3a-4e9b-bc40-aec2977c6e18" />

---

## 10. Ameaças e Contramedidas

Levantamento baseado no OWASP Top 10 e na análise do código.

| ID | Ativo | Ameaça | Contramedida | Risco residual |
|---|---|---|---|---|
| R1 | A1 | Vazamento do banco expõe senhas | PBKDF2, 600.000 iterações, salt | Senhas fracas (validadores não aplicados no cadastro) |
| R2 | A1 | Força bruta / credential stuffing | django-axes (5 falhas, 1 h); mensagem genérica | Sem limite no passo 2FA; e-mail inexistente não conta |
| R3 | A1 | Senha comprometida basta para invadir | 2FA TOTP obrigatório | Sem códigos de recuperação |
| R4 | A2 | Vazamento expõe a semente TOTP | Cifra Fernet em repouso | Chave em variável de ambiente |
| R5 | A2 | Obtenção do QR Code por terceiros | — | Rota pública e reutilizável (L1) |
| R6 | A5 | Sequestro de sessão | Expiração de 900 s, cookie `Secure`, logout invalida | — |
| R7 | A6 | Reuso do link de recuperação | Token HMAC, 1 h, invalidado pela troca de senha | — |
| R8 | A3, A5 | Interceptação do tráfego | HTTPS, redirecionamento, HSTS | HSTS de 1 hora |
| R9 | A7 | Adulteração de logs | Cadeia HMAC e `verify_logs` | Detecta, mas não previne |
| R10 | A8 | Vazamento de chaves | Variáveis de ambiente, `.env` no `.gitignore` | Sem rotação ou cofre |
| R11 | A3, A4 | Titular sem controle dos dados | Consulta, revogação, exportação e exclusão | Versão do consentimento não armazenada |
| R12 | A5 | CSRF | Middleware CSRF e token nos formulários | — |
| R13 | A3 | Enumeração de usuários | Respostas genéricas em login e recuperação | O cadastro informa e-mail já usado |
| R14 | A9 | Bloqueio indevido de usuário legítimo | Cooloff de 1 hora | Aceito como risco residual |

---

## 11. Testes de Segurança e Resultados

Testes manuais/funcionais executados em ambiente local (desenvolvimento) e na aplicação publicada (produção), usando navegador, `curl`, app autenticador, cliente MySQL e Wireshark.

| ID | Req. | Teste | Resultado esperado | Resultado | Evidência |
|---|---|---|---|---|---|
| T-01 | 1.1–1.4 | Dois usuários com a mesma senha | `pbkdf2_sha256$600000$...` com salts e hashes diferentes | ✅ Passou | Fig. 2 |
| T-02 | 1.5 | Provisionamento do 2FA | App gera códigos de 6 dígitos | ✅ Passou | Fig. 5 |
| T-03 | 1.6 | Senha e TOTP corretos | Acesso à plataforma; `MFA_APROVADO` | ✅ Passou | Fig. 6 |
| T-04 | 1.6 | Senha correta, TOTP errado | Erro, sem acesso; `MFA_FALHA` | ✅ Passou | Fig. 6 |
| T-05 | 1.6 | 2FA sem passar pelo login | "Sessão expirada. Faça login novamente." | ✅ Passou | Fig. 26 |
| T-06 | 1.6 | Área protegida sem concluir o TOTP | Redirecionamento ao login | ✅ Passou | Fig. 27 |
| T-07 | 1.11 | 5 senhas erradas + 6ª correta | Bloqueio pelo axes por 1 hora | ✅ Passou | Fig. 7 |
| T-08 | 1.11 | 6+ tentativas com e-mail inexistente | Sem bloqueio (limitação L2) | ✅ Confirmado | Fig. 28 |
| T-09 | 1.9 | Sessão após mais de 900 s | Redirecionamento ao login | ✅ Passou | Fig. 8 |
| T-10 | 1.10 | Reuso do cookie após logout | Acesso negado; `LOGOUT` | ✅ Passou | Fig. 8 |
| T-11 | 2.1, 2.6 | Solicitação de recuperação | E-mail recebido; `SOLICITACAO_RECUPERACAO_SENHA` | ✅ Passou | Figs. 10, 12 |
| T-12 | 2.1, 2.7 | Redefinição com sucesso | Senha alterada; `REDEFINICAO_DE_SENHA_SUCEDIDA` | ✅ Passou | Fig. 12 |
| T-13 | 2.7 | Senha rejeitada na redefinição | Erro; `REDEFINICAO_SENHA_FALHA` | ✅ Passou | Fig. 12 |
| T-14 | 2.4 | Reuso do token | "Link inválido ou já expirou" | ✅ Passou | Fig. 11 |
| T-15 | 2.3, 2.5 | Token expirado | "Link inválido ou já expirou" | ✅ Passou | Fig. 11 |
| T-16 | 3.1, 3.2 | `curl -I http://<domínio>` | 301 para HTTPS e cabeçalho HSTS | ✅ Passou | Fig. 13 |
| T-17 | 3.3 | Captura do tráfego | Conteúdo ilegível (TLS) | ✅ Passou | Fig. 14 |
| T-18 | 3.4 | Campo `secret` no banco | Valor cifrado (Fernet), não base32 | ✅ Passou | Fig. 15 |
| T-19 | 4.6–4.9 | Consulta, revogação e exportação | Dados exibidos, preferência atualizada, CSV gerado | ✅ Passou | Figs. 18, 19 |
| T-20 | 4.10 | Exclusão de conta | Usuário e perfil removidos | ⚠️ Exclusão funciona; página de confirmação com erro de URL (L11) | Fig. 20 |
| T-21 | 5.1, 5.2 | Eventos em `acesso.log` e `IntegridadeLog` | Eventos presentes com e-mail e IP | ✅ Passou | Fig. 22 |
| T-22 | 5.3 | `verify_logs` antes e depois de alterar um registro | `[OK]` e depois `[ERRO] Integridade comprometida` | ✅ Passou | Figs. 23, 24 |

### 11.1 Análise dos resultados

Os mecanismos centrais (hash de senha, 2FA, sessão, recuperação de senha, HTTPS, criptografia do segredo TOTP e cadeia de logs) comportaram-se como esperado. As divergências encontradas coincidem com as limitações da Seção 12: ausência de bloqueio para e-mails inexistentes (T-08) e falha na página de confirmação de exclusão (T-20).

![[Figura 26 — T-05](https://claude.ai/chat/imagens/fig26-t05-2fa-sem-login.png)](imagens/fig26-t05-2fa-sem-login.png)

![[Figura 27 — T-06](https://claude.ai/chat/imagens/fig27-t06-area-protegida.png)](imagens/fig27-t06-area-protegida.png)

![[Figura 28 — T-08](https://claude.ai/chat/imagens/fig28-t08-email-inexistente.png)](imagens/fig28-t08-email-inexistente.png)

---

## 12. Limitações e Trabalhos Futuros

| # | Limitação | Melhoria recomendada |
|---|---|---|
| L1 | `/auth/qrcode/<username>/` é pública e reutilizável | Exibir o QR Code uma única vez, vinculado à sessão de cadastro |
| L2 | Sem limite de tentativas no TOTP; e-mail inexistente não é contado pelo axes | Contar falhas de 2FA e de e-mails desconhecidos |
| L3 | `validate_password` não é chamado no cadastro | Chamar antes de `create_user` |
| L4 | `descriptografar_dado` devolve o texto original em qualquer erro | Tratar apenas `InvalidToken` e registrar o erro |
| L5 | Versão dos termos e aceite não são persistidos | Adicionar campos de versão e data de aceite |
| L6 | Exportação parcial; texto da interface cita JSON | Incluir mais dados e alinhar o texto |
| L7 | Logs com e-mail e IP permanecem após a exclusão | Pseudonimizar e definir retenção |
| L8 | Cadeia não detecta remoção do final; `acesso.log` sem proteção | Ancorar o último hash em armazenamento externo |
| L9 | Cadastro, exportação, consentimento e exclusão não geram log | Ampliar `event_register` |
| L10 | `atualizar_comunicacoes` usa `perfiltotp` (o correto é `perfil_totp`) | Corrigir ou remover a rota |
| L11 | `delete_account.html` usa nome de URL sem *namespace* | Usar `compliance:compliance_home` |
| L12 | Logout aceita qualquer método HTTP | Restringir a POST |
| L13 | Chaves sem rotação nem cofre; HSTS de 1 hora; sem TLS explícito para o banco | Gerenciador de segredos, TLS no banco e HSTS maior |
| L14 | Sem códigos de recuperação do 2FA | Implementar códigos de uso único |
| L15 | Termos de Uso citam dados e funções que a release não tem | Alinhar o texto à release |
| L16 | README indica PostgreSQL; o código usa MySQL | Atualizar o README |
| L17 | Sem testes automatizados | Criar testes para autenticação, 2FA, recuperação, LGPD e logs |

---

## 13. Referências

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018.** Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018.

DJANGO SOFTWARE FOUNDATION. **Django documentation.** Disponível em: https://docs.djangoproject.com/.

FERNET. **Fernet specification.** Disponível em: https://github.com/fernet/spec.

GRASSI, P. A. *et al.* **Digital Identity Guidelines: Authentication and Lifecycle Management** (NIST SP 800-63B). Gaithersburg: NIST, 2017.

HODGES, J.; JACKSON, C.; BARTH, A. **HTTP Strict Transport Security (HSTS).** RFC 6797. IETF, 2012.

KELSEY, J.; SCHNEIER, B. Secure audit logs to support computer forensics. **ACM Transactions on Information and System Security**, v. 2, n. 2, p. 159–176, 1999.

KENT, K.; SOUPPAYA, M. **Guide to Computer Security Log Management** (NIST SP 800-92). Gaithersburg: NIST, 2006.

KRAWCZYK, H.; BELLARE, M.; CANETTI, R. **HMAC: Keyed-Hashing for Message Authentication.** RFC 2104. IETF, 1997.

M'RAIHI, D. *et al.* **TOTP: Time-Based One-Time Password Algorithm.** RFC 6238. IETF, 2011.

MORIARTY, K.; KALISKI, B.; RUSCH, A. **PKCS #5: Password-Based Cryptography Specification Version 2.1.** RFC 8018. IETF, 2017.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **Advanced Encryption Standard (AES).** FIPS PUB 197. Gaithersburg: NIST, 2001.

OWASP FOUNDATION. **Password Storage Cheat Sheet.** Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html.

RESCORLA, E. **The Transport Layer Security (TLS) Protocol Version 1.3.** RFC 8446. IETF, 2018.

TURAN, M. S. *et al.* **Recommendation for Password-Based Key Derivation. Part 1: Storage Applications** (NIST SP 800-132). Gaithersburg: NIST, 2010.

---

## Apêndice A — Variáveis de ambiente

| Variável | Uso |
|---|---|
| `DJANGO_SECRET` | `SECRET_KEY` do Django (também usada nos tokens de recuperação) |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Conexão MySQL |
| `EMAIL_HOST`, `EMAIL_HOST_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | SMTP |
| `LOG_INTEGRITY_KEY` | Chave do HMAC da cadeia de logs (obrigatória) |
| `CHAVE_CRIPTOGRAFIA` | Chave Fernet do segredo TOTP |
| `APP_STATE` | `True` ativa as configurações de produção |

## Apêndice B — Comandos úteis

```bash
# Instalar dependências
pip install -r requirements.txt

# Aplicar migrações (inclui as tabelas do django-axes e do app authenticate_user)
python manage.py migrate

# Verificar a integridade da cadeia de logs
python manage.py verify_logs
```

Demais passos de execução e implantação (criação do banco, `collectstatic`, comando do `gunicorn`, configuração do provedor): `[PREENCHER]`.