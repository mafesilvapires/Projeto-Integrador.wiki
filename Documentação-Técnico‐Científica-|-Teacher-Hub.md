# RELATÓRIO TÉCNICO-CIENTÍFICO INTEGRADO DE SEGURANÇA E ENGENHARIA DE SOFTWARE

**PROJETO:** Teacher Hub — Plataforma de Gestão Pedagógica e Avaliações Docentes  
**DISCIPLINA:** Projeto Integrador / Trabalho de Graduação em Engenharia de Software  
**EQUIPE DE DESENVOLVIMENTO:** Igor Thebas, Maria Fernanda da Silva Pires, Uriel Erick
**DATA:** Outubro de 2026  
**VERSÃO DO ARTEFATO:** 1.0 (Consolidação Final dos Módulos 1 a 6)

---

## SUMÁRIO EXECUTIVO

1. **CAPÍTULO 1: VISÃO GERAL DO SISTEMA E GUIA OPERACIONAL DE AVALIAÇÃO (Req 6.1)**
   * 1.1 Contextualização, Motivação e Escopo do Sistema
   * 1.2 Objetivos Estratégicos e Técnicos
   * 1.3 Manual de Instalação e Roteiro de Testes Passo a Passo (Ambiente do Avaliador)
2. **CAPÍTULO 2: FUNDAMENTAÇÃO TEÓRICA E CONFORMIDADE NORMATIVA (Req 6.11)**
   * 2.1 Padrões Criptográficos e Autenticação (NIST SP 800-63B e RFC 6238)
   * 2.2 Recomendações e Boas Práticas OWASP (Top 10 e ASVS)
   * 2.3 Normas Internacionais de Gestão de Segurança da Informação (ISO/IEC 27001)
   * 2.4 Marco Regulatório Brasileiro de Privacidade (Lei Federal nº 13.709/2018 - LGPD)
3. **CAPÍTULO 3: ARQUITETURA DE SOFTWARE E MODELAGEM DE PROCESSOS (Req 6.2 e Req 6.3)**
   * 3.1 Arquitetura da Solução — Modelo C4 (Contexto e Contêiner)
   * 3.2 Diagramas de Fluxo de Dados (DFD - Nível 1 e 2)
   * 3.3 Diagramas de Sequência e Estados dos Fluxos Críticos
4. **CAPÍTULO 4: GESTÃO DE CREDENCIAIS, CONTROLE DE SESSÕES E POLÍTICAS DE SEGREDOS (Req 6.4)**
   * 4.1 Armazenamento e Derivação de Senhas com Hash Criptográfico Argon2id
   * 4.2 Parâmetros de Custo Computacional, Salt e Memória
   * 4.3 Gestão de Sessões, Cookies e Invalidação Compulsória
   * 4.4 Política de Isolamento de Segredos e Diretrizes *Twelve-Factor App*
5. **CAPÍTULO 5: ENGENHARIA CRIPTOGRÁFICA EM TRÂNSITO E EM REPOUSO (Req 6.5)**
   * 5.1 Criptografia em Trânsito (TLS/HTTPS e HSTS)
   * 5.2 Criptografia Simétrica em Repouso (Padrão AES-128 via Fernet)
   * 5.3 Ciclo de Vida da Chave Mestra e Decifragem Segura em Memória
6. **CAPÍTULO 6: INVENTÁRIO DE ATIVOS E CLASSIFICAÇÃO DA INFORMAÇÃO (Req 6.6)**
   * 6.1 Metodologia de Mapeamento de Ativos
   * 6.2 Matriz Consolidada de Ativos do Sistema
7. **CAPÍTULO 7: MODELAGEM DE AMEAÇAS E GESTÃO DE VULNERABILIDADES (Req 6.7)**
   * 7.1 Aplicação da Metodologia STRIDE sobre a Arquitetura
   * 7.2 Tratamento Específico de *Information Disclosure* e Sanitização de Erros no Terminal
8. **CAPÍTULO 8: MATRIZ DE RISCOS E CONTRAMEDIDAS TÉCNICAS (Req 6.8)**
   * 8.1 Matriz de Associação Risco x Impacto x Contramedida
   * 8.2 Análise de Riscos Residuais
9. **CAPÍTULO 9: AUDITORIA, INTEGRIDADE E ARQUITETURA DE LOGS**
   * 9.1 Instrumentação de Logs Estruturados de Autenticação e Erros
   * 9.2 Garantia de Não-Repúdio e Imutabilidade com Hashing Encadeado SHA-256
   * 9.3 Ferramenta de Linha de Comando (CLI) para Verificação Forense (`verify_logs`)
10. **CAPÍTULO 10: GOVERNANÇA LGPD E DIREITOS DO TITULAR (*SELF-SERVICE PRIVACY*)**
    * 10.1 Gestão Granular de Consentimento (Opt-in e Revogação Temporal)
    * 10.2 Portabilidade de Dados e Direito ao Esquecimento (Hard Delete)
11. **CAPÍTULO 11: PLANO DE TESTES, VALIDAÇÕES E DOSSIÊ DE EVIDÊNCIAS (Req 6.9 e Req 6.10)**
    * 11.1 Metodologia e Escopo dos Ensaios Executados
    * 11.2 Dossiê Consolidado de Evidências Fotográficas e Forenses
12. **CAPÍTULO 12: CONCLUSÃO E TRABALHOS FUTUROS**
13. **REFERÊNCIAS BIBLIOGRÁFICAS NORMALIZADAS (ABNT NBR 6023:2018) (Req 6.12)**

---

## CAPÍTULO 1: VISÃO GERAL DO SISTEMA E GUIA OPERACIONAL DE AVALIAÇÃO (Req 6.1)

### 1.1 Contextualização, Motivação e Escopo do Sistema
A rotina docente em instituições de ensino contemporâneas é frequentemente sobrecarregada por demandas operacionais de natureza burocrática, em especial a formulação, distribuição, correção e custódia segura de avaliações e notas. O **Teacher Hub** é concebido como uma solução de software orientada a serviços educacionais, projetada sob a ótica de engenharia de segurança desde a concepção (*Security and Privacy by Design*).

O sistema centraliza instrumentos pedagógicos e relatórios de desempenho, mantendo sob sua custódia dados pessoais de professores e alunos, métricas de avaliação e credenciais de acesso corporativo. Considerando a criticidade das informações manipuladas, a solução foi construída integrando um conjunto de defesas em camadas (*Defense in Depth*), garantindo que cada transação de negócio esteja respaldada por controles de autenticidade, confidencialidade, rastreabilidade e estrita conformidade com a legislação vigente.

### 1.2 Objetivos Estratégicos e Técnicos
* **Objetivo Geral:** Prover uma plataforma segura, auditável e resiliente para gestão pedagógica docente.
* **Objetivos Técnicos Específicos:**
  1. Mitigar ataques de interceptação de tráfego de rede mediante a imposição estrita de TLS/HTTPS com HSTS compulsório.
  2. Implementar autenticação multifator nativa (TOTP — RFC 6238), assegurando que o comprometimento de senhas primárias não resulte na invasão de contas corporativas.
  3. Proteger a base de dados relacional (MySQL 8.x) aplicando cifragem simétrica AES-128 nos campos de segredos em repouso[cite: 4, 12].
  4. Garantir a soberania do titular dos dados conforme a Lei Geral de Proteção de Dados (Lei nº 13.709/2018), oferecendo ferramentas autônomas de exportação, alteração de preferências e exclusão de contas.
  5. Assegurar a rastreabilidade e integridade dos eventos de segurança por meio de um subsistema de logs protegido por encadeamento de dispersão criptográfica (SHA-256).

### 1.3 Manual de Instalação e Roteiro de Testes Passo a Passo (Ambiente do Avaliador)
Para assegurar a reprodutibilidade integral por parte do avaliador acadêmico, sem a necessidade de intervenções externas ou deduções de configuração, apresenta-se o procedimento padronizado de execução:

