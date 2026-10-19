**PROJETO:** Teacher Hub — Plataforma de Gestão Pedagógica e Avaliações Docentes  
**DISCIPLINA:** Projeto Integrador / Trabalho de Graduação em Engenharia de Software  
**EQUIPE DE DESENVOLVIMENTO:** Igor Thebas Souza Santos, Maria Fernanda da Silva Pires, Uriel Erick Menezes de Oliveira
**DATA:** Outubro de 2026  
**VERSÃO DO ARTEFATO:** 1.0 (Consolidação Final dos Módulos 1 a 6)

---

## VISÃO GERAL DO SISTEMA E GUIA OPERACIONAL DE AVALIAÇÃO

### Contextualização
A rotina docente em instituições de ensino contemporâneas é frequentemente sobrecarregada por demandas operacionais de natureza burocrática, em especial a formulação, distribuição, correção e custódia segura de avaliações e notas. O **Teacher Hub** é concebido como uma solução de software orientada a serviços educacionais, projetada sob a ótica de engenharia de segurança desde a concepção.

O sistema centralizará instrumentos pedagógicos e relatórios de desempenho, mantendo sob sua custódia dados pessoais de professores e alunos, métricas de avaliação e credenciais de acesso corporativo. Considerando a criticidade das informações manipuladas, a solução foi construída integrando um conjunto de defesas em camadas, garantindo que cada transação de negócio esteja respaldada por controles de autenticidade, confidencialidade, rastreabilidade e estrita conformidade com a legislação vigente.

---

## Documentação Técnico-Científica de Segurança e Conformidade (Teacher Hub)

---

## 1. Visão Geral do Sistema (Requisito 6.1)
O **Teacher Hub** é uma aplicação web desenvolvida em Python 3 utilizando o framework Django (versão `config_app`). O sistema possui arquitetura focada em autenticação segura, verificação de dois fatores (2FA/TOTP), imutabilidade de logs de auditoria e conformidade com a Lei Geral de Proteção de Dados Pessoais (LGPD - Lei nº 13.709/2018).

---

## 2. Autenticação e Gestão de Credenciais (Requisitos 1.1 - 1.12, 6.4)

### 2.1 Hash Criptográfico, Salt e Parâmetros de Custo (Requisitos 1.1, 1.2, 1.3, 1.4)
O sistema estende o algoritmo **PBKDF2 com HMAC-SHA256** do Django através da classe customizada `PBKDF2PasswordHasherCustom` presente em `config_app/hashers.py`:

* **Salt Único:** Cada senha utiliza um salt aleatório gerado dinamicamente no cadastro pelo Django (`django.utils.crypto.get_random_string`).
* **Parâmetros de Custo:** Configurado explicitamente para **600.000 iterações** (`iterations = 600000`). O custo elevado visa mitigar ataques de força bruta offline e quebra de hashes por dicionário ou GPU.
* **Armazenamento:** O hash resultante é gravado no banco de dados com a estrutura `pbkdf2_sha256_custom$600000$salt$hash`.

```python
# Arquivo: config_app/hashers.py
from django.contrib.auth.hashers import PBKDF2PasswordHasher

class PBKDF2PasswordHasherCustom(PBKDF2PasswordHasher):
    algorithm = 'pbkdf2_sha256_custom'
    iterations = 600000

```

### 2.2 Autenticação de Dois Fatores (2FA / TOTP) (Requisitos 1.5, 1.6)

* **Algoritmo TOTP:** A aplicação utiliza tokens baseados em tempo (RFC 6238) integrados pelo modelo `PerfilTOTP` na app `authenticate_user`.
* **Armazenamento Criptografado:** O segredo base do TOTP (`secret`) é armazenado cifrado no banco de dados.
* **Fluxo Pós-Autenticação Primária:** Após validar usuário e senha, a view `login_view` redireciona para `/auth/verificar-2fa/`. O acesso é retido até que a view `verificar_2fa` valide o token temporário de 6 dígitos gerado no aplicativo autenticador do usuário. Após o sucesso, a flag `request.session['2fa_verified'] = True` é gravada na sessão.

