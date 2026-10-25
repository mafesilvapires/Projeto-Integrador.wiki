# Teacher Hub — Documentação Técnico-Científica

**Módulo de Autenticação, Criptografia, Conformidade com a LGPD e Auditoria**

| | |
|---|---|
| **Projeto** | Teacher Hub (Projeto Integrador) |
| **Versão documentada** | Release 1.5 (conforme nome do pacote entregue) |
| **Equipe** | Igor Thebas Souza Santos; Maria Fernanda da Silva Pires; Uriel Erick Menezes de Oliveira |
| **Disciplina / Professor(a)** | Projeto Integrador / Trabalho de Graduação em Engenharia de Software — Professor(a): `[PREENCHER]` |
| **Instituição** | `[PREENCHER]` |
| **Data** | Outubro de 2026 |
| **Repositório** | `[PREENCHER: URL do GitHub]` |
| **Aplicação publicada** | `[PREENCHER: URL, se houver]` (o `settings.py` referencia o domínio `teacherhub-ttff.onrender.com`) |

> [!NOTE]
> **Como usar este documento.** As imagens ficam na pasta `imagens/`, ao lado deste arquivo; cada bloco `📷 INSERIR FIGURA` indica o nome de arquivo esperado (salve o print com esse nome ou ajuste o caminho).
>
> Tudo o que está escrito foi extraído do código-fonte da release 1.5. Os trechos `[PREENCHER]` dependem de informações, testes ou imagens que não constam no código e devem ser completados pela equipe. A Seção 12 (limitações) foi redigida de forma deliberada, com base na leitura do código; revise-a antes de entregar.
>
> *(Apague este aviso na versão final.)*

---

## Sumário