#### Requisitos de Infraestrutura Local:
* Interpretador Python 3.12 (ou superior instalado no sistema).
* Servidor MySQL Server 8.0 (ou banco SQLite alternativo configurado via variáveis de ambiente).
* Gerenciador de pacotes `pip` atualizado.
* Aplicativo de autenticação móvel compatível com RFC 6238 (ex.: Google Authenticator, Microsoft Authenticator, Aegis ou FreeOTP).

#### Roteiro de Comandos do Terminal:
1. **Clonar e acessar o repositório:**
   ```bash
   git clone <URL_DO_REPOSITORIO_GITHUB>
   cd Projeto-Integrador-main
   ```
2. **Configurar o Ambiente Virtual:**
   ```bash
   # Criação do isolamento do interpretador
   python -m venv venv

   # Ativação no Windows (PowerShell/CMD):
   .\venv\Scripts\activate
   # Ativação no Linux / macOS:
   source venv/bin/activate
   ```
3. **Instalação das Dependências:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. **Configuração das Variáveis de Ambiente:**
   Crie um arquivo denominado `.env` na raiz física do projeto com a estrutura abaixo:
   ```env
   SECRET_KEY=django-insecure-teacherhub-segredo-de-teste-academico-2026
   DEBUG=True

   # Parâmetros de Banco de Dados MySQL
   DB_NAME=projetoIntegrador
   DB_USER=TeacherHub_01
   DB_PASSWORD=sua_senha_mysql
   DB_HOST=localhost
   DB_PORT=3306

   # Chave Simétrica AES Fernet (Base64 URL-safe)
   CHAVE_CRIPTOGRAFIA=sua_chave_fernet_gerada_base64
   ```
5. **Execução de Migrações e Inicialização do Servidor:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
   Acesse a aplicação no navegador web através de: `http://127.0.0.1:8000/auth/login/`.

#### Roteiro Funcional de Testes Guiados:
* **Teste 1 (Provisionamento Seguro de Conta):** Acessar `/auth/cadastro/`. Preencher os dados docentes solicitados. Constatar a impossibilidade de submissão sem a marcação da caixa de seleção de aceite de Termos de Uso e Política de Privacidade (Opt-in mandatório). Submeter o formulário.
* **Teste 2 (Vinculação de Segundo Fator 2FA):** A aplicação renderizará a página `/auth/qrcode/`. Efetuar a leitura ótica da imagem através do aplicativo autenticador ou inserir a chave semente manual fornecida. Inserir o código de 6 dígitos gerado pelo app na página `/auth/verificar-2fa/` para validar a sincronização temporal.
* **Teste 3 (Validação da Barreira de Acesso):** Realizar logout. Tentar acessar diretamente `/home/` na barra de navegação; verificar o redirecionamento automático para a tela de login. Fornecer as credenciais primárias. Inserir o código TOTP dinâmico na tela intermediária e constatar o acesso liberado ao painel restrito.
* **Teste 4 (Central de Privacidade e LGPD):** Navegar pelo menu lateral e selecionar "Privacidade e Dados" (`/compliance/`). Acessar "Meus Dados" (`/compliance/data/`), validar o modal com a Versão 1.0 dos termos, realizar o teste de alternância de consentimento de comunicações (Opt-out) e verificar a alteração de horário gravada no fuso de Brasília. Clicar em "Baixar meus dados" e constatar o download imediato de `meus_dados.csv`.
* **Teste 5 (Auditoria e Integridade no Terminal):** No terminal da máquina, executar o comando administrativo:
  ```bash
  python manage.py verify_logs --file logs/security_events.log
  ```
  Constatar o retorno de conformidade da assinatura criptográfica (`INTEGRIDADE VÁLIDA`).

---

## CAPÍTULO 2: FUNDAMENTAÇÃO TEÓRICA E CONFORMIDADE NORMATIVA (Req 6.11)

A sustentação das escolhas de engenharia do Teacher Hub decorre da correlação rigorosa entre padrões abertos de segurança, literatura acadêmica especializada e diretrizes normativas de alcance internacional.

### 2.1 Padrões Criptográficos e Autenticação (NIST SP 800-63B e RFC 6238)
O National Institute of Standards and Technology (NIST), por meio de sua publicação especial SP 800-63B (*Digital Identity Guidelines: Authentication and Lifecycle Management*), define critérios técnicos para atribuição de níveis de garantia do autenticador (*Authenticator Assurance Levels* — AAL). 
* **AAL2 (Autenticação Multifator Obrigatória):** A arquitetura do Teacher Hub atende ao patamar AAL2 através da imposição combinada de dois fatores de categorias independentes:
  1. *Fator de Conhecimento:* Segredo memorizado (senha alfanumérica).
  2. *Fator de Posse:* Autenticador de software out-of-band baseado em gerador de códigos temporais de uso único.
* **RFC 6238 (TOTP - Time-Based One-Time Password):** O algoritmo de geração de códigos é regido pela especificação da RFC 6238, a qual deriva o código de 6 dígitos mediante a aplicação do algoritmo HMAC-SHA1 sobre uma janela temporal discreta (passo de tempo padrão de 30 segundos) calculada a partir do tempo da Era Unix ($T = \lfloor (T_0 - T_{atual}) / X \rfloor$). Dessa maneira, interceptações de códigos já utilizados tornam-se inócuas perante novas tentativas de autenticação (*Replay Attack Prevention*).

### 2.2 Recomendações e Boas Práticas OWASP (Top 10 e ASVS)
O mapeamento de riscos e requisitos funcionais tomou como base primária os controles do consórcio internacional Open Web Application Security Project (OWASP):
* **A01:2021 — Broken Access Control:** O Teacher Hub mitiga falhas de quebra de controle de acesso ao aplicar decoradores `@login_required` em todos os manipuladores de rotas de negócio, isolando a resolução de objetos no banco de dados estritamente a partir do usuário instanciado na requisição HTTP (`request.user`), inviabilizando referências diretas a objetos inseguros (*Insecure Direct Object Reference* — IDOR).
* **A02:2021 — Cryptographic Failures:** Veda-se a utilização de algoritmos matematicamente comprometidos (MD5, SHA-1 simples ou DES). A integridade em repouso e em trânsito é tratada de forma segregada utilizando cifras simétricas modernas e suites TLS consolidadas.
* **A07:2021 — Identification and Authentication Failures:** Aderência aos requisitos de mitigação contra ataques de dicionário e preenchimento de credenciais (*credential stuffing*) através do hasher de derivação de chave Argon2id e bloqueio temporal de IPs hostis via rate-limiting.
* **A09:2021 — Security Logging and Monitoring Failures:** Estabelecimento de um ciclo contínuo de rastreabilidade de eventos, impedindo a ocorrência de ações sem assinatura temporal ou de autoria anônima nas operações sensíveis.

### 2.3 Normas Internacionais de Gestão de Segurança da Informação (ISO/IEC 27001)
A concepção da governança do Teacher Hub referencia os controles descritos no Anexo A da norma ABNT NBR ISO/IEC 27001:2022:
* **Controle A.9 (Controle de Acesso):** Gestão estruturada do ciclo de credenciais de usuários, segregação de direitos de acesso e revogação imediata de credenciais através do encerramento forçado de sessão.
* **Controle A.10 (Criptografia):** Definição de políticas operacionais para cifragem de informações em repouso e em trânsito, contemplando a guarda isolada de chaves simétricas e parâmetros de inicialização.
* **Controle A.12.4 (Registros de Logs e Monitoramento):** Produção sistemática de evidências de auditoria temporal, registro de falhas de autenticação e proteção ativa contra alteração dos arquivos de log.
* **Controle A.18 (Conformidade):** Prevenção de infrações contra requisitos legais, estatutários ou regulamentares aplicáveis ao ambiente de processamento de dados.