### 2.3 Gerenciamento e Invalidação de Sessão (Requisitos 1.9, 1.10)

Definido no arquivo `config_app/settings.py`:

* **Tempo de Expiração:** `SESSION_COOKIE_AGE = 1800` (expiração estrita em 30 minutos / 1800 segundos).
* **Encerramento ao Fechar o Navegador:** `SESSION_EXPIRE_AT_BROWSER_CLOSE = True`.
* **Invalidação no Logout:** A view `logout_view` invoca `auth_logout(request)` e limpa os dados de sessão.

### 2.4 Proteção Contra Força Bruta (Requisito 1.11)

A proteção no login é realizada com limitação de taxa (*rate limiting*) utilizando o decorador `@ratelimit(key='ip', rate='5/m', block=True)` em `authenticate_user/views.py`. Requisições consecutivas provenientes do mesmo endereço IP que excederem 5 tentativas por minuto são bloqueadas automaticamente.

### 2.5 Documentação do Fluxo de Autenticação e Arquitetura (Requisitos 1.7, 1.8, 1.12, 6.2, 6.3)

#### 2.5.1 Arquitetura Visual do Sistema (Requisito 6.2)
A arquitetura do **Teacher Hub** foi estruturada em três camadas independentes (Modelo C4), garantindo a separação clara de responsabilidades entre o cliente, a lógica de negócio e o armazenamento seguro:

1. **Camada Cliente (Front-End):** Interface Web construída com templates HTML5, CSS3 e JavaScript. O segundo fator de autenticação (2FA) interage diretamente com aplicativos leitores de TOTP RFC 6238 (ex.: Google Authenticator, Aegis).
2. **Camada de Aplicação (Back-End / Django):** Processa as requisições via middlewares e decorators de segurança (`@ratelimit`), gerenciando os módulos das aplicações `authenticate_user` e `compliance`, além do hasher customizado de senhas.
3. **Camada de Dados e Segurança:** Armazena a persistência de dados relacional e gerencia a criptografia simétrica (AES-256 Fernet) e a integridade de logs (HMAC-SHA256) utilizando chaves configuradas via variáveis de ambiente (`CRYPTO_KEY` e `LOG_INTEGRITY_KEY`).

<img width="1222" height="302" alt="Diagrama de Arquitetura Visual _ Visão C4" src="https://github.com/user-attachments/assets/172ddb48-d534-40c4-b520-109211d2f0a1" />

---

#### 2.5.2 Fluxo de Autenticação e Dados (Requisitos 1.7, 1.8, 1.12, 6.3)
O processo de autenticação garante a verificação rigorosa de credenciais e fatores de segurança antes de conceder acesso às rotas protegidas da aplicação:

1. **Tentativa de Acesso:** O usuário submete o formulário de login (`POST /auth/login/`).
2. **Verificação de Rate Limit:** O decorator `@ratelimit(key='ip', rate='5/m', block=True)` valida se o IP não excedeu 5 requisições por minuto. Caso exceda, retorna `HTTP 429`.
3. **Autenticação Primária:** O sistema valida a senha utilizando PBKDF2 com HMAC-SHA256 e 600.000 iterações.
   - **Falha:** Registra log de auditoria imutável (`LOGIN_FALHA`) com assinatura HMAC e mantém o usuário na tela de login.
   - **Sucesso:** Armazena o ID do usuário na sessão pré-2FA e redireciona para `/auth/verificar-2fa/`.
4. **Validação do Segundo Fator (TOTP):** O usuário digita o código de 6 dígitos. O sistema decifra o segredo armazenado em banco via AES-256 Fernet e valida o token temporal.
   - **Falha:** Registra log de auditoria (`2FA_FALHA`).
   - **Sucesso:** Registra log de auditoria (`LOGIN_SUCESSO`), define `request.session['2fa_verified'] = True` e redireciona para `/home/`.

