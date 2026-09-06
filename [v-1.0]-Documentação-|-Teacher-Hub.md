# Teacher Hub - Módulo 1: Autenticação e Gestão de Credenciais

## Visão Geral do Projeto

O Teacher Hub é uma plataforma de gestão educacional voltada para a rotina docente, desenvolvida no âmbito do Projeto Integrador. O objetivo do sistema é centralizar as tarefas pedagógicas e administrativas do professor, reduzindo o tempo despendido em processos burocráticos.

Este documento consolida a documentação técnica e as evidências práticas da primeira entrega oficial, focada estritamente no **Módulo 1: Autenticação, Gestão de Credenciais e Segurança da Aplicação**.

---

## Instruções para Execução do Projeto

### 1. Clonar o repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd Projeto-Integrador-main
```

### 2. Criar e ativar o ambiente virtual

```bash
python -m venv venv
```

**No Windows:**

```powershell
.\venv\Scripts\activate
```

**No Linux/macOS:**

```bash
source venv/bin/activate
```

### 3. Instalar os pacotes necessários

```bash
pip install -r requirements.txt
```

### 4. Aplicar as migrações do banco de dados

```bash
python manage.py migrate
```

### 5. Iniciar o servidor local de desenvolvimento

```bash
python manage.py runserver
```

---

## Mapeamento dos Requisitos e Implementação Técnica

### Req 1.1: Uso de hash criptográfico seguro para senhas

* **Status no Projeto:** Implementado no back-end.
* **Localização no Código:** `config_app/settings.py`, `config_app/hashers.py` e `authenticate_user/views.py`.
* **Detalhamento Técnico:** A aplicação utiliza o algoritmo Argon2id, vencedor da Password Hashing Competition, definido como o hasher principal do Django através da classe customizada `CustomArgon2PasswordHasher`. O cadastro de novos usuários em `authenticate_user/views.py` invoca nativamente o método `user.set_password(senha)`, assegurando que nenhuma senha seja persistida em texto puro.

### Req 1.2: Parâmetros de custo do hash configurados e justificados

* **Status no Projeto:** Implementado e configurado.
* **Localização no Código:** `config_app/hashers.py`.
* **Detalhamento Técnico:** A classe `CustomArgon2PasswordHasher` estende `Argon2PasswordHasher` e estabelece parâmetros explícitos de custo computacional:

  * `time_cost = 3`: define 3 iterações sobre a memória, mitigando ataques de força bruta online sem comprometer o tempo de resposta da aplicação.
  * `memory_cost = 65536`: aloca 64 MB de memória RAM dedicada para cada derivação de chave, inviabilizando ataques massivos paralelizados por meio de hardware dedicado como GPUs e ASICs.
  * `parallelism = 4`: distribui o processamento em 4 threads simultâneas de execução.

### Req 1.3: Uso de salt criptográfico único por usuário

* **Status no Projeto:** Implementado nativamente no pipeline criptográfico.
* **Localização no Código:** `config_app/hashers.py` e biblioteca de hashing do Django.
* **Detalhamento Técnico:** O hasher gera um salt criptográfico exclusivo e aleatório com alta entropia para cada operação de criação ou alteração de senha. Esse fator garante que senhas idênticas digitadas por usuários distintos resultem em strings criptográficas completamente diferentes, neutralizando ataques por meio de tabelas pré-computadas (Rainbow Tables).

### Req 1.4: Armazenamento correto do hash e salt

* **Status no Projeto:** Implementado na camada de persistência.
* **Localização no Código:** `authenticate_user/views.py` (função `cadastro`) e schema de banco de dados (`auth_user`).
* **Detalhamento Técnico:** O valor gerado e armazenado na coluna `password` segue rigorosamente o padrão serializado do algoritmo:

```text
argon2$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>
```

### Req 1.5: Autenticação de dois fatores (2FA) implementada

* **Status no Projeto:** Implementado de ponta a ponta (Fullstack).
* **Localização no Código:** `authenticate_user/models.py`, `authenticate_user/views.py`, `templates/qrcode.html` e `templates/autenticar.html`.
* **Detalhamento Técnico:** Foi modelada a entidade `User2FA` vinculada em relação de um-para-um (`OneToOneField`) com o modelo de usuário do Django. Utiliza a biblioteca `pyotp` para geração de segredos randômicos em Base32 (`pyotp.random_base32()`). A interface disponibiliza o provisionamento visual via QR Code gerado em tempo de execução (`qrcode` + `io.BytesIO`) para sincronização com aplicativos como Microsoft Authenticator e Google Authenticator.

### Req 1.6: Validação do 2FA após autenticação primária

* **Status no Projeto:** Implementado e integrado ao fluxo de login.
* **Localização no Código:** `authenticate_user/views.py` (views `login` e `validar_2fa`), `templates/login.html` e `templates/verificar_2fa.html`.
* **Detalhamento Técnico:** A função `login` autentica as credenciais primárias (usuário e senha) via `authenticate()`. Caso o usuário possua a flag `is_2fa_active` habilitada em seu cadastro, o identificador do usuário é retido temporariamente na sessão e o navegador é redirecionado para a tela de verificação (`validar_2fa`). O código TOTP de 6 dígitos informado pelo usuário é checado contra a chave secreta através de `totp.verify(token)`. A sessão definitiva só é aberta com `auth_login()` se o código de 6 dígitos for válido.

### Req 1.7: Fluxo de autenticação documentado

* **Status no Projeto:** Documentado nesta entrega.
* **Detalhamento do Fluxo:**

1. O usuário preenche usuário e senha na interface de login e submete o formulário.
2. A camada de segurança avalia eventuais limites de tentativas incorretas via middleware.
3. O back-end compara a senha recebida com o hash Argon2id persistido.
4. Em caso de credenciais inválidas, a aplicação retorna mensagem de erro visual para a tela.
5. Havendo sucesso nas credenciais primárias, o sistema verifica a existência de 2FA ativo para a conta:

   * Se o 2FA não estiver ativo, a sessão de login é aberta imediatamente e o usuário é direcionado para a área restrita.
   * Se o 2FA estiver ativo, o usuário é direcionado para a tela de desafio do token de 6 dígitos.
6. O usuário digita o token gerado pelo seu aplicativo autenticador.
7. O back-end valida o token temporal. Se for aceito, a sessão definitiva é consolidada e a área autenticada é exibida.

### Req 1.8: Evidências funcionais

* **Status no Projeto:** Estrutura reservada para anexação das evidências de front-end, logs e banco de dados.
* **Detalhamento:** As seções de captura visual e saídas de terminal estão devidamente reservadas na seção de Evidências deste documento.

### Req 1.9: Sessões com tempo de expiração

* **Status no Projeto:** Configurado no back-end e gerenciado via cookies.
* **Localização no Código:** `config_app/settings.py`.
* **Detalhamento Técnico:** Foram configuradas as diretivas `SESSION_COOKIE_AGE = 1800` (estabelecendo a validade máxima da sessão em 30 minutos de inatividade) e `SESSION_EXPIRE_AT_BROWSER_CLOSE`, garantindo que o ciclo de vida do cookie de autenticação seja controlado pelo servidor. O decorador `@login_required` protege as views restritas, redirecionando o usuário para o login caso a sessão expire.

### Req 1.10: Invalidação de sessão no logout

* **Status no Projeto:** Implementado no front-end e no back-end.
* **Localização no Código:** `authenticate_user/views.py` (função `logout_view`), `authenticate_user/urls.py` e `templates/home.html`.
* **Detalhamento Técnico:** A barra lateral da interface restrita conta com o botão **"Fazer Log Out"** apontando para a view de revogação de credenciais. No back-end, o método `django.contrib.auth.logout(request)` é executado, destruindo a sessão no armazenamento do servidor, invalidando o cookie e redirecionando a navegação para a tela de login.

### Req 1.11: Proteção contra força bruta

* **Status no Projeto:** Implementado via middleware e integração na tela de login.
* **Localização no Código:** `config_app/settings.py` e `templates/login.html`.
* **Detalhamento Técnico:** Integração com a biblioteca `django-axes` atuando na pilha de middlewares (`axes.middleware.AxesMiddleware`). O componente monitora o endereço de IP e as tentativas de login com falha, bloqueando temporariamente o acesso do cliente ao exceder o limite estabelecido. A interface trata a resposta informando o bloqueio ao usuário.

### Req 1.12: Justificativas técnicas documentadas

* **Status no Projeto:** Documentado nesta entrega.
* **Detalhamento:** A escolha do framework Django atende à necessidade de um ecossistema com suporte maduro a módulos de segurança, proteção nativa contra CSRF, ORM robusto e flexibilidade para substituição de algoritmos de hashing. A combinação de Argon2id e autenticação TOTP (RFC 6238) foi adotada para atender às recomendações modernas de segurança da informação (OWASP), garantindo alta resistência a ataques direcionados e vazamento de credenciais.

---

## Dossiê de Evidências e Testes de Funcionamento

### Evidência 1: Registro do Hash Argon2id e Salt no Banco de Dados

**Requisitos relacionados:** Req 1.1, Req 1.3 e Req 1.4.

Demonstração do registro do usuário no banco de dados contendo o hash e salt gerados pelo algoritmo configurado.

<img width="908" height="214" alt="database_pasword" src="https://github.com/user-attachments/assets/b5b79710-bf60-48f6-94d8-13c6f4e5bde3" />

### Evidência 2: Tela de Cadastro de Usuário no Front-end

Demonstração da interface de cadastro de credenciais com validações em funcionamento.

<img width="1366" height="662" alt="01_cadastro_preenchido" src="https://github.com/user-attachments/assets/42eab276-b65c-4247-a5af-d709959300c3" />

<img width="1360" height="672" alt="02_cadastro_feito_qr_code" src="https://github.com/user-attachments/assets/1098bf12-2cac-43de-9314-a935f49b1995" />


### Evidência 3: Configuração e Leitura de QR Code para 2FA

**Requisito relacionado:** Req 1.5.

Demonstração da geração do QR Code para leitura no aplicativo autenticador.

<img width="1360" height="672" alt="02_cadastro_feito_qr_code" src="https://github.com/user-attachments/assets/618c311f-fa6e-4cb1-a437-bd2d1920a4dc" />

### Evidência 4: Desafio e Validação de 2FA no Login

**Requisito relacionado:** Req 1.6.

Demonstração do formulário de inserção dos 6 dígitos e validação de acesso.

<img width="1357" height="654" alt="03_verifica_mfa" src="https://github.com/user-attachments/assets/2228970a-76e3-4c50-98a2-59092246fd16" />

### Evidência 5: Área Autenticada e Encerramento de Sessão via Logout

**Requisitos relacionados:** Req 1.9 e Req 1.10.

Demonstração da tela principal logada e funcionamento do botão de encerramento da sessão.

<img width="1366" height="668" alt="04_area_autenticada" src="https://github.com/user-attachments/assets/c093761b-1f91-41b7-8b8a-fefbabdb16bf" />

### Evidência 6: Bloqueio por Tentativas Excessivas / Força Bruta

**Requisito relacionado:** Req 1.11.

Demonstração do comportamento da aplicação e bloqueio após repetidas tentativas inválidas.

<img width="1366" height="661" alt="05_axes_interface_lockout" src="https://github.com/user-attachments/assets/141a3b90-4364-4db1-9e46-4106d65932f2" />

<img width="1348" height="412" alt="06_shell_lockout" src="https://github.com/user-attachments/assets/af65a649-91bd-4e9c-8c0f-27f742e6ea8b" />