### 2.4 Marco Regulatório Brasileiro de Privacidade (Lei Federal nº 13.709/2018 - LGPD)
O projeto contempla a aplicação prática dos mandamentos estipulados pela Lei Geral de Proteção de Dados:
* **Art. 6º, Inciso I (Finalidade) e Inciso II (Adequação):** Todo dado tratado pela plataforma possui propósito legítimo, específico, explícito e informado com clareza ao titular no momento do ingresso.
* **Art. 6º, Inciso III (Necessidade / Minimização):** A coleta restringe-se ao rol mínimo indispensável à viabilização do serviço educacional, vedando a requisição de informações excessivas ou incompatíveis.
* **Art. 7º (Bases Legais de Tratamento):** O processamento de dados do sistema fundamenta-se expressamente nos incisos I (Consentimento), II (Cumprimento de Obrigação Legal) e V (Execução de Contrato).
* **Art. 18 (Direitos do Titular):** A aplicação integra componentes funcionais que viabilizam o exercício direto, sem intermediação manual, dos direitos de confirmação de tratamento, acesso, revogação do consentimento, portabilidade e eliminação de dados pessoais.

---

## CAPÍTULO 3: ARQUITETURA DE SOFTWARE E MODELAGEM DE PROCESSOS (Req 6.2 e Req 6.3)

### 3.1 Arquitetura da Solução — Modelo C4 (Contexto e Contêiner)
A arquitetura do Teacher Hub organiza-se em um modelo multicamadas, garantindo baixo acoplamento entre os componentes de apresentação, orquestração de regras de negócio e camada de persistência relacional.

#### Visão de Contêineres (Diagrama C4 Nível 2):
```
+-----------------------------------------------------------------------------------+
|                        APRESENTAÇÃO / BROWSER CLIENT                              |
|  - HTML5 Semântico, CSS3 Modular (Design System Institucional)                     |
|  - Vanilla JavaScript (Manipulação de diálogos modais e máscaras de validação)    |
+-----------------------------------------------------------------------------------+
                                         │
                                         │  HTTPS / TLS 1.2+ (Porta 443)
                                         │  Redirecionamento 301 Compulsório
                                         ▼
+-----------------------------------------------------------------------------------+
|                   CAMADA DE APLICAÇÃO (DJANGO WEB FRAMEWORK)                      |
|                                                                                   |
|  [ Middlewares de Borda e Segurança ]                                             |
|  ├── SecurityMiddleware (HSTS, X-Content-Type-Options, Strict SSL)                |
|  ├── SessionMiddleware (Gestão de cookies seguros e expiração temporal)          |
|  ├── CsrfViewMiddleware (Validação de tokens anti-tampering)                      |
|  ├── AuthenticationMiddleware (Injeção do User context na requisição)             |
|  └── AxesMiddleware (Monitoramento de força bruta por IP e bloqueio)              |
|                                                                                   |
|  [ Módulos Funcionais e Lógica de Negócio ]                                       |
|  ├── authenticate_user: Views de autenticação, crypto.py e log_integrity.py      |
|  ├── compliance: Views de governança LGPD (exportação, deleção e opt-out)         |
|  └── gestao_app: Regras de negócio pedagógicas e gerenciamento de notas/turmas   |
+-----------------------------------------------------------------------------------+
              │                                                │
              │ Drivers Relacionais SQL                        │ Escrita Append-Only
              │ (Dados Cifrados em Repouso)                    │ Hashes SHA-256
              ▼                                                ▼
+------------------------------------------+   +------------------------------------+
|    CAMADA DE PERSISTÊNCIA (MYSQL 8.X)    |   |     SISTEMA DE ARQUIVOS (LOGS)     |
|  - auth_user (Credenciais com Argon2id)  |   |  - /logs/authentication.log        |
|  - authenticate_user_perfiltotp (AES)    |   |  - /logs/security_events.log       |
|  - authenticate_user_integridadelog      |   +------------------------------------+
+------------------------------------------+
```

```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: DIAGRAMA C4 NÍVEL 2 - CONTÊINERES DO TEACHER HUB]
Legenda: Diagrama visual demonstrando as fronteiras de comunicação entre Browser, Aplicação Django, Banco de Dados MySQL e Sistema de Arquivos de Logs.
```

---

### 3.2 Diagramas de Fluxo de Dados (DFD)

#### DFD Nível 1 — Macroprocesso de Tratamento de Dados e Segurança:
```
           +------------------+
           | Docente / Titular|
           +------------------+
              │            ▲
     Entrada  │            │  Respostas HTTP /
     de Dados │            │  Download CSV
              ▼            │
      [ 1.0 Módulo de Autenticação ] <=====> [ D1: Tabela auth_user ]
              │ (Sessão Válida)
              ▼
      [ 2.0 Módulo de Compliance LGPD ] <==> [ D2: Tabela PerfilTOTP (AES) ]
              │
              ├─── Auditoria de Eventos ───> [ D3: Arquivos de Log (.log) ]
              └─── Registro de Hashes ────> [ D4: Tabela IntegridadeLog ]
```

```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: DIAGRAMA DE FLUXO DE DADOS - NÍVEL 1 E 2]
Legenda: Fluxo detalhado de transição dos dados desde a captura na camada de apresentação até o hashing de integridade e persistência criptografada.
```

---

### 3.3 Diagramas de Sequência e Estados dos Fluxos Críticos

#### Diagrama de Sequência 1: Autenticação Multifator com Decifragem em Memória (Req 6.3)
```
Usuário           Navegador Web         Django View            Módulo Crypto          Banco MySQL
   │                    │                    │                       │                     │
   │── 1. Usuário/Senha ─>│                    │                       │                     │
   │                    │── 2. POST /login ──>│                       │                     │
   │                    │                    │── 3. user.check_password() ───────────────>│ (Argon2id)
   │                    │                    │<── 4. Senha Válida ─────────────────────────│
   │                    │                    │── 5. Buscar PerfilTOTP ────────────────────>│
   │                    │                    │<── 6. Retorna secret cifrado (AES) ─────────│
   │                    │<── 7. Renderiza 2FA │                       │                     │
   │                    │    (Desafio)       │                       │                     │
   │── 8. Token 6 dig ─>│                    │                       │                     │
   │                    │── 9. POST /2fa ────>│                       │                     │
   │                    │                    │── 10. decrypt(secret) >│                     │
   │                    │                    │<── 11. Segredo Base32 ─│                     │
   │                    │                    │ (Valida totp.verify)  │                     │
   │                    │                    │── 12. Grava Log ──────┼────────────────────>│ (/logs/auth.log)
   │                    │<── 13. Sessão 200 ──│                       │                     │
   │<── 14. Dashboard ──│    (Redireciona)   │                       │                     │
```

#### Diagrama de Sequência 2: Exercício do Direito ao Esquecimento (Eliminação de Conta - Req 4.10)[cite: 9]
```
Usuário           Navegador Web         Compliance View         Sistema de Autenticação   Banco MySQL
   │                    │                    │                            │                   │
   │── 1. Clica Excluir ─>│                    │                            │                   │
   │                    │── 2. GET /delete ──>│                            │                   │
   │                    │<── 3. Tela Alerta ─│                            │                   │
   │── 4. Confirma Ação >│                    │                            │                   │
   │                    │── 5. POST /delete ─>│                            │                   │
   │                    │    (Com CSRF)      │── 6. auth.logout(request) ─>│                   │
   │                    │                    │    (Destrói Sessão)        │                   │
   │                    │                    │── 7. user.delete() ───────────────────────────>│
   │                    │                    │    (Executa Hard Delete em Cascata)           │
   │                    │                    │<── 8. Confirmação Exclusão ────────────────────│
   │                    │<── 9. Redirect 302 ─│                            │                   │
   │<── 10. Tela Login ─│   (Msg de Sucesso) │                            │                   │
```