<img width="562" height="782" alt="Diagrama de Fluxo e Sequência" src="https://github.com/user-attachments/assets/a5043302-0fdc-4cf7-81cc-3bc9e92e29e3" />


---

## 3. Recuperação de Senha (Requisitos 2.1 - 2.7)

### 3.1 Tokens Criptográficos e Expiração (Requisitos 2.1, 2.2, 2.3, 2.4, 2.5)

* A redefinição de senha utiliza a infraestrutura de `django.contrib.auth.views` mapeada em `config_app/urls.py`.
* **Token Criptograficamente Seguro:** O token é gerado com base no timestamp, no hash atual da senha e em dados do usuário.
* **Expiração Limite:** Configurada em `config_app/settings.py` como `PASSWORD_RESET_TIMEOUT = 900` (o token expira em exatamente 15 minutos / 900 segundos).
* **Invalidação Pós-Uso:** Assim que a senha é alterada, o hash da senha no banco muda, invalidando automaticamente qualquer link de recuperação anterior.

### 3.2 Registro do Processo em Logs (Requisitos 2.6, 2.7)

As tentativas e conflitos no fluxo de recuperação de senha são registrados na tabela `IntegridadeLog` através do módulo `authenticate_user/log_integrity.py` com as ações `'SOLICITACAO_RECOVERY'`, `'RECOVERY_SUCESSO'` e `'RECOVERY_FALHA'`.

---

## 4. Criptografia e Comunicação Segura (Requisitos 3.1 - 3.8, 6.5)

### 4.1 Comunicação Cifrada (TLS/HTTPS) (Requisitos 3.1, 3.2, 3.3)

Configurações de segurança ativas em `config_app/settings.py`:

* `SECURE_SSL_REDIRECT = True`: Redireciona conexões HTTP para HTTPS.
* `SESSION_COOKIE_SECURE = True` e `CSRF_COOKIE_SECURE = True`: Assegura que cookies não trafeguem em conexões não cifradas.
* `SESSION_COOKIE_HTTPONLY = True`: Impede leitura dos cookies por scripts client-side.
* **Certificado TLS:** Suporte local configurado através do arquivo de certificado em `certificate/ca.pem`.

### 4.2 Criptografia em Repouso e Chaves (Requisitos 3.4, 3.5, 3.6, 3.7, 3.8)

* **Algoritmo:** **AES-256** (via `cryptography.fernet.Fernet`) implementado no módulo `authenticate_user/crypto.py`.
* **Dado Cifrado:** O campo `secret` da tabela `PerfilTOTP` é criptografado antes da gravação no banco de dados.
* **Proteção de Chaves:** A chave de criptografia é recuperada das variáveis de ambiente (`os.getenv('CRYPTO_KEY')`), evitando hardcode no código-fonte.

```python
# Arquivo: authenticate_user/crypto.py
import os
from cryptography.fernet import Fernet

def get_fernet():
    key = os.getenv('CRYPTO_KEY')
    if not key:
        raise ValueError("A variável de ambiente CRYPTO_KEY não foi definida.")
    return Fernet(key.encode())

def encrypt_secret(secret_text: str) -> str:
    f = get_fernet()
    return f.encrypt(secret_text.encode()).decode()

def decrypt_secret(encrypted_text: str) -> str:
    f = get_fernet()
    return f.decrypt(encrypted_text.encode()).decode()

```

---

## 5. Mapeamento, Governança e Conformidade com a LGPD (Requisitos 4.1 - 4.11)

### 5.1 Inventário de Dados Pessoais Coletados (Data Mapping) (Requisito 4.1)

Com base estrita no modelo de dados do Django (`User` nativo e `PerfilTOTP`) e formulários da aplicação, o mapeamento do sistema engloba os seguintes campos:

| Campo / Dado | Tipo no Banco | Origem / Coleta | Categoria LGPD |
| --- | --- | --- | --- |
| `username` | String | Formulário de Cadastro (`cadastro.html`) | Credencial / Identificador |
| `email` | String | Formulário de Cadastro (`cadastro.html`) | Contato / Pessoal |
| `first_name` | String | Formulário de Cadastro (`cadastro.html`) | Pessoal (Identificação) |
| `last_name` | String | Formulário de Cadastro (`cadastro.html`) | Pessoal (Identificação) |
| `password` | Hash PBKDF2 | Formulário de Cadastro (`cadastro.html`) | Credencial de Acesso |
| `aceita_comunicacoes` | Booleano | Checkbox do Cadastro / Modal Termos | Preferência / Consentimento |
| `data_consentimento` | DateTime | Captura Automática no Cadastro | Registro de Consentimento |
| `secret` (TOTP) | String (AES-256) | Gerado no Setup 2FA (`qrcode.html`) | Autenticação / Segurança |
| Endereço IP | String | Coleta de Rede / Requisição | Dado Técnico / Log |

---

### 5.2 Associando Dados às Finalidades e Bases Legais (Requisito 4.2)

| Dado Pessoal | Finalidade Principal | Base Legal (LGPD) | Prazo de Retenção |
|---|---|---|---|
| `username` / `password` | Autenticação e acesso à plataforma | Art. 7º, V (Execução de Contrato) | Enquanto o cadastro for ativo |
| `email` | Comunicação, recuperação de conta e login | Art. 7º, V (Execução de Contrato) | Enquanto o cadastro for ativo |
| `first_name` / `last_name` | Personalização da interface do usuário | Art. 7º, V (Execução de Contrato) | Enquanto o cadastro for ativo |
| `aceita_comunicacoes` | Envio de e-mails informativos | Art. 7º, I (Consentimento) | Até a revogação do titular |
| `secret` (TOTP) | Segundo fator de autenticação (2FA) | Art. 7º, IX (Legítimo Interesse / Segurança) | Enquanto o 2FA estiver ativo |
| Endereço IP / Logs | Segurança e auditoria de acessos | Art. 7º, IX (Legítimo Interesse) / Art. 15 | Conforme ciclo de retenção de logs |

---

### 5.3 Análise do Princípio da Minimização de Dados (Requisito 4.3)

Análise de estrita necessidade baseada nos campos existentes no código:

| Campo | Essencial? | Justificativa Técnica | Aplicação do Princípio |
| --- | --- | --- | --- |
| `username` | ✓ SIM | Identificador único de acesso na aplicação | Coletado apenas o necessário para login. |
| `email` | ✓ SIM | Requisito funcional para envio de token de senha | Coletado e validado via formulário. |
| `first_name` / `last_name` | ✓ SIM | Usado para identificação na UI (`truncatewords:2`) | Sem coleta de documentos ou dados excedentes. |
| `aceita_comunicacoes` | ✓ SIM | Armazena a manifestação de vontade | Checkbox desmarcado por padrão (opt-in). |
| `secret` (TOTP) | ✓ SIM | Indispensável para o segundo fator de segurança | Armazenado estritamente cifrado em AES-256. |

---

### 5.4 Registro de Consentimento e Direitos do Titular (Requisitos 4.4 - 4.11)

A app `compliance` disponibiliza as funcionalidades para o cumprimento dos direitos previstos na LGPD:

* **Registro de Consentimento (4.4, 4.5, 4.7):** O modelo `PerfilTOTP` grava o checkbox `aceita_comunicacoes` e registra o timestamp exato em `data_consentimento` no ato do cadastro.
* **Revogação de Consentimento (4.6):** A view `compliance_home` permite alterar as preferências de consentimento a qualquer momento.
* **Consulta Aos Dados (4.8):** A view `my_data_view` renderiza `templates/compliance/my_data.html`, exibindo todos os dados armazenados do usuário.
* **Exportação dos Dados (4.9):** A view `export_my_data` gera um arquivo estruturado no formato **JSON** contendo as informações do titular.
* **Exclusão de Conta / Expurgo (4.10, 4.11):** A view `delete_account` processa a remoção do registro do usuário e de seus dados associados do banco de dados.