- [0. Resumo Científico](#0-resumo-científico)
- [1. Visão Geral do Sistema](#1-visão-geral-do-sistema)
- [2. Arquitetura](#2-arquitetura)
- [3. Identificação dos Ativos](#3-identificação-dos-ativos)
- [4. Autenticação e Gestão de Credenciais](#4-autenticação-e-gestão-de-credenciais)
- [5. Recuperação de Senha](#5-recuperação-de-senha)
- [6. Criptografia e Comunicação Segura](#6-criptografia-e-comunicação-segura)
- [7. Conformidade com a LGPD](#7-conformidade-com-a-lgpd)
- [8. Auditoria e Logs](#8-auditoria-e-logs)
- [9. Fluxos de Dados](#9-fluxos-de-dados)
- [10. Ameaças, Vulnerabilidades e Contramedidas](#10-ameaças-vulnerabilidades-e-contramedidas)
- [11. Testes de Segurança e Resultados](#11-testes-de-segurança-e-resultados)
- [12. Limitações e Trabalhos Futuros](#12-limitações-e-trabalhos-futuros)
- [13. Referências](#13-referências)
- [Apêndice A — Variáveis de ambiente utilizadas](#apêndice-a--variáveis-de-ambiente-utilizadas)
- [Apêndice B — Comandos úteis](#apêndice-b--comandos-úteis)

**Correspondência com os requisitos do professor:** Req. 1 → Seção 4 · Req. 2 → Seção 5 · Req. 3 → Seção 6 · Req. 4 → Seção 7 · Req. 5 → Seção 8 · Req. 6 → Seções 1, 2, 3, 9, 10, 11, 13 · Req. 7 → Seção 0 · Req. 8 (pôster e apresentação) → fora do escopo deste documento.

**Legenda das tabelas de requisitos:** ✅ implementado no código · ⚠️ implementado parcialmente (ver observação) · ❌ não implementado · 📝 depende de evidência ou texto a ser preenchido pela equipe

---

## 0. Resumo Científico

> *(Req. 7.1 a 7.7 — texto com cerca de 260 palavras. Se os resultados dos testes da Seção 11 alterarem alguma afirmação, ajuste o resumo.)*

O Teacher Hub é uma plataforma web voltada à rotina de professores, desenvolvida como Projeto Integrador. Este trabalho documenta o módulo de segurança e privacidade da release 1.5, cujo objetivo é proteger o acesso dos usuários e os dados pessoais tratados, em conformidade com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018). A aplicação foi implementada em Python com o framework Django e banco de dados MySQL, e a documentação foi elaborada a partir da análise direta do código-fonte, relacionando cada mecanismo aos requisitos de segurança estabelecidos. As senhas são armazenadas com PBKDF2-HMAC-SHA256, 600.000 iterações e salt individual. A autenticação ocorre em duas etapas: credenciais seguidas de senha de uso único baseada em tempo (TOTP, RFC 6238), cujo segredo é cifrado em repouso com Fernet (AES-128-CBC com HMAC-SHA256). O sistema limita tentativas de login com a biblioteca django-axes (cinco falhas), expira sessões em 900 segundos e implementa recuperação de senha com token de uso único e validade de 3.600 segundos. Em produção, o tráfego é redirecionado para HTTPS, com HSTS e cookies seguros. Eventos de autenticação são registrados em arquivo e em tabela de auditoria com encadeamento de hashes HMAC-SHA256, verificável por comando dedicado. Quanto à LGPD, a plataforma registra o consentimento com data, permite sua revogação, a consulta, a exportação em CSV e a exclusão da conta pelo titular. A análise também identifica limitações remanescentes, tratadas como riscos residuais. Os testes de segurança realizados e seus resultados são apresentados no corpo do documento.

**Palavras-chave:** autenticação em dois fatores; PBKDF2; criptografia em repouso; LGPD; auditoria de logs.

---

## 1. Visão Geral do Sistema

*(Req. 6.1)*

### 1.1 Propósito

O Teacher Hub é uma plataforma de gestão voltada ao **professor**, com o objetivo declarado no `README.md` de centralizar atividades da rotina docente (turmas, avaliações, banco de questões, correção, planejamento e relatórios).

### 1.2 Escopo desta release

| Item | Situação na release 1.5 |
|---|---|
| Cadastro, login, logout | Implementado (`authenticate_user`) |
| Autenticação em dois fatores (TOTP) | Implementado (`authenticate_user`) |
| Recuperação e alteração de senha | Implementado (views do Django customizadas com log) |
| Central de privacidade (consulta, consentimento, exportação, exclusão) | Implementado (`compliance`) |
| Log de auditoria com integridade | Implementado (`authenticate_user/log_integrity.py`) |
| Gestão de turmas, avaliações, banco de questões, correção, planejamento (previstos no README) | **Não implementado nesta release.** O app `gestao_app` existe, mas está vazio e não consta em `INSTALLED_APPS` |

Esta documentação cobre exclusivamente os módulos implementados.

### 1.3 Stack tecnológica (conforme `requirements.txt` e `settings.py`)

| Camada | Tecnologia |
|---|---|
| Linguagem / framework | Python, Django 6.1 |
| Front-end | Templates Django, HTML5, CSS3, JavaScript (PIN do 2FA em `static/js/pages/login.js`); SweetAlert2 e ícones Phosphor carregados via CDN |
| Banco de dados | MySQL (`django.db.backends.mysql`, com `PyMySQL` instalado como driver em `config_app/__init__.py`) |
| Autenticação / 2FA | `django.contrib.auth`, `PyOTP` 2.10.0, `qrcode` 8.2 |
| Proteção contra força bruta | `django-axes` 8.3.1 |
| Criptografia | `cryptography` 50.0.1 (Fernet) |
| Arquivos estáticos / servidor | `whitenoise` 6.12.0, `gunicorn` 26.2.0 |
| E-mail | SMTP com TLS (`EMAIL_USE_TLS = True`) |
| Controle de versão | Git / GitHub |

> [!WARNING]
> **Divergência a corrigir na documentação do repositório:** o `README.md` informa **PostgreSQL** como banco de dados, mas o código (`settings.py`) usa **MySQL**. Este documento segue o código.

### 1.4 Hospedagem e ambientes

O `settings.py` distingue dois modos pela variável de ambiente `APP_STATE`:

- **Desenvolvimento** (`APP_STATE` diferente de `True`): sem redirecionamento HTTPS e com cookies não seguros; hosts permitidos `127.0.0.1` e `localhost`.
- **Produção** (`APP_STATE=True`): ver Seção 6.

Provedor de hospedagem, versão do banco e região: `[PREENCHER]`.

---

## 2. Arquitetura

*(Req. 6.2 e 6.3)*

### 2.1 Diagrama de arquitetura

![Figura 1 — Diagrama de arquitetura do Teacher Hub](imagens/fig01-arquitetura.jpg)

**Figura 1 — Diagrama de arquitetura do Teacher Hub (três camadas: cliente, aplicação e dados/segurança).**

`[PREENCHER: legenda de 2–3 linhas explicando os componentes e as setas]`

> [!WARNING]
> **AJUSTAR O DIAGRAMA ANTES DE ENTREGAR (diferenças em relação ao código):**
>
> 1. Onde está `@ratelimit 5/m` → trocar por **django-axes (`AxesMiddleware`, 5 falhas, bloqueio de 1 h)**. O projeto não usa `ratelimit`.
> 2. `CRYPTO_KEY` → **`CHAVE_CRIPTOGRAFIA`**; incluir também `DJANGO_SECRET`.
> 3. `PBKDF2PasswordHasherCustom` → **`CustomPBKDF2PasswordHasher`** (`config_app/hashers.py`).
> 4. "Exportação JSON" → **"Exportação CSV"**.
> 5. "HTTPS / TLS 1.3" → **"HTTPS / TLS"** (o código não define a versão do TLS; ela depende de onde o TLS é terminado).
> 6. A seta de "Variáveis de Ambiente" aponta para o banco; no código, elas são lidas pela **aplicação Django** (não pelo banco). Mover a seta para a camada de aplicação.
> 7. "Banco de Dados Relacional" → **MySQL**; incluir as tabelas `django_session` e as do `django-axes`.
> 8. Componentes que faltam: **servidor SMTP** (e-mail de recuperação), **arquivo `logs/acesso.log`**, **WhiteNoise** (estáticos) e o app **`axes`**.
> 9. Se a aplicação roda atrás de proxy do provedor, indicar **onde o TLS termina**.
>
> *(Apague este quadro de aviso depois de corrigir a imagem.)*

### 2.2 Descrição dos componentes

| Componente | Responsabilidade | Arquivos |
|---|---|---|
| `config_app` | Configurações, roteamento raiz, hasher de senha personalizado | `settings.py`, `urls.py`, `hashers.py` |
| `authenticate_user` | Cadastro, login, verificação 2FA, QR Code, logout, recuperação de senha com log, criptografia do segredo TOTP, log de integridade | `views.py`, `models.py`, `crypto.py`, `log_integrity.py`, `urls.py`, `management/commands/verify_logs.py` |
| `compliance` | Central de privacidade: consulta de dados, consentimento de comunicações, exportação CSV, exclusão de conta | `views.py`, `urls.py` |
| `axes` (`django-axes`) | Contagem de falhas de login e bloqueio | configuração em `settings.py` |
| `gestao_app` | Reservado para funcionalidades futuras; vazio | — |

### 2.3 Rotas da aplicação

| Rota | View | Proteção de acesso |
|---|---|---|
| `/` | redireciona para `auth/cadastro` | pública |
| `/auth/cadastro/` | `cadastro` | pública |
| `/auth/qrcode/<username>/` | `qrcode_2fa` | **pública** (ver Seção 12) |
| `/auth/login/` | `login` | pública |
| `/auth/verificar-2fa/` | `verificar_2fa` | exige `pre_2fa_user_id` na sessão |
| `/auth/plataforma` | `plataforma` | `@login_required` |
| `/auth/logout/` | `logout` | pública (aceita qualquer método HTTP) |
| `/auth/atualizar-comunicacoes/` | `atualizar_comunicacoes` | `@login_required` |
| `/auth/password_reset/`, `/auth/password_reset/done/`, `/auth/reset/<uidb64>/<token>/`, `/auth/reset/done/` | recuperação de senha | públicas |
| `/auth/password_change/` e `/auth/password_change/done/` | herdadas de `django.contrib.auth.urls` | `login_required` (padrão do Django) |
| `/compliance/` | `compliance_home` | `@login_required` |
| `/compliance/data/` | `my_data` | `@login_required` |
| `/compliance/data/export/` | `export_my_data` | `@login_required` |
| `/compliance/delete-account/` | `delete_account` | `@login_required` |
| `/admin/` | Django Admin | autenticação do admin |

---

## 3. Identificação dos Ativos

*(Req. 6.6)*

| ID | Ativo | Descrição | Onde reside | Proteção implementada |
|---|---|---|---|---|
| A1 | Senha do usuário | Credencial primária | Tabela `auth_user` (campo `password`) | Hash PBKDF2-SHA256 com salt (Seção 4) |
| A2 | Segredo TOTP | Semente do segundo fator | `authenticate_user_perfiltotp.secret` | Cifrado com Fernet (Seção 6) |
| A3 | Dados pessoais (nome, e-mail) | Identificação do titular | `auth_user` (`first_name`, `email`) | Controle de acesso por sessão; **sem criptografia em nível de aplicação** |
| A4 | Registros de consentimento | Preferência de comunicações e datas | `authenticate_user_perfiltotp` | Controle de acesso por sessão |
| A5 | Sessão autenticada | Identificador de sessão | Cookie + tabela `django_session` | Expiração de 900 s, cookie `Secure` em produção |
| A6 | Token de recuperação de senha | Link enviado por e-mail | URL no e-mail (não é armazenado em banco) | Assinatura HMAC, expiração, invalidação após uso (Seção 5) |
| A7 | Logs de auditoria | Eventos de autenticação | `logs/acesso.log` e `authenticate_user_integridadelog` | Encadeamento HMAC-SHA256 (tabela); o arquivo não tem proteção adicional |
| A8 | Chaves e segredos | `DJANGO_SECRET`, `CHAVE_CRIPTOGRAFIA`, `LOG_INTEGRITY_KEY`, credenciais de banco e de SMTP | Variáveis de ambiente / `.env` | `.env` listado no `.gitignore` |
| A9 | Código-fonte e releases | Repositório | GitHub | `[PREENCHER: proteções do repositório, se houver]` |
| A10 | Disponibilidade do serviço | Acesso legítimo ao login | Aplicação | Bloqueio por tentativas (django-axes) |

---

## 4. Autenticação e Gestão de Credenciais

*(Req. 1.1 a 1.12 e 6.4)*

### 4.1 Armazenamento de senhas

**Implementação.** `settings.py` define `PASSWORD_HASHERS` contendo **apenas** `config_app.hashers.CustomPBKDF2PasswordHasher`, subclasse do `PBKDF2PasswordHasher` do Django com `iterations = 600_000`. O algoritmo resultante é PBKDF2 com HMAC-SHA256.

```python
# config_app/hashers.py
class CustomPBKDF2PasswordHasher(PBKDF2PasswordHasher):
    iterations = 600_000
```

O cadastro usa `User.objects.create_user(...)`, que chama o hasher configurado. O Django gera um **salt aleatório para cada senha** e grava o resultado no campo `password` no formato `algoritmo$iterações$salt$hash`. Não há coluna separada de salt: ele é parte da própria string armazenada.

**Parâmetros de custo e justificativa técnica.**
- PBKDF2-HMAC-SHA256 é um algoritmo padronizado (RFC 8018; NIST SP 800-132) e está entre as opções aceitas pelo requisito (Argon2, bcrypt ou PBKDF2).
- O valor de 600.000 iterações coincide com o mínimo recomendado pelo *OWASP Password Storage Cheat Sheet* para PBKDF2-HMAC-SHA256 (OWASP, `[PREENCHER: ano da consulta]`).
- Justificativa específica da equipe para a escolha do número de iterações e medição de tempo de hash no ambiente de produção: `[PREENCHER: ex.: tempo medido por autenticação, em ms]`.

> [!WARNING]
> **Verificar antes de entregar:** versões recentes do Django usam, por padrão, um número de iterações superior a 600.000. Confira o valor padrão da versão 6.1 em `django/contrib/auth/hashers.py` e, se for maior, explique por que a equipe adotou 600.000 (por exemplo, equilíbrio entre custo e tempo de resposta).

**Resumo dos requisitos 1.1 a 1.4**

| Nº | Requisito | Situação | Evidência no código |
|---|---|---|---|
| 1.1 | Hash seguro (Argon2, bcrypt ou PBKDF2) | ✅ | `config_app/hashers.py`; `PASSWORD_HASHERS` em `settings.py` |
| 1.2 | Parâmetros de custo configurados e justificados | ✅ / 📝 | 600.000 iterações; completar justificativa acima |
| 1.3 | Salt único por usuário | ✅ | Salt aleatório por senha gerado pelo Django |
| 1.4 | Armazenamento correto de hash + salt | ✅ | Campo `auth_user.password` (`pbkdf2_sha256$600000$<salt>$<hash>`) |

> 📷 **INSERIR FIGURA 2 — Evidência do hash armazenado**
>
> `![Figura 2 — Registro de usuário no banco com senha em PBKDF2](imagens/fig02-hash-banco.png)`
>
> Deve mostrar uma consulta ao banco (ou ao admin) exibindo o campo `password` no formato `pbkdf2_sha256$600000$...` e dois usuários com a mesma senha apresentando salts e hashes **diferentes**. **Não exiba hashes de contas reais de terceiros.**

### 4.2 Cadastro e política de senha

Campos coletados no cadastro (`views.cadastro`): nome completo, e-mail, senha, confirmação de senha, aceite dos termos (campo obrigatório no formulário HTML) e aceite opcional de comunicações.

- O e-mail é normalizado (`strip().lower()`) e verificado quanto à unicidade (`email__iexact`).
- O `username` do Django **não** é o e-mail: é gerado como `uuid4().hex[:30]`, e o nome completo é gravado em `first_name`.
- `AUTH_PASSWORD_VALIDATORS` está configurado com quatro validadores padrão do Django (similaridade com atributos do usuário, tamanho mínimo, senhas comuns, senha totalmente numérica).

> [!WARNING]
> O cadastro (`views.cadastro`) **não chama `validate_password`**. Portanto, os validadores configurados são aplicados no formulário de redefinição de senha (`SetPasswordForm` do Django), mas **não** no cadastro inicial. Ver Seção 12.

### 4.3 Autenticação em dois fatores (2FA)

**Tecnologia:** TOTP (RFC 6238), com a biblioteca PyOTP. O segundo fator é um aplicativo autenticador (por exemplo, Google Authenticator ou Microsoft Authenticator, citados na tela de QR Code).

**Cadastro do segundo fator (`cadastro` → `qrcode_2fa`):**
1. `pyotp.random_base32()` gera o segredo do usuário.
2. O segredo é cifrado por `criptografar_dado` e gravado em `PerfilTOTP.secret`.
3. O usuário é redirecionado para `/auth/qrcode/<username>/`, que descriptografa o segredo, monta a URI de provisionamento (`issuer_name="Teacher Hub"`, `name=<e-mail>`) e a exibe como QR Code (PNG em base64 na própria página).

**Verificação (`verificar_2fa`):** o código de 6 dígitos é validado com `pyotp.TOTP(secret).verify(codigo)` (parâmetros padrão do PyOTP: 30 s por intervalo, 6 dígitos, janela de tolerância 0).

### 4.4 Fluxo de autenticação

*(Req. 1.6 e 1.7)*

1. `POST /auth/login/` com e-mail e senha. A view localiza o usuário por e-mail e chama `authenticate(request, username=<uuid>, password=senha)`. O backend `AxesStandaloneBackend` precede o `ModelBackend`.
2. **Falha:** registra `LOGIN_FALHA` (arquivo + tabela de auditoria), exibe "E-mail ou senha inválidos." (mensagem genérica) e retorna ao login.
3. **Sucesso na senha:** registra `LOGIN` e grava apenas `pre_2fa_user_id` na sessão. **O usuário ainda não está autenticado** (`auth_login` não foi chamado) e não acessa áreas protegidas.
4. `GET/POST /auth/verificar-2fa/`: sem `pre_2fa_user_id` na sessão, a view devolve "Sessão expirada. Faça login novamente.".
5. Código TOTP **correto:** `auth_login(request, user)` cria a sessão autenticada, `pre_2fa_user_id` é removido, registra `MFA_APROVADO` e redireciona para `/auth/plataforma`.
6. Código **incorreto:** registra `MFA_FALHA`, exibe "Código de verificação incorreto ou expirado." e retorna à tela de código.
7. `logout`: registra `LOGOUT` e executa `auth_logout`, que descarta os dados da sessão.

![Figura 3 — Fluxograma da autenticação (senha + TOTP)](imagens/fig03-fluxo-login-2fa.jpg)

**Figura 3 — Fluxograma do processo de autenticação com segundo fator (senha + TOTP).**

> [!WARNING]
> **AJUSTAR O DIAGRAMA ANTES DE ENTREGAR (diferenças em relação ao código):**
>
> 1. Entrada "username, password" → **e-mail e senha** (o login é por e-mail).
> 2. O losango "Rate Limit ≤ 5 req/min? / HTTP 429" **não existe**. Substituir por **"Bloqueado pelo django-axes? (≥ 5 falhas)"**, com saída "Acesso bloqueado" (o código HTTP e a mensagem exibidos dependem do teste T-07 — não escreva "429").
> 3. Após "Senha válida?" = Sim, incluir o registro do evento **`LOGIN`** (senha validada) antes de gravar `pre_2fa_user_id` na sessão.
> 4. "Decifra segredo AES-256" → **"Decifra segredo (Fernet: AES-128-CBC + HMAC-SHA256)"**.
> 5. `'2FA_FALHA'` → **`'MFA_FALHA'`**, e a seta de falha **volta para a tela de código 2FA**.
> 6. Bloco final: `'LOGIN_SUCESSO'` e `session['2fa_verified']=True` → **"`auth_login` (cria a sessão autenticada), remove `pre_2fa_user_id`, registra `'MFA_APROVADO'`"**.
> 7. "Redireciona /home/" → **`/auth/plataforma`**.
>
> *(Apague este quadro de aviso depois de corrigir a imagem.)*

> 📷 **INSERIR FIGURA 4 (opcional) — Fluxo de cadastro e provisionamento do 2FA**
>
> `![Figura 4 — Cadastro e QR Code](imagens/fig04-fluxo-cadastro.png)`

### 4.5 Sessões

| Parâmetro | Valor em `settings.py` | Efeito |
|---|---|---|
| `SESSION_COOKIE_AGE` | `900` (15 min) | Tempo de vida da sessão |
| `SESSION_EXPIRE_AT_BROWSER_CLOSE` | `True` | Cookie de sessão descartado ao fechar o navegador |
| `SESSION_SAVE_EVERY_REQUEST` | não definido (padrão do Django: `False`) | O prazo não é renovado a cada requisição; confirmar o comportamento em teste (T-09) |
| `SESSION_COOKIE_SECURE` | `True` em produção | Cookie só trafega por HTTPS |
| Motor de sessão | não definido (padrão do Django: banco de dados) | Sessões em `django_session` |

**Invalidação no logout:** a view `logout` chama `auth_logout`, que remove os dados da sessão no servidor.

### 4.6 Proteção contra força bruta

| Parâmetro | Valor |
|---|---|
| Biblioteca | `django-axes` 8.3.1 (middleware `AxesMiddleware` + backend `AxesStandaloneBackend`) |
| `AXES_FAILURE_LIMIT` | `5` tentativas falhas |
| `AXES_COOLOFF_TIME` | `1` (para valores numéricos, o django-axes interpreta como horas) |
| `AXES_LOCKOUT_PARAMETERS` | `["username", "ip_address"]` |

**Comportamento observável a documentar em teste:** após 5 falhas, o bloqueio é aplicado por quanto tempo, sobre qual combinação (usuário e/ou IP) e qual é a resposta exibida: `[PREENCHER após o teste T-07]`.

> [!WARNING]
> O bloqueio atua sobre a etapa de **senha**. A etapa de código TOTP (`verificar_2fa`) não tem limite próprio de tentativas, e tentativas com e-mail inexistente não chegam a `authenticate()` e, portanto, não são contabilizadas pelo axes. Ver Seção 12.

### 4.7 Requisitos 1.5 a 1.12

| Nº | Requisito | Situação | Observação / evidência |
|---|---|---|---|
| 1.5 | 2FA implementado | ✅ | TOTP com PyOTP (4.3) |
| 1.6 | 2FA validado após autenticação primária | ✅ | Sessão autenticada só é criada após o TOTP válido (4.4) |
| 1.7 | Fluxo de autenticação documentado | 📝 | Texto em 4.4; falta inserir as Figuras 3 e 4 |
| 1.8 | Evidências funcionais | 📝 | Ver Seção 11 e figuras abaixo |
| 1.9 | Sessões com expiração | ✅ | 900 s |
| 1.10 | Invalidação de sessão no logout | ✅ | `auth_logout`; evidência no teste T-10 |
| 1.11 | Proteção contra força bruta | ⚠️ | django-axes na etapa de senha; ver 4.6 |
| 1.12 | Justificativas técnicas documentadas | ✅ / 📝 | Seções 4.1, 4.5, 4.6 e 6; acrescentar decisões específicas da equipe |

> 📷 **INSERIR FIGURA 5 — Tela de cadastro e tela do QR Code**
>
> `![Figura 5 — Cadastro e QR Code](imagens/fig05-tela-cadastro-qrcode.png)`
>
> 📷 **INSERIR FIGURA 6 — Tela de verificação do código 2FA (sucesso e falha)**
>
> `![Figura 6 — Verificação 2FA](imagens/fig06-tela-2fa.png)`
>
> 📷 **INSERIR FIGURA 7 — Bloqueio após tentativas excessivas (django-axes)**
>
> `![Figura 7 — Bloqueio por força bruta](imagens/fig07-bloqueio-axes.png)`
>
> Incluir também o registro da tabela do axes (ou o log) que comprova as 5 falhas.
>
> 📷 **INSERIR FIGURA 8 — Expiração de sessão e logout**
>
> `![Figura 8 — Sessão expirada e logout](imagens/fig08-sessao-logout.png)`

---

## 5. Recuperação de Senha

*(Req. 2.1 a 2.7)*

### 5.1 Fluxo

1. O usuário acessa `/auth/password_reset/` e informa o e-mail. A view `PasswordResetViewLog` (subclasse de `PasswordResetView`) registra `SOLICITACAO_RECUPERACAO_SENHA` (e-mail e IP) e delega ao comportamento padrão do Django, que envia o e-mail somente se existir usuário ativo com esse endereço. A tela seguinte é a mesma em ambos os casos.
2. O e-mail (`registration/password_reset_email.txt` e versão HTML) contém o link `/auth/reset/<uidb64>/<token>/`.
3. A view `PasswordResetConfirmViewLog` (subclasse de `PasswordResetConfirmView`) valida o token.
   - **Token válido:** o formulário de nova senha é exibido. Com senha válida, registra `REDEFINICAO_DE_SENHA_SUCEDIDA` e redireciona para `/auth/reset/done/`. Com senha rejeitada pelo formulário (`form_invalid`), registra `REDEFINICAO_SENHA_FALHA`.
   - **Token inválido ou expirado:** o template exibe "O link de redefinição de senha é inválido ou já expirou." com opção de solicitar novo link.

> 📷 **INSERIR FIGURA 9 — Fluxo de recuperação de senha** *(recomendado: ajuda a cumprir o Req. 6.3)*
>
> `![Figura 9 — Fluxo de recuperação de senha](imagens/fig09-fluxo-recuperacao.png)`

### 5.2 Token

O sistema usa o gerador de tokens padrão do Django (`PasswordResetTokenGenerator`), sem customização:

- **Segurança criptográfica:** o token é um HMAC-SHA256 calculado com a `SECRET_KEY` do projeto sobre o identificador do usuário, o hash atual da senha, o `last_login` e um carimbo de tempo.
- **Expiração:** `PASSWORD_RESET_TIMEOUT = 3600` (1 hora).
- **Invalidação após uso:** como o hash da senha entra no cálculo do token, a troca de senha invalida automaticamente o link já utilizado, e o token não precisa ser armazenado em banco.

> [!NOTE]
> Observação: o `last_login` também compõe o token; assim, um login bem-sucedido do usuário após a solicitação também invalida o link emitido anteriormente.

### 5.3 Requisitos

| Nº | Requisito | Situação | Evidência / observação |
|---|---|---|---|
| 2.1 | Recuperação implementada | ✅ | `urls.py`, `views.py` |
| 2.2 | Token criptograficamente seguro | ✅ | HMAC-SHA256 (gerador padrão do Django) |
| 2.3 | Token com expiração | ✅ | `PASSWORD_RESET_TIMEOUT = 3600` |
| 2.4 | Token invalidado após uso | ✅ | Hash da senha compõe o token; comprovar no teste T-14 |
| 2.5 | Falha correta para token expirado | ✅ | Template com `validlink = False`; comprovar no teste T-15 |
| 2.6 | Log da solicitação | ✅ | `SOLICITACAO_RECUPERACAO_SENHA` (arquivo + tabela) |
| 2.7 | Log de sucesso/falha | ⚠️ | Sucesso e senha rejeitada são registrados. **Acesso com link inválido/expirado não gera log**, porque não passa por `form_valid` nem `form_invalid` |

> 📷 **INSERIR FIGURA 10 — E-mail de recuperação recebido**
>
> `![Figura 10 — E-mail de recuperação](imagens/fig10-email-recuperacao.png)`
>
> 📷 **INSERIR FIGURA 11 — Token expirado/reutilizado e mensagem de erro**
>
> `![Figura 11 — Link inválido ou expirado](imagens/fig11-token-expirado.png)`
>
> 📷 **INSERIR FIGURA 12 — Logs da recuperação (solicitação, sucesso, falha)**
>
> `![Figura 12 — Logs de recuperação](imagens/fig12-logs-recuperacao.png)`

---

## 6. Criptografia e Comunicação Segura

*(Req. 3.1 a 3.8 e 6.5)*

### 6.1 Estratégia de criptografia (visão geral)

| Dado / canal | Técnica | Local no código |
|---|---|---|
| Senhas | Hash PBKDF2-HMAC-SHA256, 600.000 iterações, salt por senha (não é criptografia reversível) | `config_app/hashers.py` |
| Segredo TOTP em repouso | Fernet (AES-128-CBC + HMAC-SHA256, com IV aleatório e carimbo de tempo) | `authenticate_user/crypto.py` |
| Token de recuperação | HMAC-SHA256 com `SECRET_KEY` | Django (`PasswordResetTokenGenerator`) |
| Integridade dos logs | HMAC-SHA256 encadeado com `LOG_INTEGRITY_KEY` | `authenticate_user/log_integrity.py` |
| Tráfego cliente ↔ aplicação | TLS (HTTPS) em produção | `settings.py` (bloco `IS_PRODUCTION`) |
| E-mail (submissão ao SMTP) | TLS (`EMAIL_USE_TLS = True`) | `settings.py` |
| Conexão aplicação ↔ banco | Não há opção de TLS em `DATABASES` no código | `[PREENCHER: se a conexão é cifrada e como]` |

### 6.2 Criptografia em repouso

`crypto.py` carrega a chave de `CHAVE_CRIPTOGRAFIA` (via `python-decouple`) e instancia `Fernet`. `criptografar_dado` e `descriptografar_dado` são usadas para o segredo TOTP no cadastro, na geração do QR Code e na verificação do 2FA.

**Justificativa técnica:** o segredo TOTP precisa ser recuperável (o servidor deve recalcular o código esperado), o que impede o uso de hash; por isso é cifrado de forma reversível. Fernet fornece AES em modo CBC com autenticação (HMAC-SHA256) e é uma construção de alto nível que evita erros comuns de parametrização (especificação em `github.com/fernet/spec`).

**O que fica sem criptografia em nível de aplicação:** nome, e-mail e registros de consentimento (campos comuns do MySQL), além do conteúdo dos logs. Eventual criptografia em nível de disco ou do provedor de banco: `[PREENCHER]`.

> [!WARNING]
> `descriptografar_dado` captura qualquer exceção e, nesse caso, **devolve o texto recebido sem alteração**. Isso funciona como compatibilidade com valores antigos não cifrados, mas pode mascarar falhas de chave. Ver Seção 12.

### 6.3 Proteção das chaves

- `SECRET_KEY`, `CHAVE_CRIPTOGRAFIA`, `LOG_INTEGRITY_KEY`, credenciais de banco e de SMTP são lidos de variáveis de ambiente (`python-dotenv` / `python-decouple`); nenhum valor está no código.
- `.env` e arquivos de chave/certificado (`*.key`, `*.crt`, `*.pem` específicos) constam no `.gitignore`.
- `LOG_INTEGRITY_KEY` é obrigatória: se ausente, a aplicação não inicia (`RuntimeError` em `settings.py`).
- Rotação de chaves, cofre de segredos (*secret manager*) ou separação de chaves por ambiente: não há implementação no código. `[PREENCHER: como as variáveis são armazenadas no ambiente de produção]`

### 6.4 Comunicação segura (TLS/HTTPS)

Configurações ativas quando `APP_STATE=True`:

| Parâmetro | Valor | Efeito |
|---|---|---|
| `SECURE_SSL_REDIRECT` | `True` | Redireciona requisições HTTP para HTTPS |
| `SECURE_PROXY_SSL_HEADER` | `('HTTP_X_FORWARDED_PROTO', 'https')` | Reconhece HTTPS quando a aplicação está atrás de proxy reverso |
| `SESSION_COOKIE_SECURE` / `CSRF_COOKIE_SECURE` | `True` | Cookies só trafegam por HTTPS |
| `SECURE_HSTS_SECONDS` | `3600` | HSTS de 1 hora (valor curto, adequado a fase de validação, conforme comentário no código) |
| `SECURE_HSTS_INCLUDE_SUBDOMAINS` / `SECURE_HSTS_PRELOAD` | `True` | Diretivas HSTS |
| `CSRF_TRUSTED_ORIGINS` | `https://teacherhub-ttff.onrender.com` | Origens confiáveis para CSRF |
| `DEBUG` | `False` | Em produção |
| `ALLOWED_HOSTS` | domínio de produção, `projetointegrador.com`, `127.0.0.1`, `localhost` | |

Em desenvolvimento (`APP_STATE` ≠ `True`), `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE` e `CSRF_COOKIE_SECURE` ficam `False`.

**Sobre o "bloqueio de conexões não seguras" (Req. 3.2):** no código, o bloqueio é implementado como **redirecionamento** de HTTP para HTTPS (`SECURE_SSL_REDIRECT`), reforçado por HSTS e cookies `Secure`.

**Certificado e TLS local:** o repositório contém `certificate/ca.pem`, um certificado de CA autoassinado (validade de 18/10/2026 a 15/10/2036). O `settings.py` **não referencia** esse arquivo. As dependências `pyOpenSSL`, `Werkzeug` e `django-extensions` estão em `requirements.txt` (esta última é adicionada a `INSTALLED_APPS` apenas em produção). Como o HTTPS foi configurado e testado: `[PREENCHER: ex.: HTTPS local com certificado emitido pela CA do projeto; TLS terminado pelo provedor em produção; uso do ca.pem]`.

### 6.5 Requisitos

| Nº | Requisito | Situação | Observação |
|---|---|---|---|
| 3.1 | Comunicação protegida por TLS/HTTPS | ✅ | Em produção (`APP_STATE=True`) |
| 3.2 | Bloqueio de conexões não seguras | ✅ | Redirecionamento + HSTS (6.4) |
| 3.3 | Evidência de tráfego cifrado | 📝 | Inserir Figuras 13 e 14 |
| 3.4 | Dados sensíveis cifrados em repouso | ⚠️ | Segredo TOTP cifrado; senhas em hash; demais dados pessoais sem cifra de aplicação (6.2) |
| 3.5 | Algoritmo adequado (ex.: AES) | ✅ | Fernet (AES-128-CBC + HMAC-SHA256) |
| 3.6 | Chaves protegidas | ⚠️ | Em variáveis de ambiente, fora do repositório; sem rotação/cofre (6.3) |
| 3.7 | Estratégia documentada | ✅ | Seção 6 |
| 3.8 | Justificativa técnica | ✅ / 📝 | Seções 6.2 e 6.4; complementar com decisões da equipe |

> 📷 **INSERIR FIGURA 13 — Evidência de HTTPS ativo**
>
> `![Figura 13 — HTTPS ativo](imagens/fig13-https.png)`
>
> Ex.: navegador exibindo conexão segura e detalhes do certificado; e/ou resposta de `curl -I http://<domínio>` mostrando o redirecionamento 301 para `https://` e o cabeçalho `Strict-Transport-Security`.
>
> 📷 **INSERIR FIGURA 14 — Captura de tráfego (ex.: Wireshark) comparando HTTP × HTTPS**
>
> `![Figura 14 — Captura de tráfego cifrado](imagens/fig14-captura-trafego.png)`
>
> Ferramenta, ambiente e filtros utilizados: `[PREENCHER]`
>
> 📷 **INSERIR FIGURA 15 — Segredo TOTP cifrado no banco**
>
> `![Figura 15 — Campo secret cifrado](imagens/fig15-secret-cifrado.png)`
>
> Deve mostrar o campo `secret` da tabela `authenticate_user_perfiltotp` com valor cifrado (token Fernet em base64), e não a semente em base32.

---

## 7. Conformidade com a LGPD

*(Req. 4.1 a 4.11)*

### 7.1 Inventário de dados pessoais coletados

*(Req. 4.1 e 4.2 — as finalidades abaixo descrevem o uso efetivo de cada dado no código. A equipe deve confirmar a base legal formal em `[PREENCHER]`.)*

| Dado | Origem | Onde é armazenado | Finalidade (uso no código) |
|---|---|---|---|
| Nome completo | Formulário de cadastro | `auth_user.first_name` | Exibição na plataforma, no e-mail de recuperação e na exportação |
| E-mail | Formulário de cadastro | `auth_user.email` | Identificador de login; envio do link de recuperação; rótulo da conta no app autenticador; comunicações (se consentidas) |
| Senha | Formulário de cadastro | `auth_user.password` (somente hash + salt) | Autenticação |
| Segredo TOTP | Gerado pelo sistema | `PerfilTOTP.secret` (cifrado) | Segundo fator de autenticação |
| Identificador técnico (`username`) | Gerado pelo sistema (UUID) | `auth_user.username` | Chave técnica interna, sem relação com dados pessoais |
| Preferência de comunicações | Checkbox opcional | `PerfilTOTP.aceita_comunicacoes` | Consentimento para receber e-mails de novidades e pesquisas pedagógicas |
| Datas de consentimento | Sistema | `PerfilTOTP.data_consentimento`, `data_atualizacao_consentimento` | Registro temporal do consentimento |
| Data de cadastro e último acesso | Sistema (campos padrão do Django) | `auth_user.date_joined`, `last_login` | Exibição da "Data de Registro"; controle de conta |
| E-mail e endereço IP em eventos | Sistema | `logs/acesso.log` e `IntegridadeLog.data` | Auditoria e segurança (Seção 8) |
| Sessão | Sistema | `django_session` | Manter o usuário autenticado |

> [!WARNING]
> **Inconsistência a resolver:** o texto dos *Termos de Uso e Política de Privacidade* (modal `includes/modal_termos.html`, "Versão 1.0, 20/09/2026") menciona dados que **não são coletados pelo código** desta release (telefone, instituição, matrícula, idade de alunos, respostas de avaliações), perfis de Aluno e Administrador, prazos de retenção (30 dias após exclusão; 6 meses para logs) e "backups regulares", sem correspondência no código. O telefone de contato do texto está como `+55 (XX) XXXX-XXXX`. Alinhe o texto ao sistema entregue ou registre a divergência. Este documento descreve apenas o que o código faz.

### 7.2 Minimização de dados

*(Req. 4.3)*

Evidências no código: o cadastro solicita somente nome, e-mail e senha; o identificador interno é um UUID (o e-mail não é usado como chave técnica); a senha é guardada apenas como hash; a opção de comunicações é separada do aceite obrigatório e inicia desmarcada. Complemento da equipe (decisões de projeto sobre o que deixar de coletar): `[PREENCHER]`.

### 7.3 Consentimento

*(Req. 4.4 a 4.7)*

| Aspecto | Implementação | Situação |
|---|---|---|
| Aceite dos Termos e da Política | Checkbox `required` no formulário de cadastro (`termos_uso`) | ⚠️ A obrigatoriedade existe no HTML, mas o campo **não é lido nem persistido** pelo servidor; a tela "Meus Dados" exibe a data de aceite como `date_joined` |
| Consentimento de comunicações (opcional) | Checkbox `comunicacoes` → `PerfilTOTP.aceita_comunicacoes` | ✅ Registro explícito, associado à finalidade descrita no rótulo ("novidades, pesquisas pedagógicas e atualizações da plataforma") |
| Revogação | Tela `/compliance/data/` (`my_data`): o usuário desmarca a opção e salva | ✅ |
| Data do consentimento | `data_consentimento` (`auto_now_add`) e `data_atualizacao_consentimento` (`auto_now`); `my_data` também regrava `data_consentimento` a cada atualização | ✅ |
| **Versão** do consentimento/termos | O texto dos termos exibe "Versão 1.0", mas **nenhum campo do modelo armazena a versão aceita por usuário** | ❌ Req. 4.7 atendido apenas em parte (data sim, versão não) |

### 7.4 Direitos do titular

*(Req. 4.8 a 4.11)*

| Direito | Funcionalidade | Rota | Situação | Observações |
|---|---|---|---|---|
| Consulta | "Meus Dados Cadastrais": nome, e-mail, data de registro, status 2FA, consentimentos | `/compliance/data/` | ✅ | |
| Exportação / portabilidade | Download `meus_dados.csv` (UTF-8 com BOM) | `/compliance/data/export/` | ⚠️ | O CSV contém apenas **nome, e-mail e "Aceita Comunicações"**. A tela da Central de Privacidade descreve a exportação como "todos os seus dados e registros de atividade ... em formato JSON", o que não corresponde ao código |
| Revogação de consentimento | Formulário em "Meus Dados" | `/compliance/data/` | ✅ | |
| Exclusão | Confirmação por POST; `logout` seguido de `user.delete()`; o `PerfilTOTP` é removido em cascata (`on_delete=CASCADE`) | `/compliance/delete-account/` | ⚠️ | Os registros de `IntegridadeLog` e as linhas de `acesso.log` com e-mail/IP **não são apagados** (a remoção quebraria a cadeia de integridade). Além disso, o template `delete_account.html` usa `{% url 'compliance_home' %}` sem o *namespace* `compliance:`, o que tende a gerar erro de renderização (validar no teste T-20) |

**Fluxo de atendimento aos direitos (Req. 4.11):** o titular autenticado acessa *Privacidade e Dados* (`/compliance/`), que oferece três cartões: *Meus Dados e Consentimentos*, *Portabilidade de Dados* e *Encerramento de Conta*. Não há canal automatizado para retificação de dados nem fila de solicitações; o texto dos termos indica contato por e-mail (`privacidade@teacherhub.com.br`) e prazo de 15 dias úteis. Procedimento interno da equipe para atender solicitações fora da plataforma, responsável e canal real: `[PREENCHER]`.

> 📷 **INSERIR FIGURA 16 (opcional) — Fluxo de atendimento aos direitos do titular**
>
> `![Figura 16 — Fluxo LGPD](imagens/fig16-fluxo-lgpd.png)`
>
> 📷 **INSERIR FIGURA 17 — Tela de cadastro com checkboxes de termos e comunicações**
>
> `![Figura 17 — Consentimento no cadastro](imagens/fig17-consentimento-cadastro.png)`
>
> 📷 **INSERIR FIGURA 18 — Central de Privacidade e tela "Meus Dados"**
>
> `![Figura 18 — Central de privacidade](imagens/fig18-central-privacidade.png)`
>
> 📷 **INSERIR FIGURA 19 — Arquivo CSV exportado (abrir e mostrar o conteúdo)**
>
> `![Figura 19 — CSV exportado](imagens/fig19-export-csv.png)`
>
> 📷 **INSERIR FIGURA 20 — Exclusão de conta (confirmação e verificação no banco de que o usuário foi removido)**
>
> `![Figura 20 — Exclusão de conta](imagens/fig20-exclusao-conta.png)`

### 7.5 Requisitos

| Nº | Requisito | Situação |
|---|---|---|
| 4.1 | Listagem completa dos dados pessoais | ✅ (7.1) |
| 4.2 | Dado associado a finalidade | ✅ / 📝 (7.1; confirmar base legal) |
| 4.3 | Evidência de minimização | ✅ / 📝 (7.2) |
| 4.4 | Registro explícito de consentimento | ⚠️ (comunicações: sim; aceite dos termos: não persistido) |
| 4.5 | Consentimento associado à finalidade | ✅ (comunicações) |
| 4.6 | Revogação | ✅ |
| 4.7 | Data **e versão** do consentimento | ⚠️ (data sim; versão não armazenada) |
| 4.8 | Consulta aos dados | ✅ |
| 4.9 | Exportação | ⚠️ (CSV com 3 campos) |
| 4.10 | Exclusão | ⚠️ (logs permanecem) |
| 4.11 | Fluxo documentado | 📝 (7.4 + Figura 16) |

---

## 8. Auditoria e Logs

*(Req. 5.1 a 5.4)*

### 8.1 Dois mecanismos de registro

1. **Arquivo `logs/acesso.log`**: via `logging.FileHandler` (logger `authenticate_user`, nível INFO), formato `{dd/mm/aaaa HH:MM:SS} {NÍVEL} {mensagem}`, codificação UTF-8. A pasta `logs` consta no `.gitignore`.
2. **Tabela `IntegridadeLog`** (`authenticate_user/models.py`): registro estruturado com cadeia de hashes. Cada evento é gravado por `event_register(event, data)`.

### 8.2 Eventos registrados

| Evento | Quando ocorre | Dados registrados | Req. |
|---|---|---|---|
| `LOGIN` | Senha validada (**antes** do 2FA; o usuário ainda não está autenticado) | e-mail, IP | 5.1 |
| `LOGIN_FALHA` | Senha/e-mail inválidos | e-mail informado, IP | 5.1 / 5.2 |
| `MFA_APROVADO` | Código TOTP correto | e-mail, IP | 5.1 / 5.2 |
| `MFA_FALHA` | Código TOTP incorreto ou expirado | e-mail, IP | 5.2 |
| `LOGOUT` | Saída do usuário (`Anonimo` se não autenticado) | e-mail, IP | 5.1 |
| `SOLICITACAO_RECUPERACAO_SENHA` | Pedido de redefinição | e-mail informado, IP | 2.6 |
| `REDEFINICAO_DE_SENHA_SUCEDIDA` | Nova senha definida | e-mail, IP | 2.7 |
| `REDEFINICAO_SENHA_FALHA` | Formulário de nova senha rejeitado | IP | 2.7 |

Não são registrados: bloqueios do django-axes nos logs da aplicação (o axes mantém suas próprias tabelas), cadastro de usuário, consulta/exportação de dados, alteração de consentimento e exclusão de conta.

> [!WARNING]
> Os endereços IP vêm de `request.META['REMOTE_ADDR']`. Se a aplicação estiver atrás de proxy reverso (o que `SECURE_PROXY_SSL_HEADER` sugere), esse valor pode ser o IP do proxy e não o do cliente. Confirmar nos logs reais: `[PREENCHER]`.

### 8.3 Proteção contra alteração (cadeia de hashes)

Modelo `IntegridadeLog`: `timestamp`, `event`, `data` (JSON canônico), `previous_hash`, `actual_hash` (único, 64 caracteres).

**Algoritmo (`log_integrity.py`):**
1. `data` é serializado em JSON canônico (chaves ordenadas, separadores compactos, UTF-8).
2. A mensagem assinada é o JSON canônico de `{timestamp (UTC, microssegundos), event, data, previous_hash}`.
3. `actual_hash = HMAC-SHA256(LOG_INTEGRITY_KEY, mensagem)`.
4. `previous_hash` é o `actual_hash` do registro anterior; o primeiro registro usa o *genesis hash* (64 zeros).
5. A gravação ocorre dentro de `transaction.atomic()` com `select_for_update()` sobre o último registro, serializando escritas concorrentes para não bifurcar a cadeia.

**Verificação:** `python manage.py verify_logs` percorre os registros em ordem de `id`, confere o encadeamento (`previous_hash`) e recalcula o HMAC de cada registro (comparação em tempo constante, `hmac.compare_digest`). Saídas possíveis: `[OK] Integridade Validada: N registros verificados.`, `[ERRO] Cadeia quebrada no registro ...` ou `[ERRO] Integridade comprometida no registro ...`.

**Alcance da proteção:** a cadeia **detecta** alteração ou remoção de registros intermediários e a edição de qualquer campo assinado. Ela **não impede** a alteração (o banco aceita escrita), **não detecta** a remoção dos últimos registros da cadeia e pode ser refeita por quem possuir a `LOG_INTEGRITY_KEY`. O arquivo `acesso.log` não possui proteção equivalente. Ver Seção 12.

> 📷 **INSERIR FIGURA 21 (opcional) — Diagrama da cadeia de logs (registro N-1 → registro N, com HMAC)**
>
> `![Figura 21 — Cadeia de integridade dos logs](imagens/fig21-cadeia-logs.png)`

### 8.4 Exemplo de análise de logs

*(Req. 5.4 — inserir uma sequência **real** extraída do ambiente de testes.)*

Comandos para extrair os dados:

```bash
# Arquivo de log (texto das mensagens conforme views.py)
grep "tentativa falha de acesso" logs/acesso.log
grep "Falha de MFA" logs/acesso.log
```

```python
# python manage.py shell
from authenticate_user.models import IntegridadeLog
IntegridadeLog.objects.filter(event__in=["LOGIN_FALHA", "MFA_FALHA"]).values("timestamp", "event", "data")
```

> 📷 **INSERIR FIGURA 22 — Trecho real do `acesso.log`**
>
> `![Figura 22 — Trecho do log](imagens/fig22-trecho-log.png)`
>
> *(Anonimize e-mails de terceiros, se houver.)*

**Análise do trecho** — modelo a preencher:

| Pergunta | Resposta |
|---|---|
| Qual sequência de eventos foi observada? | `[PREENCHER: ex.: 5× LOGIN_FALHA do mesmo e-mail/IP em N minutos]` |
| Qual hipótese ela sugere? | `[PREENCHER]` |
| Qual evidência complementar confirma ou descarta? | `[PREENCHER: ex.: registros do django-axes, IP]` |
| Qual ação seria tomada? | `[PREENCHER]` |

> 📷 **INSERIR FIGURA 23 — Resultado do `verify_logs` com a cadeia íntegra**
>
> `![Figura 23 — verify_logs OK](imagens/fig23-verify-ok.png)`
>
> 📷 **INSERIR FIGURA 24 — Resultado do `verify_logs` após adulteração de um registro**
>
> `![Figura 24 — verify_logs detecta adulteração](imagens/fig24-verify-erro.png)`

### 8.5 Requisitos

| Nº | Requisito | Situação | Observação |
|---|---|---|---|
| 5.1 | Logs de autenticação | ✅ | `LOGIN`, `LOGIN_FALHA`, `MFA_APROVADO`, `LOGOUT` |
| 5.2 | Logs de falhas e 2FA | ✅ | `LOGIN_FALHA`, `MFA_FALHA`, `MFA_APROVADO` |
| 5.3 | Proteção contra alteração | ⚠️ | Detecção de adulteração na tabela (8.3); sem proteção no arquivo |
| 5.4 | Exemplo de análise | 📝 | Seção 8.4 |

---

## 9. Fluxos de Dados

*(Req. 6.3)*

Resumo textual do caminho de cada dado:

| Dado | Entrada | Processamento | Armazenamento | Saída |
|---|---|---|---|---|
| Senha | Formulário (HTTPS em produção) | Hash PBKDF2 + salt | `auth_user.password` | Nunca devolvida |
| Segredo TOTP | Gerado no cadastro | Cifrado (Fernet) ao gravar; decifrado em memória para gerar o QR Code e verificar o código | `PerfilTOTP.secret` | QR Code exibido em `/auth/qrcode/<username>/` |
| Nome, e-mail | Formulário de cadastro | Normalização do e-mail | `auth_user` | Telas "Meus Dados", e-mail de recuperação, CSV |
| Consentimento | Checkbox | Booleano + datas | `PerfilTOTP` | Tela "Meus Dados", CSV (somente o booleano) |
| Eventos de autenticação | Views | Serialização canônica + HMAC encadeado | `IntegridadeLog` e `acesso.log` | Consulta administrativa / `verify_logs` |
| Link de recuperação | Gerado pelo Django | Token HMAC com `SECRET_KEY` | Não armazenado | E-mail via SMTP (TLS) |

> 📷 **INSERIR FIGURA 25 — Diagrama de fluxo de dados (DFD) com fronteiras de confiança** *(recomendado: Req. 6.3, fluxo de dados)*
>
> `![Figura 25 — DFD](imagens/fig25-dfd.png)`
>
> Deve mostrar entidades externas (usuário, app autenticador, servidor SMTP), processos (cadastro, login, 2FA, recuperação, compliance, auditoria), repositórios de dados (tabelas e arquivo de log) e as fronteiras de confiança.

---

## 10. Ameaças, Vulnerabilidades e Contramedidas

*(Req. 6.7 e 6.8)*

**Metodologia de levantamento de ameaças adotada pela equipe** (ex.: STRIDE, OWASP Top 10, outra): `[PREENCHER]`. A tabela abaixo foi montada a partir do código e referencia onde cada contramedida está implementada.

### 10.1 Matriz risco × contramedida

| ID | Ativo | Ameaça | Contramedida implementada | Onde | Risco residual |
|---|---|---|---|---|---|
| R1 | A1 | Vazamento do banco expõe senhas | Hash PBKDF2-SHA256, 600.000 iterações, salt por senha | `hashers.py` | Senhas fracas continuam sujeitas a ataque offline; validadores não aplicados no cadastro |
| R2 | A1 | Força bruta / *credential stuffing* no login | django-axes: 5 falhas, bloqueio por 1 hora (usuário/IP); mensagem de erro genérica | `settings.py`, `views.login` | Tentativas com e-mail inexistente não são contadas; sem limite no passo 2FA |
| R3 | A1 | Senha comprometida é suficiente para invadir a conta | 2FA TOTP obrigatório; sessão autenticada só após o código | `views.verificar_2fa` | Sem códigos de recuperação (trecho comentado no template) |
| R4 | A2 | Vazamento do banco expõe a semente TOTP | Cifra Fernet em repouso | `crypto.py` | A chave fica em variável de ambiente; falha de decifração devolve o texto original |
| R5 | A2 | Obtenção do QR Code por terceiros | — | `views.qrcode_2fa` | A rota é pública e não é de uso único (ver Seção 12) |
| R6 | A5 | Sequestro/reuso de sessão | Expiração em 900 s; cookie `Secure` em produção; `auth_logout` invalida; `CsrfViewMiddleware` ativo | `settings.py` | `HttpOnly` e `SameSite` não alterados do padrão do Django |
| R7 | A6 | Reuso ou adivinhação do link de recuperação | Token HMAC; validade de 1 h; invalidado pela troca de senha | Django + `settings.py` | Link transita por e-mail (SMTP com TLS na submissão) |
| R8 | A3, A5 | Interceptação do tráfego (*man-in-the-middle*) | HTTPS, redirecionamento, HSTS, cookies `Secure` | `settings.py` | HSTS de apenas 1 hora; TLS do banco não configurado no código |
| R9 | A7 | Adulteração dos logs para ocultar ataques | Cadeia HMAC-SHA256 e `verify_logs` | `log_integrity.py` | Detecta, mas não previne; remoção do final da cadeia não é detectada; arquivo de log desprotegido |
| R10 | A8 | Vazamento de chaves no repositório | Segredos em variáveis de ambiente; `.env` no `.gitignore` | `settings.py`, `.gitignore` | Sem rotação/cofre de segredos |
| R11 | A3, A4 | Tratamento sem base/consentimento; titular sem controle | Consentimento opcional separado; consulta, revogação, exportação e exclusão | `compliance/views.py` | Versão do consentimento não armazenada; exportação parcial; logs retêm e-mail/IP após a exclusão |
| R12 | A5 | CSRF em operações de estado | Middleware CSRF e `{% csrf_token %}` nos formulários | `settings.py`, templates | — |
| R13 | A3 | Enumeração de usuários | Login e recuperação de senha com resposta genérica | `views.py` | O **cadastro** informa "Este E-mail já foi cadastrado" |
| R14 | A10 | Bloqueio indevido de usuário legítimo (DoS por falhas deliberadas) | Cooloff de 1 hora | `settings.py` | `[PREENCHER: comportamento observado em teste]` |

### 10.2 Vulnerabilidades e fragilidades identificadas na análise do código

Resumo (detalhamento e recomendações na Seção 12):

1. Rota `/auth/qrcode/<username>/` sem autenticação e reutilizável.
2. Ausência de limite de tentativas no código TOTP; falhas de login com e-mail inexistente não contam no axes.
3. `validate_password` não é chamado no cadastro.
4. `descriptografar_dado` devolve o valor original em caso de erro.
5. Versão do consentimento e aceite dos termos não persistidos.
6. Logs com e-mail/IP permanecem após a exclusão da conta; remoção final da cadeia não é detectável.
7. `atualizar_comunicacoes` acessa `request.user.perfiltotp`, mas o `related_name` do modelo é `perfil_totp`; a rota existe e levantaria `AttributeError` se chamada (nenhum template do projeto a utiliza).
8. Template `delete_account.html` usa nome de URL sem *namespace*.

---

## 11. Testes de Segurança e Resultados

*(Req. 6.9, 6.10 e 1.8)*

O repositório **não contém testes automatizados**: `authenticate_user/tests.py` e `compliance/tests.py` estão vazios. Os testes abaixo são, portanto, manuais/funcionais e devem ser registrados pela equipe.

- **Ambiente de teste** (SO, navegador, versão do Python/Django, URL, dev ou produção): `[PREENCHER]`
- **Ferramentas utilizadas** (navegador, `curl`, Wireshark, cliente MySQL, app autenticador etc.): `[PREENCHER]`
- **Data e responsável pela execução**: `[PREENCHER]`

As colunas "Procedimento" e "Resultado esperado" derivam do comportamento do código; ajuste o procedimento ao que foi **realmente executado**. As colunas "Resultado obtido" e "Evidência" devem ser preenchidas após a execução.

| ID | Req. | Teste | Procedimento | Resultado esperado (conforme o código) | Resultado obtido | Evidência |
|---|---|---|---|---|---|---|
| T-01 | 1.1–1.4 | Hash e salt de senhas | Cadastrar dois usuários com a mesma senha; consultar `auth_user.password` | Formato `pbkdf2_sha256$600000$<salt>$<hash>`; salts e hashes diferentes | `[PREENCHER]` | Fig. 2 |
| T-02 | 1.5 | Provisionamento do 2FA | Cadastrar usuário; escanear o QR Code no autenticador | App passa a gerar códigos de 6 dígitos | `[PREENCHER]` | Fig. 5 |
| T-03 | 1.6 | Login com senha correta e TOTP correto | Login → inserir código atual | Acesso a `/auth/plataforma`; evento `MFA_APROVADO` | `[PREENCHER]` | Fig. 6 |
| T-04 | 1.6 | Login com senha correta e TOTP errado | Login → inserir código inválido | Mensagem de erro; sem acesso; evento `MFA_FALHA` | `[PREENCHER]` | Fig. 6 |
| T-05 | 1.6 | Acesso à etapa 2FA sem senha | Abrir `/auth/verificar-2fa/` e enviar código sem passar pelo login | "Sessão expirada. Faça login novamente." | `[PREENCHER]` | Fig. 26 |
| T-06 | 1.6 | Acesso a área protegida sem 2FA | Após a senha, abrir `/auth/plataforma` sem concluir o TOTP | Redirecionamento para o login | `[PREENCHER]` | Fig. 27 |
| T-07 | 1.11 | Bloqueio por força bruta | Errar a senha 5 vezes seguidas para o mesmo usuário; tentar a 6ª com a senha correta | Bloqueio pelo django-axes; registrar tempo, critério (usuário/IP) e mensagem exibida | `[PREENCHER]` | Fig. 7 |
| T-08 | 1.11 | Tentativas com e-mail inexistente | Repetir 6+ tentativas com e-mail não cadastrado | Registrar se há bloqueio (o código sugere que não) | `[PREENCHER]` | Fig. 28 |
| T-09 | 1.9 | Expiração de sessão | Autenticar e aguardar mais de 900 s; acessar `/auth/plataforma` | Redirecionamento ao login | `[PREENCHER]` | Fig. 8 |
| T-10 | 1.10 | Invalidação no logout | Autenticar, copiar o cookie `sessionid`, fazer logout, reutilizar o cookie | Acesso negado; evento `LOGOUT` | `[PREENCHER]` | Fig. 8 |
| T-11 | 2.1, 2.6 | Solicitação de recuperação | Solicitar redefinição para um e-mail cadastrado | E-mail recebido; evento `SOLICITACAO_RECUPERACAO_SENHA` | `[PREENCHER]` | Figs. 10 e 12 |
| T-12 | 2.1, 2.7 | Redefinição com sucesso | Abrir o link e definir nova senha válida | Senha alterada; evento `REDEFINICAO_DE_SENHA_SUCEDIDA` | `[PREENCHER]` | Fig. 12 |
| T-13 | 2.7 | Redefinição com senha rejeitada | Abrir o link e enviar senha fraca/que não coincide | Erro no formulário; evento `REDEFINICAO_SENHA_FALHA` | `[PREENCHER]` | Fig. 12 |
| T-14 | 2.4 | Reutilização do token | Usar o mesmo link após a redefinição | "Link inválido ou já expirou" | `[PREENCHER]` | Fig. 11 |
| T-15 | 2.3, 2.5 | Token expirado | Aguardar mais de 3.600 s (ou usar ambiente com `PASSWORD_RESET_TIMEOUT` reduzido, informando-o) e abrir o link | "Link inválido ou já expirou" | `[PREENCHER]` | Fig. 11 |
| T-16 | 3.1, 3.2 | HTTPS e redirecionamento | `curl -I http://<domínio>` | 301 para `https://`; cabeçalho HSTS | `[PREENCHER]` | Fig. 13 |
| T-17 | 3.3 | Tráfego cifrado | Capturar tráfego de uma autenticação | Conteúdo ilegível (TLS) | `[PREENCHER]` | Fig. 14 |
| T-18 | 3.4 | Segredo TOTP cifrado | Consultar `PerfilTOTP.secret` | Valor cifrado (Fernet), não base32 | `[PREENCHER]` | Fig. 15 |
| T-19 | 4.6, 4.8, 4.9 | Consulta, revogação e exportação | Acessar "Meus Dados"; desmarcar comunicações e salvar; exportar CSV | Dados exibidos; preferência atualizada; CSV com nome, e-mail e preferência | `[PREENCHER]` | Figs. 18 e 19 |
| T-20 | 4.10 | Exclusão de conta | Abrir `/compliance/delete-account/`, confirmar | Usuário e `PerfilTOTP` removidos; redirecionamento ao login. Registrar também se a página de confirmação renderiza (ver 7.4) | `[PREENCHER]` | Fig. 20 |
| T-21 | 5.1, 5.2 | Registro de eventos | Executar T-03, T-04, T-07 e consultar `acesso.log` e `IntegridadeLog` | Eventos presentes com e-mail e IP | `[PREENCHER]` | Fig. 22 |
| T-22 | 5.3 | Integridade dos logs | Rodar `verify_logs`; alterar manualmente um registro no banco; rodar novamente | `[OK]` na primeira execução; `[ERRO] Integridade comprometida no registro N` após a alteração | `[PREENCHER]` | Figs. 23 e 24 |
| T-23 | — | Testes adicionais realizados pela equipe (ex.: CSRF, XSS, SQL injection, varredura com ferramenta) | `[PREENCHER]` | `[PREENCHER]` | `[PREENCHER]` | Fig. 29 (e seguintes) |

### 11.1 Análise dos resultados

`[PREENCHER: síntese dos testes — quais passaram, quais falharam, quais divergências em relação ao esperado foram encontradas e o que foi concluído. Relacione as falhas às limitações da Seção 12.]`

### 11.2 Evidências adicionais dos testes

As evidências dos demais testes estão nas figuras das Seções 4 a 8 (coluna "Evidência" da tabela acima). Os blocos abaixo cobrem os testes que ainda não tinham figura. Para cada print, informe o que ele comprova.

> 📷 **INSERIR FIGURA 26 — T-05: envio de código 2FA sem ter passado pelo login**
>
> `![Figura 26 — T-05](imagens/fig26-t05-2fa-sem-login.png)`
>
> **O que o print comprova:** `[PREENCHER]`
>
> 📷 **INSERIR FIGURA 27 — T-06: acesso a `/auth/plataforma` sem concluir o TOTP**
>
> `![Figura 27 — T-06](imagens/fig27-t06-area-protegida.png)`
>
> **O que o print comprova:** `[PREENCHER]`
>
> 📷 **INSERIR FIGURA 28 — T-08: tentativas repetidas com e-mail inexistente**
>
> `![Figura 28 — T-08](imagens/fig28-t08-email-inexistente.png)`
>
> **O que o print comprova:** `[PREENCHER]`
>
> 📷 **INSERIR FIGURA 29 — T-23: testes adicionais (repita este bloco quantas vezes for necessário: Fig. 30, 31…)**
>
> `![Figura 29 — T-23](imagens/fig29-t23-adicional.png)`
>
> **Teste, ferramenta e o que o print comprova:** `[PREENCHER]`

---

## 12. Limitações e Trabalhos Futuros

Esta seção registra, de forma objetiva, os pontos identificados na leitura da release 1.5 e as melhorias recomendadas. Como o código não será alterado nesta entrega, eles constam como riscos residuais conhecidos.

| # | Limitação observada | Local | Melhoria recomendada |
|---|---|---|---|
| L1 | `/auth/qrcode/<username>/` é pública e pode ser reaberta a qualquer momento; quem conhecer o identificador obtém o QR Code com a semente TOTP | `views.qrcode_2fa`, `urls.py` | Exibir o QR Code uma única vez, vinculado a uma sessão temporária de cadastro |
| L2 | Sem limite de tentativas na etapa TOTP; tentativas com e-mail inexistente não são contadas pelo axes | `views.verificar_2fa`, `views.login` | Contar falhas de 2FA e chamar `authenticate` ou o registro de falhas do axes também para e-mails desconhecidos |
| L3 | Validadores de senha não são aplicados no cadastro | `views.cadastro` | Chamar `validate_password` antes de `create_user` |
| L4 | `descriptografar_dado` devolve o texto original em qualquer exceção | `crypto.py` | Tratar apenas `InvalidToken` em migração controlada e registrar o erro |
| L5 | Versão dos termos e aceite obrigatório não são persistidos | `models.py`, `views.cadastro` | Adicionar campos de versão e de data de aceite dos termos |
| L6 | Exportação parcial (3 campos, CSV) e texto da interface divergente (JSON, "registros de atividade") | `compliance/views.py`, `compliance/home.html` | Incluir demais dados (datas de consentimento, data de cadastro) e alinhar o texto |
| L7 | Logs com e-mail e IP permanecem após exclusão da conta; sem política de retenção implementada | `log_integrity.py` | Pseudonimizar identificadores nos logs e definir retenção |
| L8 | A cadeia de logs não detecta remoção do final; o arquivo `acesso.log` não é protegido | `log_integrity.py` | Ancorar periodicamente o último hash em armazenamento externo; enviar logs a destino imutável |
| L9 | Eventos de cadastro, consulta, exportação, mudança de consentimento, exclusão e bloqueio não são registrados | `views.py`, `compliance/views.py` | Ampliar `event_register` a esses eventos |
| L10 | `atualizar_comunicacoes` acessa `perfiltotp` (o `related_name` é `perfil_totp`) | `views.py` | Corrigir o atributo ou remover a rota (`my_data` já cumpre a função) |
| L11 | `delete_account.html` usa `{% url 'compliance_home' %}` sem *namespace* | template | Usar `{% url 'compliance:compliance_home' %}` |
| L12 | Logout aceita qualquer método HTTP, inclusive GET | `views.logout` | Restringir a POST |
| L13 | Chaves em variáveis de ambiente, sem rotação nem cofre; falta TLS explícito para o banco no código; HSTS de 1 hora | `settings.py` | Usar gerenciador de segredos, TLS no banco e aumentar o HSTS após validação |
| L14 | Sem códigos de recuperação para perda do aplicativo autenticador (trecho comentado no template) | `verificar_2fa.html` | Implementar códigos de uso único |
| L15 | Textos dos Termos/Política descrevem funcionalidades e dados não presentes no código | `modal_termos.html` | Alinhar o texto à release |
| L16 | Documentação do repositório indica PostgreSQL; o código usa MySQL | `README.md` | Atualizar o README |
| L17 | Sem testes automatizados | `tests.py` | Criar testes para autenticação, 2FA, recuperação, LGPD e integridade de logs |

---

## 13. Referências

*(Req. 6.11 e 6.12 — formato ABNT. Confira edição, ano e data de acesso de cada fonte antes de entregar; mantenha apenas as que de fato embasaram o trabalho.)*

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018.** Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018.

DJANGO SOFTWARE FOUNDATION. **Django documentation: Password management in Django; Sessions; Security in Django; Cryptographic signing.** Disponível em: https://docs.djangoproject.com/. Acesso em: `[PREENCHER]`.

FERNET. **Fernet specification.** Disponível em: https://github.com/fernet/spec. Acesso em: `[PREENCHER]`.

GRASSI, P. A. *et al.* **Digital Identity Guidelines: Authentication and Lifecycle Management** (NIST Special Publication 800-63B). Gaithersburg: NIST, 2017. `[PREENCHER: confirmar a revisão consultada]`

HODGES, J.; JACKSON, C.; BARTH, A. **HTTP Strict Transport Security (HSTS).** RFC 6797. IETF, 2012.

KELSEY, J.; SCHNEIER, B. Secure audit logs to support computer forensics. **ACM Transactions on Information and System Security**, v. 2, n. 2, p. 159–176, 1999.

KENT, K.; SOUPPAYA, M. **Guide to Computer Security Log Management** (NIST Special Publication 800-92). Gaithersburg: NIST, 2006.

KRAWCZYK, H.; BELLARE, M.; CANETTI, R. **HMAC: Keyed-Hashing for Message Authentication.** RFC 2104. IETF, 1997.

M'RAIHI, D. *et al.* **TOTP: Time-Based One-Time Password Algorithm.** RFC 6238. IETF, 2011.

MORIARTY, K.; KALISKI, B.; RUSCH, A. **PKCS #5: Password-Based Cryptography Specification Version 2.1.** RFC 8018. IETF, 2017.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **Advanced Encryption Standard (AES).** FIPS PUB 197. Gaithersburg: NIST, 2001.

OWASP FOUNDATION. **Password Storage Cheat Sheet.** Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html. Acesso em: `[PREENCHER]`.

RESCORLA, E. **The Transport Layer Security (TLS) Protocol Version 1.3.** RFC 8446. IETF, 2018.

TURAN, M. S. *et al.* **Recommendation for Password-Based Key Derivation. Part 1: Storage Applications** (NIST Special Publication 800-132). Gaithersburg: NIST, 2010.

`[ACRESCENTAR: artigos científicos ou normas adicionais efetivamente utilizados pela equipe (ex.: ISO/IEC 27001/27002, OWASP ASVS), e a documentação do django-axes e do PyOTP]`

---

## Apêndice A — Variáveis de ambiente utilizadas

*(Nomes extraídos do código; **nunca** inclua os valores neste documento.)*

| Variável | Uso | Arquivo |
|---|---|---|
| `DJANGO_SECRET` | `SECRET_KEY` do Django (também usada nos tokens de recuperação) | `settings.py` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Conexão MySQL | `settings.py` |
| `EMAIL_HOST`, `EMAIL_HOST_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | SMTP | `settings.py` |
| `LOG_INTEGRITY_KEY` | Chave do HMAC da cadeia de logs (obrigatória) | `settings.py`, `log_integrity.py` |
| `CHAVE_CRIPTOGRAFIA` | Chave Fernet para o segredo TOTP | `crypto.py` |
| `APP_STATE` | `True` ativa as configurações de produção | `settings.py` |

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