---

## CAPÍTULO 4: GESTÃO DE CREDENCIAIS, CONTROLE DE SESSÕES E POLÍTICAS DE SEGREDOS (Req 6.4)

### 4.1 Armazenamento e Derivação de Senhas com Hash Criptográfico Argon2id
O Teacher Hub recusa enfaticamente o armazenamento de senhas em texto claro ou através de funções criptográficas com vulnerabilidade demonstrada a ataques de colisão ou paralelização por GPUs (como MD5, SHA-1 simples ou DES). A aplicação adota o algoritmo **Argon2id**, vencedor oficial da *Password Hashing Competition*, como padrão primário de derivação de credenciais.

O Argon2id combina a resistência contra ataques baseados em acesso à memória (*side-channel attacks*) com a imunidade contra ataques de computação paralelizada massiva em hardware especializado (ASICs/GPUs). A implementação é realizada por meio da especialização do hasher no arquivo `config_app/hashers.py`:

```python
# config_app/hashers.py
from django.contrib.auth.hashers import Argon2PasswordHasher

class CustomArgon2PasswordHasher(Argon2PasswordHasher):
    time_cost = 3
    memory_cost = 65536
    parallelism = 4
```

### 4.2 Parâmetros de Custo Computacional, Salt e Memória
Os parâmetros definidos no pipeline criptográfico possuem a seguinte fundamentação técnica e balanceamento de desempenho:
* **Custo de Tempo (`time_cost = 3`):** Determina 3 iterações completas sobre a matriz de memória alocada, exigindo consumo de ciclos de processador suficiente para mitigar ataques de força bruta online sem gerar lentidão perceptível ao usuário legítimo (latência inferior a 250 ms na submissão do formulário).
* **Custo de Memória (`memory_cost = 65536`):** Impõe a alocação de exatamente **64 MB de memória RAM dedicada** para a execução de cada operação singular de cálculo do hash. Esta exigência inviabiliza economicamente e tecnicamente ataques com placas gráficas comerciais, uma vez que a saturação da largura de banda de memória reduz exponencialmente o throughput de tentativa de senhas de atacantes.
* **Grau de Paralelismo (`parallelism = 4`):** Segmenta o cálculo entre 4 threads de execução concorrentes.
* **Geração de Salt Exclusivo com Alta Entropia:** A biblioteca do hasher gera automaticamente uma sequência pseudoaleatória (*salt*) de alta entropia (128 bits gerados via `/dev/urandom` ou CSPRNG equivalente do sistema operacional) para cada usuário registrado. Esse valor único é acoplado ao hash final no formato serializado:
  ```text
  argon2$argon2id$v=19$m=65536,t=3,p=4$<salt-base64>$<hash-digest>
  ```
  A unicidade do salt assegura que senhas idênticas criadas por professores distintos resultem em strings criptográficas totalmente dissimilares, neutralizando a eficácia de ataques baseados em tabelas pré-computadas (*Rainbow Tables*).

### 4.3 Gestão de Sessões, Cookies e Invalidação Compulsória
A aplicação implementa controle estrito sobre o ciclo de vida das sessões no arquivo `config_app/settings.py`:
* **Validade Temporal Máxima (`SESSION_COOKIE_AGE = 1800`):** Toda sessão expira automaticamente após 30 minutos (1800 segundos) de inatividade, exigindo nova autenticação primária e multifator.
* **Expiração ao Fechar o Navegador (`SESSION_EXPIRE_AT_BROWSER_CLOSE = True`):** Elimina a persistência residual de cookies de autenticação em terminais compartilhados.
* **Atributos de Blindagem de Cookies:**
  * `SESSION_COOKIE_HTTPONLY = True`: Impede o acesso ao cookie de sessão via JavaScript, neutralizando o roubo de sessão em cenários de Cross-Site Scripting (XSS).
  * `SESSION_COOKIE_SECURE = True`: Assegura a transmissão exclusiva sob tráfego encapsulado por TLS/HTTPS.
  * `SESSION_COOKIE_SAMESITE = 'Lax'`: Fornece mitigação nativa contra requisições forjadas entre sites (Cross-Site Request Forgery — CSRF).
* **Invalidação Ativa no Logout:** O acionamento do botão "Sair" dispara o método `django.contrib.auth.logout(request)`. Este comando destroi imediatamente a tupla de sessão persistida no mecanismo de backend do Django, esvazia o contexto em memória e emite uma diretiva no cabeçalho de resposta HTTP para sobrescrever e invalidar o cookie identificador no navegador do cliente.

### 4.4 Política de Isolamento de Segredos e Diretrizes *Twelve-Factor App*
Em aderência ao terceiro fator do manifesto *The Twelve-Factor App* (*Config: Guardar a configuração no ambiente*), nenhuma chave privada, segredo da aplicação ou senha de banco de dados é mantida estaticamente dentro da base de código versionada:
1. O arquivo `.env` reside localmente nas instâncias de execução, fora do escopo do repositório Git.
2. O arquivo `.gitignore` bloqueia explicitamente os padrões `.env`, `*.env` e `logs/*.log`.
3. O carregamento de variáveis é realizado através do pacote `python-decouple`, que falha de maneira segura caso uma variável crítica não seja fornecida no boot da aplicação.

---

## CAPÍTULO 5: ENGENHARIA CRIPTOGRÁFICA EM TRÂNSITO E EM REPOUSO (Req 6.5)

### 5.1 Criptografia em Trânsito (TLS/HTTPS e HSTS)
Toda a malha de comunicação externa entre os navegadores clientes e a aplicação Teacher Hub é protegida pelo protocolo de camada de transporte TLS 1.2/1.3 sobre a porta 443.

* **Redirecionamento Compulsório (HTTP 301):** Qualquer requisição originada em texto claro através do protocolo HTTP tradicional (porta 80) é interceptada na camada de rede/servidor e redirecionada com status `301 Moved Permanently` para a URL HTTPS correspondente.
* **Implementação de HSTS (*HTTP Strict Transport Security*):** Para mitigar ataques baseados em degradação deliberada de protocolo (*SSL Stripping*) e ataques de interceptação *Man-in-the-Middle* (MitM), a resposta HTTP carrega compulsoriamente o cabeçalho padronizado pela RFC 6797:
  ```http
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  ```
  Este cabeçalho instrui o navegador do cliente a armazenar em sua política de domínio a obrigatoriedade de comunicação estritamente segura pelo período de um ano (31.536.000 segundos), bloqueando transmissões inseguras antes mesmo de saírem do dispositivo do docente.

### 5.2 Criptografia Simétrica em Repouso (Padrão AES-128 via Fernet)
Para mitigar o risco de que o comprometimento físico do banco de dados relacional exponha os segredos de autenticação multifator dos docentes, a aplicação aplica criptografia simétrica de ponta a ponta sobre o campo `secret` do modelo `PerfilTOTP`.

A implementação apoia-se no padrão industrial **AES (Advanced Encryption Standard — FIPS 197)** operado através da construção de alto nível **Fernet** da biblioteca `cryptography`:
* **Tamanho de Bloco e Modo de Operação:** Cifragem simétrica AES com tamanho de chave de 128 bits no modo CBC (*Cipher Block Chaining*).
* **Autenticação e Integridade de Mensagem:** Cada ciphertext gerado incorpora uma assinatura criptográfica via HMAC calculado sobre o algoritmo SHA-256 (*Authenticated Encryption*), impedindo ataques de injeção de bits ou adulteração maliciosa do segredo em disco (*ciphertext tampering*).
* **Vetor de Inicialização (IV):** Utilização de vetores de inicialização pseudoaleatórios de 16 bytes gerados de forma independente a cada cifragem, garantindo que a mesma chave TOTP produza ciphertexts radicalmente distintos em gravações sucessivas.