> **[INSERIR IMAGEM: Print das telas da App Compliance - Consulta, Exportação JSON e Exclusão de Conta]**

---

## 6. Auditoria e Logs Criptográficos Imutáveis (Requisitos 5.1 - 5.4)

### 6.1 Assinatura HMAC e Encadeamento de Logs (Requisitos 5.1, 5.2, 5.3)

A integridade dos registros de auditoria é mantida na tabela `IntegridadeLog` pelo módulo `authenticate_user/log_integrity.py`:

* **Ações Monitoradas:** Registra eventos de login, falhas de senha, falhas de 2FA e solicitações de recuperação.

* **Campos Registrados:** `usuario`, `acao`, `ip`, `timestamp`, `hash_anterior` e `hash_atual`.
* **Cálculo da Assinatura:** O hash do log atual encadeia o hash do registro imediatamente anterior e utiliza a chave secreta do servidor `LOG_INTEGRITY_KEY`:

```python
# Arquivo: authenticate_user/log_integrity.py
import hmac
import hashlib
from django.conf import settings

def gerar_hash_log(usuario, acao, ip, timestamp_str, hash_anterior):
    conteudo = f"{usuario}|{acao}|{ip}|{timestamp_str}|{hash_anterior}"
    key = getattr(settings, 'LOG_INTEGRITY_KEY', 'chave_secreta_default').encode('utf-8')
    return hmac.new(key, conteudo.encode('utf-8'), hashlib.sha256).hexdigest()

```

### 6.2 Verificação Automática de Integridade (Requisitos 5.3, 5.4)

A validação da cadeia contra alterações não autorizadas no banco de dados é realizada via comando customizado em `authenticate_user/management/commands/verify_logs.py`:

```bash
python manage.py verify_logs

```

O script percorre sequencialmente todos os registros recalculando o HMAC e comparando com `hash_anterior`. Se houver adulteração em qualquer linha, a quebra de integridade é apontada com o ID do registro afetado.

> **[INSERIR IMAGEM: Print da Execução do Comando `python manage.py verify_logs` no Terminal]**

---

## 7. Diagrama de Arquitetura e Ativos do Sistema (Requisitos 6.2, 6.6)

### 7.1 Ativos do Sistema Mapeados (Requisito 6.6)

1. **Servidor Web / WSGI:** Processo Python/Django rodando com Gunicorn (`config_app.wsgi`).
2. **Banco de Dados Relacional:** Armazena usuários, hashes PBKDF2, perfis TOTP (AES-256) e a tabela `IntegridadeLog`.
3. **Chaves de Segurança:** Variáveis de ambiente `CRYPTO_KEY` e `LOG_INTEGRITY_KEY`.
4. **Sessões HTTP:** Gerenciadas via cookies `HttpOnly` e `Secure` com expiração de 30 min.

### 7.2 Diagrama de Arquitetura (Requisito 6.2)

> **[INSERIR DIAGRAMA DE ARQUITETURA DO SISTEMA AQUI]**
> *(Representar visualmente o fluxo: Navegador do Usuário -> HTTPS / TLS -> App Django `config_app` -> Middlewares/Decorators de Segurança -> Banco de Dados Relacional)*

---

## 8. Análise de Ameaças e Contramedidas (Requisitos 6.7, 6.8)

| ID | Ameaça Identificada | Risco Associado | Contramedida Implementada no Código |
| --- | --- | --- | --- |
| **R01** | Ataque de Força Bruta | Descoberta de senhas por tentativas automatizadas | Decorador `@ratelimit(rate='5/m')` no login. |
| **R02** | Leitura de hashes de senha via vazamento de banco | Vazamento de credenciais | PBKDF2 com HMAC-SHA256 e 600.000 iterações. |
| **R03** | Adulteração de Logs no Banco de Dados | Apagamento de rastros por atacantes | Encadeamento por hash HMAC-SHA256 (`verify_logs`). |
| **R04** | Interceptação de tráfego HTTP | Captura de tokens e senhas em trânsito | `SECURE_SSL_REDIRECT = True` e cookies `Secure`/`HttpOnly`. |
| **R05** | Exposição da Chave TOTP no banco | Bypassing da autenticação de 2 fatores | Criptografia simétrica AES-256 no campo `secret`. |
| **R06** | Não conformidade com a LGPD | Infração regulatória por retenção indevida | Endpoints nativos de exclusão e exportação JSON. |