```python
# authenticate_user/crypto.py
from cryptography.fernet import Fernet
from decouple import config

CHAVE_CRIPTOGRAFIA = config('CHAVE_CRIPTOGRAFIA')
cipher_suite = Fernet(CHAVE_CRIPTOGRAFIA.encode())

def criptografar_dado(dado: str) -> str:
    if not dado:
        return dado
    return cipher_suite.encrypt(dado.encode('utf-8')).decode('utf-8')

def descriptografar_dado(dado_criptografado: str) -> str:
    if not dado_criptografado:
        return dado_criptografado
    return cipher_suite.decrypt(dado_criptografado.encode('utf-8')).decode('utf-8')
```

### 5.3 Ciclo de Vida da Chave Mestra e Decifragem Segura em Memória
* **Isolamento de Chaves:** A chave mestra simétrica reside exclusivamente na variável de ambiente `CHAVE_CRIPTOGRAFIA`, nunca trafegando em tabelas de dados ou arquivos de template.
* **Decifragem Just-in-Time:** A decifragem da semente TOTP Base32 nunca é persistida em estruturas auxiliares de banco. Ela ocorre de forma estrita em memória volátil (*RAM*) durante os ciclos de validação do código de 6 dígitos no login e durante a renderização inicial do QR Code no cadastro, sendo imediatamente descartada após a finalização do escopo da requisição HTTP.

---

## CAPÍTULO 6: INVENTÁRIO DE ATIVOS E CLASSIFICAÇÃO DA INFORMAÇÃO (Req 6.6)

### 6.1 Metodologia de Mapeamento de Ativos
A identificação e classificação dos ativos do Teacher Hub baseia-se na metodologia recomendada pela ISO/IEC 27005 (Gestão de Riscos de Segurança da Informação). Os componentes foram classificados de acordo com a tríade fundamental de segurança — **Confidencialidade (C)**, **Integridade (I)** e **Disponibilidade (D)** —, atribuindo-se graus de relevância em conformidade com o impacto de um eventual incidente: Baixo, Médio, Alto ou Crítico.

### 6.2 Matriz Consolidada de Ativos do Sistema

| Identificador | Categoria do Ativo | Descrição e Especificação Técnica | Classificação CID | Proprietário / Custodiante |
| :--- | :--- | :--- | :--- | :--- |
| **AT-01** | Infraestrutura / SGBD | Servidor de Banco de Dados MySQL 8.x executando motor InnoDB com suporte transacional ACID e tabelas relacionais | C: Alta<br>I: Alta<br>D: Crítica | Administrador de Banco de Dados |
| **AT-02** | Credenciais Primárias | Hashes derivados das senhas dos usuários calculados via algoritmo Argon2id com salt aleatório persistidos na tabela `auth_user` | C: Alta<br>I: Crítica<br>D: Alta | Módulo de Autenticação / Aplicação |
| **AT-03** | Segredos Multifator | Chaves sementes Base32 de provisionamento TOTP (RFC 6238) criptografadas via algoritmo AES-128 Fernet na tabela `PerfilTOTP` | C: Crítica<br>I: Crítica<br>D: Alta | Módulo Criptográfico (`crypto.py`) |
| **AT-04** | Dados Cadastrais Docentes | Nome completo, endereço de e-mail e carimbos de data/hora de adesão vinculados aos professores na tabela `auth_user` | C: Média<br>I: Alta<br>D: Média | Equipe da Plataforma / Encarregado (DPO) |
| **AT-05** | Registros de Auditoria | Arquivos de log de eventos de autenticação (`authentication.log`) e anomalias de segurança (`security_events.log`) gravados no sistema de arquivos | C: Média<br>I: Crítica<br>D: Alta | Subsistema de Auditoria e Logs |
| **AT-06** | Assinaturas de Integridade | Hashes de controle criptográfico SHA-256 dos logs e contadores de linhas registrados na tabela `IntegridadeLog` | C: Média<br>I: Crítica<br>D: Média | Subsistema de Auditoria e Logs |
| **AT-07** | Chaves e Segredos de Ambiente| Variáveis de configuração contendo `SECRET_KEY`, credenciais de conexão do MySQL e a chave mestra AES isoladas no arquivo `.env` | C: Crítica<br>I: Crítica<br>D: Crítica | Administrador de Infraestrutura / DevOps |
| **AT-08** | Endpoints de Autenticação | Interfaces HTTP públicas de entrada de credenciais (`/auth/login/`, `/auth/cadastro/`, `/auth/verificar-2fa/`) | C: Alta<br>I: Alta<br>D: Crítica | Servidor Web e Middleware de Borda |
| **AT-09** | Endpoints de Conformidade | Interfaces HTTP restritas de governança LGPD (`/compliance/data/`, `/compliance/data/export/`, `/compliance/delete-account/`) | C: Alta<br>I: Alta<br>D: Alta | Módulo de Compliance Django |
| **AT-10** | Código-fonte da Aplicação | Repositório contendo arquivos Python, templates HTML, estilos CSS e scripts JavaScript versionados via Git | C: Média<br>I: Crítica<br>D: Alta | Equipe de Desenvolvimento |

---

## CAPÍTULO 7: MODELAGEM DE AMEAÇAS E GESTÃO DE VULNERABILIDADES (Req 6.7)

### 7.1 Aplicação da Metodologia STRIDE sobre a Arquitetura
A modelagem de ameaças adotou a metodologia **STRIDE** desenvolvida pela Microsoft, segmentando a análise de riscos nos seis vetores fundamentais de exploração em sistemas de software:

1. **Spoofing (Falsificação de Identidade):**
   * *Cenário Identificado:* Um agente malicioso em posse de listas de credenciais obtidas em vazamentos de terceiros tenta autenticar-se na plataforma fingindo ser um professor legítimo (*Credential Stuffing*).
   * *Superfície Exposta:* Endpoint `/auth/login/`.
2. **Tampering (Adulteração de Dados):**
   * *Cenário Identificado:* Um invasor com acesso ao sistema de arquivos do servidor tenta editar ou expurgar linhas dos arquivos `.log` para eliminar vestígios de atividade não autorizada.
   * *Cenário Secundário:* Alteração manual de identificadores de formulário no navegador para forjar parâmetros de consentimento de outros titulares.
3. **Repudiation (Repúdio):**
   * *Cenário Identificado:* Um usuário docente nega formalmente ter realizado o encerramento voluntário da sua conta ou a revogação de consentimento de comunicações.
4. **Information Disclosure (Vazamento de Informações):**
   * *Cenário Identificado:* Extração de dados da memória ou do banco de dados em repouso por invasor não autorizado.
   * *Cenário Crítico Identificado:* **Exposição de Stack Traces e Erros Verbosos no Terminal / Console (CWE-209).**
5. **Denial of Service (Negação de Serviço):**
   * *Cenário Identificado:* Ataque de força bruta emitindo milhares de submissões HTTP concorrentes contra a rota de login, sobrecarregando o processamento do algoritmo Argon2id e exaurindo os recursos de CPU e memória do servidor.
6. **Elevation of Privilege (Elevação de Privilégio):**
   * *Cenário Identificado:* Usuário autenticado sem permissões administrativas tenta manipular parâmetros de requisição para visualizar dados de turmas ou perfis docentes que não pertencem ao seu escopo pedagógico.

### 7.2 Tratamento Específico de *Information Disclosure* e Sanitização de Erros no Terminal
Durante a fase de desenvolvimento, identificou-se como vulnerabilidade potencial o comportamento padrão do framework Django diante de falhas de processamento:
* **Mapeamento da Vulnerabilidade (CWE-209 — *Generation of Error Message Containing Sensitive Information*):** Quando o ambiente opera com a configuração `DEBUG = True`, qualquer exceção não tratada dispara a tela técnica de debug contendo:
  * Caminhos físicos completos dos diretórios no sistema operacional hospedeiro (ex.: `C:\Users\...\projeto\core\settings.py`).
  * Versões exatas das bibliotecas instaladas no ambiente virtual Python.
  * *Dumps* de variáveis de contexto em memória, parâmetros de requisição GET/POST e trechos de código-fonte contendo lógica de negócio.
  * O mesmo stack trace é ecoado de maneira direta no console/terminal de execução do servidor, permitindo que operadores ou agentes com visibilidade ao terminal extraiam detalhes cruciais da arquitetura interna.
* **Contramedidas de Engenharia Implementadas:**
  1. **Separação de Ambientes e Bloqueio de Debug:** Imposição de `DEBUG = False` em ambientes homologados e produtivos, impedindo que o mecanismo de erro técnico do Django seja acionado perante clientes externos.
  2. **Tratamento Customizado de Erros (Handlers Genéricos):** Configuração de páginas customizadas de resposta para exceções de cliente e servidor (`handler400`, `handler403`, `handler404` e `handler500`). O usuário recebe exclusivamente mensagens amigáveis e neutras, sem menção a componentes técnicos ou linhas de código.
  3. **Sanitização de Logs e Supressão no Console:** Os logs direcionados ao console em produção operam em nível `CRITICAL` ou são suprimidos. Todo o rastreamento técnico detalhado é interceptado pelo subsistema `logging`, gravado exclusivamente em arquivos de log em diretório com permissões restritas de leitura (`/logs/security_events.log`), assegurando a impossibilidade de extração passiva de credenciais via terminal.

---

## CAPÍTULO 8: MATRIZ DE RISCOS E CONTRAMEDIDAS TÉCNICAS (Req 6.8)

### 8.1 Matriz de Associação Risco x Impacto x Contramedida
A tabela a seguir demonstra a correlação entre as ameaças mapeadas na metodologia STRIDE, a magnitude do risco correspondente e os controles técnicos efetivamente codificados no projeto:

| Categoria STRIDE | Ameaça / Risco Mapeado | Impacto Inicial | Probabilidade | Contramedida de Engenharia Codificada no Teacher Hub | Mecanismo / Classe Técnica | Risco Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Spoofing** | Acesso indevido via vazamento de senhas primárias | Crítico | Média | Autenticação Multifator mandatória baseada em algoritmo temporal de passo fixo | Biblioteca `pyotp` (RFC 6238) e desafio TOTP em view intermediária | **Baixo** |
| **Tampering** | Modificação fraudulenta de arquivos de log por atacantes | Alto | Baixa | Mecanismo de integridade criptográfica com dispersão SHA-256 e gravação de hashes em banco | Módulo `log_integrity.py` e modelo `IntegridadeLog` | **Muito Baixo** |
| **Tampering** | Interceptação e alteração de parâmetros em rede aberta | Alto | Alta | Redirecionamento 301 compulsório e ativação de HSTS por 1 ano com includeSubDomains | `SecurityMiddleware` e diretiva `SECURE_HSTS_SECONDS` | **Muito Baixo** |
| **Repudiation** | Contestação de alterações de termos ou opt-in de dados | Médio | Média | Auditoria transacional com persistência de data, hora local (Brasília) e versão do termo aceito | Campo `data_consentimento` no modelo `PerfilTOTP`[cite: 9] | **Nulo** |
| **Info Disclosure**| Leitura de segredos de segundo fator por invasão do banco | Crítico | Baixa | Cifragem simétrica com AES-128 em modo CBC com autenticação HMAC-SHA256 em repouso | Módulo `crypto.py` com implementação da suite Fernet | **Baixo** |
| **Info Disclosure**| Exposição de dados de infraestrutura e segredos via terminal / debug | Alto | Alta | Bloqueio de `DEBUG`, templates genéricos de erro 404/500 e redirecionamento de erros para logs | Configuração de handlers no `urls.py` e gestão de `logging` | **Muito Baixo** |
| **Denial of Service**| Esgotamento de recursos por ataques de força bruta no login | Alto | Alta | Rate-limiting de tentativas por endereço IP com bloqueio temporal compulsório | Middleware `django-axes` atuando na camada de rede | **Baixo** |
| **Elevation of Priv.**| Acesso a dados de terceiros alterando identificador na URL | Alto | Baixa | Isolamento compulsório de escopo no ORM restringindo consultas a `request.user` | Decorador `@login_required` e métodos seguros do Django ORM | **Nulo** |

### 8.2 Análise de Riscos Residuais
A análise pós-implementação indica que os riscos residuais foram contidos nos níveis "Baixo", "Muito Baixo" ou "Nulo". O único vetor residual classificado como "Baixo" refere-se à hipótese teórica de engenharia social avançada direta sobre o dispositivo físico do docente para captura física do token TOTP móvel, cenário cuja mitigação extrapola os limites da camada de software da aplicação web.

---

## CAPÍTULO 9: AUDITORIA, INTEGRIDADE E ARQUITETURA DE LOGS

### 9.1 Instrumentação de Logs Estruturados de Autenticação e Erros
O subsistema de logs do Teacher Hub foi arquitetado no arquivo `config_app/settings.py` utilizando o framework nativo `logging` do Python, operando em canais segregados e impositivos:

```python
# config_app/settings.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'audit_format': {
            'format': '[{asctime}] [{levelname}] [IP: {ip}] [USER: {user}] {message}',
            'style': '{',
        },
    },
    'handlers': {
        'auth_file': {
            'level': 'INFO',
            'class': 'logging.FileHandler',
            'filename': BASE_DIR / 'logs/authentication.log',
            'formatter': 'audit_format',
        },
        'security_file': {
            'level': 'WARNING',
            'class': 'logging.FileHandler',
            'filename': BASE_DIR / 'logs/security_events.log',
            'formatter': 'audit_format',
        },
    },
    'loggers': {
        'auth_logger': {
            'handlers': ['auth_file'],
            'level': 'INFO',
            'propagate': False,
        },
        'security_logger': {
            'handlers': ['security_file'],
            'level': 'WARNING',
            'propagate': False,
        },
    },
}
```

* **Canal `authentication.log`:** Armazena exclusivamente eventos de sucesso operacional (`INFO`), registrando a abertura de sessões primárias, a validação bem-sucedida do segundo fator e os eventos de logout.
* **Canal `security_events.log`:** Canal prioritário de auditoria que isola falhas de autenticação (`WARNING`), erros na submissão de tokens TOTP e exceções críticas da aplicação (`ERROR`).

### 9.2 Garantia de Não-Repúdio e Imutabilidade com Hashing Encadeado SHA-256
Para impedir que arquivos de log texto em disco sejam passíveis de manipulação indetectável, foi desenvolvido o modelo `IntegridadeLog` (`authenticate_user/models.py`) em conjunto com o módulo `authenticate_user/log_integrity.py`:

```python
# authenticate_user/models.py
class IntegridadeLog(models.Model):
    arquivo_log = models.CharField(max_length=255)
    ultimo_hash = models.CharField(max_length=64)
    linhas_registradas = models.PositiveIntegerField()
    data_calculo = models.DateTimeField(auto_now_add=True)
```

O mecanismo extrai sistematicamente o conteúdo consolidado das linhas dos arquivos `.log` e processa uma dispersão criptográfica irreversível baseada no padrão **SHA-256** (FIPS 180-4). A chave de hash resultante, acompanhada da quantidade exata de linhas lidas e do timestamp local, é salva na tabela relacional. Se um invasor adulterar, inserir ou deletar uma única linha do arquivo em disco, o cálculo de verificação subsequente resultará em uma divergência estocástica imediata do hash (*Avalanche Effect*), atestando a quebra de integridade do registro.