---

## 9. Testes de Segurança Realizados e Resultados (Requisitos 6.9, 6.10)

> **[PREENCHER O ESPAÇO ABAIXO COM OS DADOS E PRINTS DOS SEUS TESTES LOCAIS]**

### 9.1 Teste de Rate Limit no Login (Força Bruta)

* **Procedimento:** Executar 6 requisições de login consecutivas em menos de 1 minuto a partir do mesmo IP.
* **Resultado Esperado:** A partir da 6ª tentativa, a aplicação deve retornar o bloqueio HTTP 429 (Too Many Requests).
* **Evidência:**

### 9.2 Teste de Integridade de Logs (`verify_logs`)

* **Procedimento:** Executar o comando `python manage.py verify_logs` no terminal.
* **Resultado Esperado:** Mensagem de sucesso confirmando a integridade de todos os registros encadeados.
* **Evidência:**

### 9.3 Teste de Exportação de Dados (LGPD)

* **Procedimento:** Acessar a opção de exportação de dados no painel de conformidade e baixar o arquivo JSON.
* **Resultado Esperado:** Download do arquivo contendo os dados cadastrais do titular.
* **Evidência:**

---

## 10. Uso de Artigos Científicos e Normas Técnicas (Requisito 6.11)

1. **NIST SP 800-63B (Digital Identity Guidelines):** Orientou o uso de PBKDF2 com 600k iterações e a adoção de autenticação TOTP.
2. **OWASP Top 10 (2021):** Embasou a proteção contra falhas de identificação (A07:2021) e falhas de integridade (A08:2021).
3. **ISO/IEC 27001 (Controle A.12.4):** Embasou o controle de registros de auditoria com mecanismos anti-adulteração.

---

## 11. Referências Bibliográficas Normalizadas (Requisito 6.12)

* BRASIL. **Lei nº 13.709, de 14 de agosto de 2018**. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Diário Oficial da União, 2018.
* BRYANT, Randal E.; O’HALLARON, David R. **Computer Systems: A Programmer’s Perspective**. 3. ed. Boston: Pearson, 2016.
* DAUZON, Samuel; BENDORAITIS, Aidas; RAVINDRAN, Arun. **Django: Web Development With Python**. Birmingham, UK: Packt Publishing, 2016.
* DJANGO SOFTWARE FOUNDATION. **Security in Django**. Django Documentation, Version 5.2, 2025. Disponível em: <https://docs.djangoproject.com/en/5.2/topics/security/>. Acesso em: 12 out. 2026.
* INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. **ISO/IEC 27001: Information security, cybersecurity and privacy protection — Information security management systems — Requirements**. Geneva: ISO, 2022.
* NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Guide for Applying the Risk Management Framework to Federal Information Systems: A Security Life Cycle Approach**. Gaithersburg, MD: NIST, 2010. (NIST Special Publication 800-37, Rev. 1).
* NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Digital Identity Guidelines: Authentication and Lifecycle Management**. Gaithersburg, MD: NIST, 2017. (NIST Special Publication 800-63B).
* OWASP FOUNDATION. **OWASP Top 10:2021 - The Ten Most Critical Web Application Security Risks**. OWASP, 2021. Disponível em: <https://owasp.org/Top10/>. Acesso em: 12 out. 2026.
* THOMAS, David; HUNT, Andrew. **O programador pragmático: sua jornada até a maestria**. 2. ed. Porto Alegre: Bookman, 2026.