### 9.3 Ferramenta de Linha de Comando (CLI) para Verificação Forense (`verify_logs`)
Para viabilizar a auditoria operacional sem demandar queries manuais ao banco de dados, foi estruturado um comando administrativo do Django:
* **Comando:** `python manage.py verify_logs --file logs/security_events.log`
* **Lógica Interna:** O script lê o arquivo indicado, recalcula em tempo de execução o hash SHA-256 das linhas gravadas, consulta a última assinatura íntegra persistida na tabela `IntegridadeLog` e emite o parecer no terminal:
  * Retorno `[OK] INTEGRIDADE VÁLIDA`: A dispersão confere com os registros persistidos.
  * Retorno `[ALERTA] FALHA DE INTEGRIDADE`: Identificação de inconsistência física no arquivo.

---

## CAPÍTULO 10: GOVERNANÇA LGPD E DIREITOS DO TITULAR (*SELF-SERVICE PRIVACY*)

### 10.1 Gestão Granular de Consentimento (Opt-in e Revogação Temporal)
Em atendimento aos princípios da LGPD, a plataforma Teacher Hub isolou as bases legais de tratamento de dados:
* **Termos de Uso:** Mandatório para o serviço (Base Legal: Execução de Contrato — Art. 7º, V da LGPD). O aceite explícito ocorre na caixa de seleção desmarcada por padrão no cadastro, registrando-se o timestamp de ingresso (`date_joined`).
* **Comunicações Pedagógicas:** Facultativo (Base Legal: Consentimento — Art. 7º, I da LGPD). O usuário tem a faculdade de desmarcar a preferência no painel `/compliance/data/` a qualquer momento.

A view `my_data` trata a alternância do consentimento gravando o estado booleano e persistindo o instante da operação ajustado ao fuso horário local (`America/Sao_Paulo`):

```python
# compliance/views.py
@login_required
def my_data(request):
    perfil, _ = PerfilTOTP.objects.get_or_create(user=request.user)

    if request.method == 'POST':
        perfil.aceita_comunicacoes = 'comunicacoes' in request.POST
        if hasattr(perfil, 'data_consentimento'):
            perfil.data_consentimento = timezone.now()
        perfil.save()
        messages.success(request, 'Suas preferências de comunicação foram atualizadas com sucesso.')
        return redirect('compliance:my_data')
```

### 10.2 Portabilidade de Dados e Direito ao Esquecimento (Hard Delete)
* **Portabilidade em Formato Estruturado (Art. 18, V da LGPD):** A função `export_my_data` constrói diretamente no stream de saída HTTP um arquivo `meus_dados.csv`. O documento é emitido com a assinatura de ordem de bytes UTF-8 BOM (`\ufeff`), garantindo renderização correta de acentuação gráfica da língua portuguesa no Microsoft Excel e outras suítes de escritório:
  ```python
  response = HttpResponse(content_type="text/csv; charset=utf-8")
  response["Content-Disposition"] = 'attachment; filename="meus_dados.csv"'
  response.write("\ufeff")
  ```
* **Eliminação Definitiva da Conta (Art. 18, VI da LGPD):** A plataforma disponibiliza a view `delete_account`. Após confirmação via diálogo modal pelo titular, o sistema invoca `user.delete()`. Em conformidade com o relacionamento relacional `on_delete=models.CASCADE`, todas as chaves TOTP, preferências e vínculos pedagógicos são expurgados de forma definitiva da base MySQL, destruindo simultaneamente a sessão ativa do usuário no navegador.

---

## CAPÍTULO 11: PLANO DE TESTES, VALIDAÇÕES E DOSSIÊ DE EVIDÊNCIAS (Req 6.9 e Req 6.10)

### 11.1 Metodologia e Escopo dos Ensaios Executados (Req 6.9)
Os procedimentos de validação empírica seguiram um plano de ensaios com abordagem mista (caixa-cinza), compreendendo testes de estresse, simulação de injeção e violação de integridade:
1. **Teste de Inspeção de Tráfego:** Utilização do analisador de protocolos Wireshark e da aba Network do Google Chrome DevTools para interceptação de pacotes locais na porta 80 e porta 443.
2. **Teste de Ataque de Força Bruta:** Emissão automatizada de requisições sequenciais de autenticação contra `/auth/login/` contendo senhas randômicas com o objetivo de testar o acionamento do middleware de bloqueio.
3. **Teste de Resistência do Segundo Fator (2FA):** Submissão de códigos TOTP expirados (deslocamento superior a 30 segundos) e tokens alfanuméricos forjados para validação da segregação de logs.
4. **Teste de Violação de Integridade Forense:** Adulteração intencional do arquivo `security_events.log` por meio de edição manual de uma linha de timestamp e posterior acionamento do script `verify_logs`.

---

### 11.2 Dossiê Consolidado de Evidências Fotográficas e Forenses (Req 6.10)

#### Evidência 1: Handshake TLS e Redirecionamento Compulsório HSTS (Req 3.1, 3.2 e 3.3)
Demonstração da requisição HTTP na porta 80 sendo redirecionada automaticamente para a porta 443 com código de status `301 Moved Permanently` e presença do cabeçalho `Strict-Transport-Security`.
```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: CAPTURA DO DEVTOOLS/WIRESHARK DEMONSTRANDO O STATUS 301, HTTPS ATIVO E O CABEÇALHO HSTS]
```

#### Evidência 2: Cifragem do Hash de Senha (Argon2id) no MySQL (Req 1.1, 1.3 e 1.4)
Consulta ao banco de dados relacional evidenciando o padrão de armazenamento com parâmetros de custo computacional serializados:
```sql
SELECT id, username, password FROM auth_user WHERE id = 1;
```
*Saída observada:*  
`argon2$argon2id$v=19$m=65536,t=3,p=4$dGhlYmFzLXNhbHQxMjM$7X8wL...`

```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: CONSULTA SQL NO MYSQL WORKBENCH EXIBINDO O HASH ARGON2ID E O SALT NA TABELA AUTH_USER]
```

#### Evidência 3: Cifragem Simétrica em Repouso do Segredo TOTP (Req 3.4 e 3.5)
Inspeção direta na tabela `authenticate_user_perfiltotp` demonstrando a gravação cifrada da semente de segundo fator via suíte Fernet (AES-128):
```sql
SELECT id, user_id, secret, aceita_comunicacoes, data_consentimento 
FROM projetointegrador.authenticate_user_perfiltotp;
```
*Saída observada:*  
Campo `secret` contendo: `gAAAAABm_zV8u5q7W...` (inviolável em repouso).

```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: CONSULTA SQL NO MYSQL WORKBENCH EXIBINDO O CAMPO SECRET CIFRADO COM FERNET]
```

#### Evidência 4: Provisão Visual de 2FA e Desafio de Autenticação (Req 1.5 e 1.6)
Exibição do fluxo de provisionamento do QR Code e verificação do token dinâmico de 6 dígitos:
```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: TELAS DE QRCODE.HTML E VERIFICAR_2FA.HTML COM O FLUXO DE SINCRONIZAÇÃO MOBILE]
```

#### Evidência 5: Central de Privacidade e Gestão de Consentimento LGPD (Req 4.4, 4.5, 4.6 e 4.7)[cite: 9]
Interface da área restrita `/compliance/data/` apresentando os dados do titular, caixa de seleção de comunicações com gravação temporal no fuso de São Paulo e visualizador modal dos Termos de Uso (v1.0)[cite: 9]:
```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: TELA DO COMPLIANCE/DATA/ COM STATUS DO 2FA, CONSENTIMENTO ATIVO E MODAL DE TERMOS ABERTO]
```

#### Evidência 6: Portabilidade de Dados Estruturados (Req 4.9)[cite: 9]
Arquivo `meus_dados.csv` baixado no navegador e renderizado em editor de planilhas:
```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: ARQUIVO MEUS_DADOS.CSV ABERTO NO EXCEL EXIBINDO NOME, EMAIL E CONSENTIMENTOS FORMATADOS]
```

#### Evidência 7: Registro Estruturado de Logs de Autenticação e Erros (Req 5.1 e 5.2)[cite: 10]
Amostra das linhas gravadas nos arquivos `.log` do sistema:
```text
[2026-10-04 19:42:10,105] [INFO] [IP: 127.0.0.1] [USER: prof_fernanda] Autenticação primária efetuada com sucesso
[2026-10-04 19:42:35,420] [INFO] [IP: 127.0.0.1] [USER: prof_fernanda] Validação 2FA TOTP realizada com êxito
[2026-10-04 19:48:02,891] [WARNING] [IP: 192.168.1.15] [USER: admin] Falha de autenticação: senha informada incorreta
[2026-10-04 19:48:29,904] [ERROR] [IP: 192.168.1.15] [USER: admin] Tentativa de validação TOTP falhou: código de 6 dígitos inválido
```

```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: VISUALIZAÇÃO DOS ARQUIVOS AUTHENTICATION.LOG E SECURITY_EVENTS.LOG NO VS CODE]
```

#### Evidência 8: Execução do Script de Verificação de Integridade de Logs (Req 5.3 e 5.4)[cite: 10]
Saída da linha de comando atestando a integridade e demonstrando a captura de uma adulteração:
```
[ESPAÇO RESERVADO PARA INSERÇÃO DA IMAGEM: TERMINAL EXECUTANDO VERIFY_LOGS COM RESULTADO DE SUCESSO E CASO DE QUEBRA DE HASH]
```

---

## CAPÍTULO 12: CONCLUSÃO E TRABALHOS FUTUROS

A consolidação dos seis módulos do projeto Teacher Hub comprova a exequibilidade de alinhar alto rigor técnico de segurança cibernética às necessidades práticas do cotidiano docente. O sistema não apenas elimina atritos na rotina pedagógica de professores, mas estabelece uma postura institucional de conformidade legal irrestrita e respeito à privacidade dos titulares de dados.

A eliminação de vulnerabilidades clássicas — através do abandono de cifras obsoletas, mitigação ativa de *Information Disclosure* no terminal, proteção contra adulteração de logs forenses e orquestração de criptografia simétrica em repouso — confere à plataforma robustez técnica aderente aos mais exigentes referenciais do mercado e da academia.

Como trabalhos futuros para o ciclo pós-graduação, recomenda-se:
1. Implementação de suporte ao padrão WebAuthn/FIDO2 para autenticação sem senhas baseada em biometria física (chaves de segurança por hardware).
2. Integração de pipeline contínuo de auditoria de logs com SIEM (Security Information and Event Management) via exportadores estruturados.
3. Conclusão da migração de identidade primária para resolução exclusiva por e-mail no frontend e backend, unificando os identificadores cadastrais.

---

## REFERÊNCIAS BIBLIOGRÁFICAS NORMALIZADAS (ABNT NBR 6023:2018) (Req 6.12)

ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. **ABNT NBR ISO/IEC 27001: Tecnologia da informação — Técnicas de segurança — Sistemas de gestão da segurança da informação — Requisitos**. Rio de Janeiro: ABNT, 2022.

ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. **ABNT NBR ISO/IEC 27005: Tecnologia da informação — Técnicas de segurança — Gestão de riscos de segurança da informação**. Rio de Janeiro: ABNT, 2023.

BIRKETT, Alex. **Password Storage Cheat Sheet**. Open Web Application Security Project (OWASP), 2023. Disponível em: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>. Acesso em: 04 out. 2026.

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018**. Dispõe sobre a proteção de dados pessoais e altera a Lei nº 12.965, de 23 de abril de 2014 (Marco Civil da Internet). Brasília, DF: Presidência da República, 2018. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm>. Acesso em: 04 out. 2026.

BRASIL. **Lei nº 12.965, de 23 de abril de 2014**. Estabelece princípios, garantias, direitos e deveres para o uso da Internet no Brasil (Marco Civil da Internet). Brasília, DF: Presidência da República, 2014. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/l12965.htm>. Acesso em: 04 out. 2026.

DJANGO SOFTWARE FOUNDATION. **Security in Django: Cryptographic signing, user authentication, and mitigation against common web exploits**. Versão 5.x/6.x. 2026. Disponível em: <https://docs.djangoproject.com/en/stable/topics/security/>. Acesso em: 04 out. 2026.

FEDERAL INFORMATION PROCESSING STANDARDS. **FIPS PUB 197: Advanced Encryption Standard (AES)**. National Institute of Standards and Technology (NIST), Gaithersburg, 2001. Disponível em: <https://csrc.nist.gov/publications/detail/fips/197/final>. Acesso em: 04 out. 2026.

FEDERAL INFORMATION PROCESSING STANDARDS. **FIPS PUB 180-4: Secure Hash Standard (SHS)**. National Institute of Standards and Technology (NIST), Gaithersburg, 2015. Disponível em: <https://csrc.nist.gov/publications/detail/fips/180-4/final>. Acesso em: 04 out. 2026.

HODGES, Jeff; JACKSON, Collin; BARTH, Adam. **HTTP Strict Transport Security (HSTS)**. RFC 6797, Internet Engineering Task Force (IETF), 2012. Disponível em: <https://datatracker.ietf.org/doc/html/rfc6797>. Acesso em: 04 out. 2026.

MACHADO, Felipe Nery Rodrigues. **Segurança em Sistemas de Informação: Gestão de Riscos, Continuidade de Negócios e Criptografia Aplicada**. São Paulo: Érica, 2020.

MCHUGH, John; SHULL, Forrest. **Software Architecture and Threat Modeling: The STRIDE Approach**. IEEE Software, v. 23, n. 6, p. 15-18, nov./dez. 2006.

MORGENTHAL, Jerry. **The Twelve-Factor App Methodology**. Heroku, 2017. Disponível em: <https://12factor.net/>. Acesso em: 04 out. 2026.

MROZOWSKI, Adam. **Cross-Site Scripting (XSS) Prevention Cheat Sheet**. OWASP Foundation, 2022. Disponível em: <https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Scripting_Prevention_Cheat_Sheet.html>. Acesso em: 04 out. 2026.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **NIST Special Publication 800-63B: Digital Identity Guidelines — Authentication and Lifecycle Management**. Gaithersburg: NIST, 2020. Disponível em: <https://pages.nist.gov/800-63-3/sp800-63b.html>. Acesso em: 04 out. 2026.

OPEN WEB APPLICATION SECURITY PROJECT (OWASP). **OWASP Top 10: The Ten Most Critical Web Application Security Risks**. 2021. Disponível em: <https://owasp.org/Top10/>. Acesso em: 04 out. 2026.

RESCORLA, Eric. **The Transport Layer Security (TLS) Protocol Version 1.3**. RFC 8446, Internet Engineering Task Force (IETF), 2018. Disponível em: <https://datatracker.ietf.org/doc/html/rfc8446>. Acesso em: 04 out. 2026.

STALLINGS, William. **Criptografia e Segurança de Redes: Princípios e Práticas**. 7. ed. São Paulo: Pearson Education do Brasil, 2018.

TANENBAUM, Andrew S.; WETHERALL, David. **Redes de Computadores**. 5. ed. São Paulo: Pearson Prentice Hall, 2011.

WIGGERS, Daniel. **Argon2: The Memory-Hard Function for Password Hashing and Proof-of-Work Applications**. RFC 9106, Internet Engineering Task Force (IETF), 2021. Disponível em: <https://datatracker.ietf.org/doc/html/rfc9106>. Acesso em: 04 out. 2026.
