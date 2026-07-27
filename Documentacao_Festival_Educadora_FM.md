# Plataforma Integrada — Festival de Música da Educadora FM
## Documentação Técnica de Especificação, Arquitetura e Modelagem de Dados

**Versão:** 1.0
**Data:** 27 de julho de 2026
**Escopo:** Unificação dos três sistemas legados (Painel Profissional, Painel Estudantil e Sistema de Jurados) em uma única plataforma, com atualização tecnológica (Laravel + Vue) e novos requisitos (parametrização, cadastro de escolas, validação jurídica, avaliação em duas fases com coordenadores, CMS de hotsite e votação popular).

---

## 1. Sumário Executivo

O Festival de Música da Educadora FM é operado hoje por **três sistemas independentes**, cada um com seu próprio banco de dados MySQL, seu próprio código-base e seu próprio ciclo de deploy:

| # | Sistema | Domínio (legado)                         | Função |
|---|---------|------------------------------------------|--------|
| 1 | Painel Profissional | `painel.festivaleducadora.ba.gov.br`     | Inscrição de proponentes profissionais (2 fases) |
| 2 | Painel Estudantil | `edital.educadorafm.ba.gov.br`           | Inscrição de proponentes estudantis, vinculada à Secretaria de Educação, feita pelos diretores das escolas |
| 3 | Sistema de Jurados | `festivaleducadora.irdeb.ba.gov.br` | Avaliação dos fonogramas pelo corpo de jurados (2 fases) |

Esta documentação especifica a **nova plataforma unificada**, que consolida esses três sistemas em **um único ambiente**, um único banco de dados e um único código-base, preservando as regras de negócio existentes e adicionando os novos requisitos solicitados.

### 1.1 Objetivos da Unificação

1. **Ambiente único** — um só backend, um só banco, um só frontend (SPA), eliminando a duplicação de tabelas (`users`, `subscriptions`, `fonogramas`, `reviews` etc. hoje replicadas em cada base).
2. **Atualização tecnológica** — migração de Laravel 7 / PHP 7.2 / Vue 2.6 para **Laravel 12 / PHP 8.3 / Vue 3 (Composition API)**.
3. **Parametrização** — área administrativa onde o gestor define regras de cada edição (ex.: quantos fonogramas cada proponente pode cadastrar).
4. **Cadastro de escolas** — área dedicada para gestão das instituições estudantis e seus diretores.
5. **Validação jurídica** — fluxo formal de conferência documental antes da classificação das 50 finalistas.
6. **Avaliação em duas fases** — jurados reavaliam finalistas vendo a nota anterior; coordenadores com visão ampliada.
7. **CMS + Hotsite + Votação popular** — página pública gerenciável pela equipe da Rádio Educadora FM, com votação do público nas 50 finalistas.

### 1.2 Divergência de versão identificada

O enunciado menciona *Laravel 8*, porém a inspeção do código-fonte dos três sistemas revelou:

```
laravel/framework : ^7.0     (PHP ^7.2.5)
laravel/passport  : ^9.3      (autenticação OAuth2)
spatie/laravel-permission : ^3.16  (papéis e permissões)
spatie/laravel-medialibrary : ^8.0 (upload de arquivos/mídia)
vue : ^2.6.12  +  vuex ^3.6.2  +  bootstrap ^4.5.3  +  laravel-mix ^5.0.1
```

A plataforma-alvo desta especificação é **Laravel 12 + Vue 3**, o que torna a migração um salto de 5 versões maiores no framework — planejada na Seção 11 (Roadmap de Migração).

---

## Sumário

1. Sumário Executivo
2. Situação Atual (As-Is)
3. Arquitetura e Design da Nova Plataforma (To-Be)
4. Diagrama de Casos de Uso
5. Nova Modelagem de Dados + Diagrama Entidade-Relacionamento
6. Diagrama de Classes
7. Diagrama de Estados
8. Diagrama de Atividades
9. Diagrama de Implantação
10. Estrutura de Dados e Contratos (API, NFR)
11. Roadmap de Migração e Integração
12. Apêndices

> **Nota sobre os diagramas:** todos os diagramas estão em **Mermaid**, renderizável em GitHub/GitLab, VS Code (extensão Mermaid), Obsidian e em https://mermaid.live. Isso mantém os diagramas versionáveis junto ao código, diferentemente de imagens estáticas.

---

## 2. Situação Atual (As-Is)

### 2.1 Arquitetura atual — sistemas particionados

Cada sistema é uma aplicação Laravel monolítica com um SPA Vue embutido (compilado via Laravel Mix), autenticação via Passport e três a cinco papéis (`admin`, `judge`, `staff`, `finalist`, `design`). Os bancos são fisicamente separados e **os mesmos dados de fonograma são copiados de uma base para a outra** entre as fases (as tabelas `fonogramas`, `subscriptions`, `users` aparecem idênticas nas bases de fase 1, fase 2 e jurados).

```mermaid
flowchart TB
    subgraph Prof["Painel Profissional"]
        P1["DB fase_1<br/>subscriptions, fonogramas"]
        P2["DB fase_2<br/>+ authors, musicians,<br/>technicals, votes"]
        P1 -. cópia manual .-> P2
    end
    subgraph Est["Painel Estudantil"]
        E1["DB estudantil<br/>+ escolas, director"]
    end
    subgraph Jur["Sistema de Jurados"]
        J1["DB jurados fase_1<br/>reviews, accesses"]
        J2["DB jurados fase_2<br/>review_finalists"]
        J1 -. cópia .-> J2
    end
    P1 -. exporta dados fonogramas .-> J1
    E1 -. exporta dados fonogramas .-> J1

    classDef db fill:#e8eef7,stroke:#3b5b92,color:#1a2c4e;
    class P1,P2,E1,J1,J2 db;
```


### 2.2 Principais problemas do modelo atual

1. **Redundância de dados** — `users`, `subscriptions` e `fonogramas` existem em 5 bases; sincronização é manual e propensa a erro.
2. **Duplicação de código** — ~70 componentes Vue e dezenas de controllers repetidos entre os três projetos, com pequenas variações.
3. **Modelagem inconsistente dos participantes** — na fase 1, autores/arranjadores/músicos usam colunas `subscription_id`/`song_id` (int); na fase 2, tabelas equivalentes usam `id_subscription`/`id_fonograma`/`id_user` (bigint) e há tabelas novas (`main_interprets`, `recording_technicals`, `mixing_technicals`, `mastering_technicals`). Não há chaves estrangeiras declaradas.
4. **Critérios de avaliação embutidos em código** — a fórmula da nota (`lyrics+quality+music+arrangement+interpreter`) está fixa em `DB::raw()` dentro do `ReviewController`, dificultando parametrização.
5. **Ausência do papel de coordenador** — descrito na regra de negócio, mas inexistente nas roles atuais (`admin` acumula essa função).
6. **Votação popular frágil** — no estudantil, o voto é apenas por `ip_address`; no profissional (fase 2) já existe um fluxo mais robusto com verificação por SMS (`votes_pending`, `verification_code`), que deve ser o padrão adotado.

### 2.3 Inventário de entidades por sistema (As-Is)

**Comuns aos três sistemas (infra Laravel/Spatie/Passport):**
`users`, `password_resets`, `failed_jobs`, `migrations`, `media`, `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`, `oauth_*`.

**Domínio — Painel Profissional (fase 1 → fase 2):**

| Entidade | Fase 1 | Fase 2 | Observação |
|----------|:------:|:------:|------------|
| `subscriptions` | ✔ | ✔ | fase 2 acrescenta `aut_fon`, `aut_img`, `ao_vivo` (autorizações) |
| `fonogramas` | ✔ | ✔ | dados do fonograma + intérprete/compositor principal |
| `songs` / `soloists` / `bands` | ✔ | ✔ | estruturas auxiliares |
| `authors` / `arrangers` / `musicians` | ✔ (subscription_id/song_id) | ✔ (id_subscription/id_fonograma/id_user) | participantes |
| `main_interprets` | — | ✔ | intérprete principal (complementar) |
| `recording_technicals` / `mixing_technicals` / `mastering_technicals` | — | ✔ | técnicos por função |
| `finalists` | ✔ | ✔ | classificação |
| `reviews` | ✔ | ✔ | notas importadas |
| `votes` / `votes_pending` / `sms_templates` | — | ✔ | votação popular com SMS |
| `black_list_mail_domain` | — | ✔ | antifraude de e-mail |
| `activity_log` | — | ✔ | auditoria (spatie/activitylog) |

**Domínio — Painel Estudantil (exclusivos):**
`escolas` (NTE, município, tipo, código INEP, senha gerada), e em `subscriptions` os campos `director_name`, `director_registration`, `school_id`, `school_name`, `school_code`. Comando artisan `escolas:gerar-usuarios` cria um login por escola (username = código da escola).

**Domínio — Sistema de Jurados (exclusivos):**
`accesses` (log de acesso do jurado), `reviews` (com `lyrics`, `quality`, `music`, `arrangement`, `interpreter` em float), `review_finalists` (fase 2: `music`, `arrangement`, `interpreter`), `fonogram_observation` (observações do corpo técnico/jurídico).

---

## 3. Arquitetura e Design da Nova Plataforma (To-Be)

### 3.1 Visão geral

A nova plataforma é um **monólito modular** (modular monolith) com backend Laravel 12 expondo uma **API REST/JSON** consumida por um **SPA Vue 3** único. Um mesmo código-base atende a todos os perfis (proponente profissional, diretor de escola, jurídico, jurado, coordenador, gestor e público), com o comportamento controlado por **papéis/permissões** e por **parâmetros de edição**. O hotsite público e o CMS fazem parte do mesmo ambiente.

```mermaid
flowchart TB
    subgraph Client["Camada de Apresentação"]
        SPA["SPA Vue 3 (Vite)<br/>Área do Proponente / Jurado / Admin"]
        HOT["Hotsite Público SSR/SSG<br/>Votação Popular + Conteúdo CMS"]
    end

    subgraph Edge["Borda"]
        LB["Load Balancer / Nginx"]
        WAF["WAF + Rate Limit + reCAPTCHA"]
    end

    subgraph App["Aplicação Laravel 12 (PHP 8.3)"]
        API["API REST /api/v1<br/>Sanctum (SPA) + tokens"]
        MOD1["Módulo Inscrição"]
        MOD2["Módulo Avaliação"]
        MOD3["Módulo Jurídico"]
        MOD4["Módulo Escolas"]
        MOD5["Módulo CMS/Hotsite"]
        MOD6["Módulo Votação"]
        MOD7["Módulo Parametrização"]
        QUEUE["Filas (Horizon)<br/>e-mail, SMS, PDFs"]
    end

    subgraph Data["Camada de Dados"]
        DB[("MySQL 8<br/>base única")]
        REDIS[("Redis<br/>cache/sessão/fila")]
        S3[("Object Storage S3<br/>PDFs, MP3, imagens")]
    end

    subgraph Ext["Serviços Externos"]
        SMTP["SMTP / e-mail"]
        SMS["Gateway SMS"]
        SEDUC["Base SEC-BA / INEP<br/>(escolas)"]
    end

    SPA --> LB
    HOT --> LB
    LB --> WAF --> API
    API --> MOD1 & MOD2 & MOD3 & MOD4 & MOD5 & MOD6 & MOD7
    MOD1 & MOD2 & MOD3 & MOD4 & MOD5 & MOD6 & MOD7 --> DB
    API --> REDIS
    MOD1 --> S3
    QUEUE --> SMTP & SMS
    MOD4 -. importação .-> SEDUC
    API --> QUEUE

    classDef c fill:#eaf3ea,stroke:#3c7a3c,color:#173d17;
    classDef d fill:#e8eef7,stroke:#3b5b92,color:#1a2c4e;
    classDef e fill:#f7f0e8,stroke:#946b28,color:#4e370f;
    class SPA,HOT,API,MOD1,MOD2,MOD3,MOD4,MOD5,MOD6,MOD7,QUEUE c;
    class DB,REDIS,S3 d;
    class SMTP,SMS,SEDUC e;
```

### 3.2 Decisões de arquitetura (ADR resumidas)

| Decisão | Escolha | Justificativa |
|---------|---------|---------------|
| Estilo arquitetural | Monólito modular | Volume moderado (centenas a milhares de inscrições/edição); microsserviços trariam complexidade desnecessária. Módulos com fronteiras claras permitem evolução futura. |
| Autenticação SPA | **Laravel Sanctum** (cookie/SPA) | Substitui Passport; mais simples para SPA de 1º-party. Tokens pessoais para integrações. |
| Autorização | **Spatie Permission** (papéis + permissões) | Já dominado pela equipe; mantém continuidade. Acrescenta papéis `coordinator`, `legal`, `cms_editor`, `school_director`. |
| Upload de arquivos | **Spatie MediaLibrary v11** + S3 | Mantém o modelo polimórfico `media` já usado; troca disco local por object storage. |
| Frontend | **Vue 3 + Pinia + Vue Router + Vite** | Pinia substitui Vuex; Vite substitui Laravel Mix; Composition API. |
| Hotsite/CMS | **Inertia.js ou Nuxt (SSR)** para SEO | O hotsite precisa ser indexável e rápido; conteúdo servido do CMS. |
| Filas | **Redis + Horizon** | E-mails de verificação, envio de SMS de voto, geração de PDFs/relatórios. |
| Parametrização | Tabela `edition_settings` (chave/valor tipado) por edição | Remove regras fixas do código (nº de fonogramas, fórmula de nota, datas de fase). |

### 3.3 Modelo de camadas (backend)

```mermaid
flowchart LR
    C["Controllers<br/>(API Resources)"] --> S["Services<br/>(regras de negócio)"]
    S --> R["Repositories /<br/>Eloquent Models"]
    R --> DB[("MySQL")]
    S --> P["Policies<br/>(autorização)"]
    S --> E["Events / Listeners"]
    E --> J["Jobs (fila)"]
    C --> FR["Form Requests<br/>(validação)"]
    C --> RES["API Resources<br/>(serialização)"]

    classDef c fill:#eef2fb,stroke:#3b5b92,color:#1a2c4e;
    class C,S,R,P,E,J,FR,RES c;
```

### 3.4 Módulos funcionais

- **Inscrição (Subscription/Fonograma):** cadastro do proponente, do fonograma e — na 2ª etapa — de todos os participantes (autores, compositores, intérpretes, músicos, arranjadores, técnicos de gravação/mixagem/masterização). Respeita o limite parametrizado de fonogramas por usuário.
- **Escolas:** CRUD de instituições, importação da base SEC-BA/INEP, vínculo de inscrições estudantis à escola, sendo que somente uma inscrição por escola que deve também ser parametrizado.
- **Jurídico (Legal):** fila de conferência documental; acesso a dados e PDFs; aprovação/reprovação com observações.
- **Avaliação (Review):** avaliação por critérios parametrizados, em 1ª e 2ª fases; na 2ª fase o jurado vê a nota anterior. Segregação por categoria (profissional/estudantil, canção/instrumental).
- **Coordenação:** visão ampliada das avaliações do corpo de jurados da sua categoria (notas individuais aplicadas pelos jurados, médias).
- **CMS/Hotsite:** gestão de páginas, seções, banners, notícias e mídia do site público pela equipe da Rádio.
- **Votação Popular:** publicação das 50 finalistas e voto do público com verificação (CPF + telefone + SMS + reCAPTCHA), antifraude.
- **Parametrização:** edições do festival, fases, prazos, limites, categorias, critérios e pesos de avaliação.

---

## 4. Diagrama de Casos de Uso

### 4.1 Atores

| Ator | Descrição |
|------|-----------|
| **Proponente Profissional** | Artista/produtor que se inscreve na categoria profissional. |
| **Diretor de Escola** | Responsável pela inscrição estudantil. |
| **Jurídico** | Confere a documentação dos participantes e valida/reprova inscrições. |
| **Jurado** | Avalia os fonogramas atribuindo notas por critério (2 fases). |
| **Coordenador** | Jurado com visão ampliada da avaliação da sua categoria. |
| **Gestor (Admin)** | Configura a edição, fases, limites, critérios; opera relatórios. |
| **Editor de Conteúdo (Rádio)** | Gerencia o hotsite via CMS. |
| **Público (Votante)** | Vota nas 50 finalistas na votação popular. |
| **Gateway SMS / E-mail** | Atores externos de notificação/verificação. |

### 4.2 Visão geral dos casos de uso

```mermaid
flowchart LR
    PROF(("Proponente<br/>Profissional"))
    DIR(("Diretor<br/>de Escola"))
    LEGAL(("Jurídico"))
    JUR(("Jurado"))
    COORD(("Coordenador"))
    ADMIN(("Gestor"))
    CMS(("Editor<br/>Rádio"))
    PUB(("Público"))
    SEDUC(("SEC-BA/INEP"))
    SMS(("SMS/E-mail"))

    subgraph Sistema["Plataforma Integrada do Festival"]
        UC1["Autenticar-se"]
        UC2["Cadastrar fonograma (Fase 1)"]
        UC3["Enviar dados complementares (Fase 2)"]
        UC4["Gerir participantes do fonograma"]
        UC5["Enviar documentos (PDF)"]
        UC6["Cadastrar dados da escola e do aluno"]
        UC7["Validar documentação"]
        UC8["Classificar 50 finalistas"]
        UC9["Avaliar fonograma (Fase 1)"]
        UC10["Reavaliar finalista (Fase 2)"]
        UC11["Consultar avaliações da categoria"]
        UC12["Parametrizar edição/fases/limites"]
        UC13["Configurar critérios e pesos"]
        UC14["Gerir escolas e diretores"]
        UC15["Gerir conteúdo do hotsite"]
        UC16["Publicar finalistas"]
        UC17["Votar em finalista (voto popular)"]
        UC18["Emitir relatórios/resultados"]
    end

    PROF --> UC1 & UC2 & UC3 & UC4 & UC5
    DIR --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6
    LEGAL --> UC1 & UC7 & UC8
    JUR --> UC1 & UC9 & UC10
    COORD --> UC1 & UC9 & UC10 & UC11
    ADMIN --> UC1 & UC12 & UC13 & UC14 & UC16 & UC18
    CMS --> UC1 & UC15
    PUB --> UC17
    UC6 -. importa .-> SEDUC
    UC17 -. verifica .-> SMS
    UC1 -. verifica e-mail .-> SMS

    classDef uc fill:#eef2fb,stroke:#3b5b92,color:#1a2c4e;
    class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13,UC14,UC15,UC16,UC17,UC18 uc;
```

### 4.3 Relações «include» / «extend» relevantes

- **UC2 Cadastrar fonograma** «include» **UC1 Autenticar-se**; é limitado pelo parâmetro *fonogramas por usuário*.
- **UC3 Enviar dados complementares** «include» **UC4 Gerir participantes** (obrigatório ≥1 componente por categoria: música, composição, interpretação e técnico — o próprio proponente pode ocupar o papel).
- **UC6 Cadastrar dados da escola/aluno** «extend» **UC2**, aplicável apenas à categoria estudantil.
- **UC8 Classificar 50 finalistas** «include» **UC7 Validar documentação** (só entram na 2ª fase inscrições com documentação aprovada).
- **UC10 Reavaliar finalista** «extend» **UC9**, exibindo a nota da fase anterior ao jurado.
- **UC11 Consultar avaliações** disponível somente ao **Coordenador** (visão ampliada).
- **UC17 Votar** «include» verificação por CPF + telefone + SMS + reCAPTCHA (antifraude).

### 4.4 Especificação resumida — casos de uso críticos

**UC2 — Cadastrar Fonograma (Fase 1)**
- *Pré-condições:* usuário autenticado; período de inscrição aberto (parâmetro); limite de fonogramas não atingido.
- *Fluxo principal:* informa dados do fonograma (nome, categoria canção/instrumental, tipo solo/grupo, duração, ISRC, ano, gênero, release, redes) e dados do intérprete principal ou compositor. No estudantil, informa também escola e dados do aluno.
- *Pós-condições:* fonograma criado com `status = rascunho`; contabiliza contra o limite do usuário.
- *Exceções:* limite atingido → bloqueia novo cadastro; período fechado → somente leitura.

**UC3 — Enviar Dados Complementares (Fase 2)**
- *Pré-condições:* fonograma da Fase 1 concluído; janela da Fase 2 aberta.
- *Fluxo principal:* cadastra todos os participantes — autores, compositores, intérpretes, músicos, arranjadores, técnicos de gravação, mixagem e masterização — e anexa os PDFs dos documentos. Regra: pelo menos 1 componente para cada categoria (podendo ser o próprio proponente).
- *Pós-condições:* fonograma marcado como `documentos_enviados`; liberado para o Jurídico.

**UC7/UC8 — Validar Documentação e Classificar Finalistas**
- *Ator:* Jurídico. Acessa dados cadastrados + PDFs. Aprova/reprova com observação.
- *Pós-condições:* aprovados tornam-se elegíveis; sistema classifica as **50 finalistas** por categoria conforme critério da edição.

**UC10 — Reavaliar Finalista (Fase 2)**
- *Ator:* Jurado/Coordenador. Exibe a avaliação anterior com as notas dadas; jurado atribui **nova nota** por critério.
- *Regra:* 5 jurados profissionais + 5 estudantis; 1 coordenador por categoria vê o detalhamento das avaliações dos demais.

---

## 5. Nova Modelagem de Dados (To-Be)

A base única elimina a replicação atual e normaliza os pontos frágeis do legado. As mudanças estruturais mais importantes são:

1. **Edição como raiz de tudo** — `editions`, `edition_phases` e `edition_settings` permitem operar várias edições do festival sem recriar bancos, e movem para dados as regras hoje fixas em código (nº de fonogramas por usuário, datas de fase, categorias ativas).
2. **Participantes unificados** — as 8 tabelas legadas (`authors`, `arrangers`, `musicians`, `soloists`, `main_interprets`, `recording_/mixing_/mastering_technicals`) são consolidadas em **`participants`** com um enum `role`, mais uma tabela de perfil reutilizável **`technicians`**. Isso resolve a inconsistência de nomes de coluna entre fases e garante a regra "≥1 componente por categoria".
3. **Avaliação parametrizável** — em vez de colunas fixas (`lyrics`, `quality`, `music`, `arrangement`, `interpreter`), a nota vira **`evaluation_criteria`** (definição por categoria/fase, com peso) + **`review_scores`** (nota por critério). A fórmula deixa de ser `DB::raw()` no controller.
4. **Corpo de jurados modelado** — `judge_panels` (um por categoria) e `judge_panel_members` (com flag `is_coordinator`) representam formalmente os 5+5 jurados e os 2 coordenadores.
5. **Fluxo jurídico explícito** — `legal_reviews` registra a conferência documental que antecede a classificação das 50 finalistas.
6. **Votação popular padronizada** — adota o fluxo com verificação por SMS (CPF + telefone) já existente no painel profissional, com antifraude, para as duas categorias.
7. **CMS relacional** — `cms_pages`, `cms_blocks`, `cms_news` e `cms_menus` para o hotsite gerenciável pela Rádio.

### 5.1 Agrupamento lógico das tabelas

| Domínio | Tabelas |
|---------|---------|
| Identidade & Acesso | `users`, `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`, `personal_access_tokens` (Sanctum), `accesses` |
| Edição & Parâmetros | `editions`, `edition_phases`, `edition_settings`, `evaluation_criteria` |
| Escolas | `schools`, `school_director_users` (vínculo) |
| Inscrição | `subscriptions`, `students`, `fonogramas`, `participants`, `technicians` |
| Documentos/Mídia | `media` (Spatie, polimórfica) |
| Jurídico | `legal_reviews`, `fonogram_observations` |
| Avaliação | `judge_panels`, `judge_panel_members`, `reviews`, `review_scores`, `finalists` |
| Votação Popular | `popular_votes`, `popular_votes_pending`, `sms_templates`, `blacklisted_email_domains` |
| CMS/Hotsite | `cms_pages`, `cms_blocks`, `cms_news`, `cms_menus`, `cms_menu_items` |
| Auditoria/Infra | `activity_log`, `jobs`, `failed_jobs`, `migrations`, `password_reset_tokens` |

### 5.2 Diagrama Entidade-Relacionamento (núcleo do domínio)

```mermaid
erDiagram
    EDITIONS ||--o{ EDITION_PHASES : possui
    EDITIONS ||--o{ EDITION_SETTINGS : parametriza
    EDITIONS ||--o{ EVALUATION_CRITERIA : define
    EDITIONS ||--o{ SUBSCRIPTIONS : recebe
    EDITIONS ||--o{ JUDGE_PANELS : organiza
    EDITIONS ||--o{ SCHOOLS : cadastra

    USERS ||--o{ SUBSCRIPTIONS : realiza
    USERS ||--o{ REVIEWS : avalia
    USERS ||--o{ LEGAL_REVIEWS : valida
    USERS ||--o{ JUDGE_PANEL_MEMBERS : compoe
    USERS ||--o{ ACCESSES : registra

    SCHOOLS ||--o{ SUBSCRIPTIONS : vincula
    SCHOOLS ||--o| SCHOOL_DIRECTOR_USERS : credencia

    SUBSCRIPTIONS ||--o{ FONOGRAMAS : inscreve
    SUBSCRIPTIONS ||--o| STUDENTS : possui
    SUBSCRIPTIONS ||--o{ PARTICIPANTS : agrupa

    FONOGRAMAS ||--o{ PARTICIPANTS : credita
    FONOGRAMAS ||--o{ REVIEWS : recebe
    FONOGRAMAS ||--o{ LEGAL_REVIEWS : submete
    FONOGRAMAS ||--o{ FONOGRAM_OBSERVATIONS : anota
    FONOGRAMAS ||--o| FINALISTS : classifica
    FONOGRAMAS ||--o{ POPULAR_VOTES : concorre

    PARTICIPANTS }o--o| TECHNICIANS : referencia

    EVALUATION_CRITERIA ||--o{ REVIEW_SCORES : pontua
    REVIEWS ||--o{ REVIEW_SCORES : detalha

    JUDGE_PANELS ||--o{ JUDGE_PANEL_MEMBERS : contem

    POPULAR_VOTES_PENDING ||..|| POPULAR_VOTES : confirma

    EDITIONS {
        bigint id PK
        string name
        int year
        string slug
        boolean is_active
    }
    EDITION_PHASES {
        bigint id PK
        bigint edition_id FK
        enum type "inscricao_f1|inscricao_f2|juridico|avaliacao_f1|avaliacao_f2|votacao"
        datetime starts_at
        datetime ends_at
        boolean is_open
    }
    EDITION_SETTINGS {
        bigint id PK
        bigint edition_id FK
        string key "ex: max_fonogramas_por_usuario"
        string value
        enum type "int|bool|string|json|date"
    }
    EVALUATION_CRITERIA {
        bigint id PK
        bigint edition_id FK
        enum category "profissional|estudantil"
        enum song_category "cancao|instrumental"
        enum phase "1|2"
        string code "lyrics|quality|music|arrangement|interpreter"
        string label
        decimal weight
        decimal min_score
        decimal max_score
        boolean is_active
    }
    SCHOOLS {
        bigint id PK
        bigint edition_id FK
        string nte
        string municipio
        string tipo_escola
        string codigo
        string codigo_inep
        string anexo
        string nome
    }
    SCHOOL_DIRECTOR_USERS {
        bigint id PK
        bigint school_id FK
        bigint user_id FK
        string director_name
        string director_registration
    }
    SUBSCRIPTIONS {
        bigint id PK
        bigint user_id FK
        bigint edition_id FK
        bigint school_id FK "nullable"
        enum category "profissional|estudantil"
        string name
        string artistic_name
        string cpf
        string rg
        boolean is_baiano
        boolean aut_fon
        boolean aut_img
        boolean ao_vivo
    }
    STUDENTS {
        bigint id PK
        bigint subscription_id FK
        string nome
        date data_nascimento
        string serie_ano
        string matricula
        string responsavel
    }
    FONOGRAMAS {
        bigint id PK
        bigint subscription_id FK
        bigint edition_id FK
        string nome_musica
        enum categoria "cancao|instrumental"
        enum tipo "solo|grupo"
        text letra_musica
        string duracao
        string isrc
        string ano_producao
        string genero_musical
        enum status "rascunho|fase1_ok|documentos_enviados|em_validacao|aprovado|reprovado|finalista"
        boolean is_finalist
    }
    PARTICIPANTS {
        bigint id PK
        bigint fonograma_id FK
        bigint subscription_id FK
        bigint user_id FK "nullable"
        bigint technician_id FK "nullable"
        enum role "author|composer|main_interpreter|interpreter|musician|arranger|tech_recording|tech_mixing|tech_mastering"
        string name
        string cpf
        boolean from_bahia
        string instrument
        text description
    }
    TECHNICIANS {
        bigint id PK
        bigint user_id FK
        string name
        string cpf
        string studio_name
        boolean home_studio
    }
    REVIEWS {
        bigint id PK
        bigint edition_id FK
        bigint fonograma_id FK
        bigint user_id FK
        enum phase "1|2"
        enum category "profissional|estudantil"
        text description
        decimal total_score
    }
    REVIEW_SCORES {
        bigint id PK
        bigint review_id FK
        bigint criterion_id FK
        decimal score
    }
    LEGAL_REVIEWS {
        bigint id PK
        bigint fonograma_id FK
        bigint user_id FK
        enum status "pendente|aprovado|reprovado"
        text notes
        datetime reviewed_at
    }
    FONOGRAM_OBSERVATIONS {
        bigint id PK
        bigint fonograma_id FK
        bigint user_id FK
        text description
    }
    FINALISTS {
        bigint id PK
        bigint edition_id FK
        bigint fonograma_id FK
        bigint subscription_id FK
        enum category "profissional|estudantil"
        enum song_category "cancao|instrumental"
        int rank
        datetime classified_at
    }
    JUDGE_PANELS {
        bigint id PK
        bigint edition_id FK
        enum category "profissional|estudantil"
    }
    JUDGE_PANEL_MEMBERS {
        bigint id PK
        bigint judge_panel_id FK
        bigint user_id FK
        boolean is_coordinator
    }
    POPULAR_VOTES {
        bigint id PK
        bigint edition_id FK
        bigint fonograma_id FK
        string cpf UK
        string phone UK
        string ip_address
        datetime verified_at
        boolean vote_counted
    }
    POPULAR_VOTES_PENDING {
        bigint id PK
        bigint fonograma_id FK
        string cpf
        string phone
        string verification_code
        enum status "pending|code_sent|verified|expired|cancelled"
    }
    ACCESSES {
        bigint id PK
        bigint user_id FK
        string name
        datetime datetime
    }
```

> As tabelas de infraestrutura (Spatie Permission, `media`, Sanctum, filas, `activity_log`, `sms_templates`, `blacklisted_email_domains`) e o CMS (`cms_*`) foram omitidas do ER acima por clareza e estão detalhadas no arquivo **`novo_modelo_de_dados.sql`**.

---

## 6. Diagrama de Classes (Modelo de Domínio)

Representa as classes de domínio (Eloquent Models + Services) da nova plataforma, com os principais atributos, métodos de negócio e relacionamentos.

```mermaid
classDiagram
    class Edition {
        +int id
        +string name
        +int year
        +bool isActive
        +phases() HasMany
        +settings() HasMany
        +criteria() HasMany
        +getSetting(key) mixed
        +isPhaseOpen(type) bool
    }
    class EditionPhase {
        +int id
        +PhaseType type
        +datetime startsAt
        +datetime endsAt
        +bool isOpen
        +isCurrentlyOpen() bool
    }
    class EditionSetting {
        +string key
        +string value
        +string type
        +castedValue() mixed
    }
    class EvaluationCriterion {
        +string code
        +string label
        +float weight
        +float minScore
        +float maxScore
        +Category category
        +SongCategory songCategory
        +int phase
    }
    class User {
        +int id
        +string name
        +string email
        +string username
        +subscriptions() HasMany
        +reviews() HasMany
        +panelMemberships() HasMany
        +isCoordinator() bool
        +hasRole(role) bool
    }
    class School {
        +int id
        +string nome
        +string codigoInep
        +string nte
        +string municipio
        +subscriptions() HasMany
        +director() HasOne
        +generateDirectorCredentials() void
    }
    class Subscription {
        +int id
        +Category category
        +string name
        +string cpf
        +bool autFon
        +bool autImg
        +fonogramas() HasMany
        +student() HasOne
        +school() BelongsTo
        +canAddFonograma() bool
    }
    class Student {
        +string nome
        +date dataNascimento
        +string serieAno
        +string matricula
    }
    class Fonograma {
        +int id
        +string nomeMusica
        +SongCategory categoria
        +string tipo
        +FonogramaStatus status
        +bool isFinalist
        +participants() HasMany
        +reviews() HasMany
        +legalReview() HasOne
        +documents() MorphMany
        +hasAllRequiredParticipants() bool
        +submitForLegal() void
    }
    class Participant {
        +ParticipantRole role
        +string name
        +string cpf
        +bool fromBahia
        +technician() BelongsTo
    }
    class Technician {
        +string name
        +string studioName
        +bool homeStudio
    }
    class Review {
        +int id
        +int phase
        +string description
        +float totalScore
        +scores() HasMany
        +computeTotal() float
    }
    class ReviewScore {
        +float score
        +criterion() BelongsTo
    }
    class LegalReview {
        +LegalStatus status
        +string notes
        +datetime reviewedAt
        +approve() void
        +reject(reason) void
    }
    class Finalist {
        +Category category
        +int rank
        +datetime classifiedAt
    }
    class JudgePanel {
        +Category category
        +members() HasMany
        +coordinator() HasOne
    }
    class JudgePanelMember {
        +bool isCoordinator
    }
    class PopularVote {
        +string cpf
        +string phone
        +datetime verifiedAt
        +bool voteCounted
    }
    class CmsPage {
        +string slug
        +string title
        +string status
        +blocks() HasMany
        +publish() void
    }

    class SubscriptionService {
        +register(dto) Subscription
        +enforceFonogramaLimit(user) void
    }
    class LegalValidationService {
        +validate(fonograma, decision) LegalReview
        +classifyFinalists(edition, category) Collection
    }
    class EvaluationService {
        +submitReview(judge, fonograma, scores) Review
        +previousReview(fonograma, judge) Review
    }
    class PopularVoteService {
        +requestCode(cpf, phone, fonograma) void
        +confirm(cpf, code) PopularVote
    }

    Edition "1" --> "*" EditionPhase
    Edition "1" --> "*" EditionSetting
    Edition "1" --> "*" EvaluationCriterion
    Edition "1" --> "*" Subscription
    Edition "1" --> "*" JudgePanel
    Edition "1" --> "*" School
    User "1" --> "*" Subscription
    User "1" --> "*" Review
    School "1" --> "*" Subscription
    School "1" --> "0..1" User : director
    Subscription "1" --> "*" Fonograma
    Subscription "1" --> "0..1" Student
    Subscription "1" --> "*" Participant
    Fonograma "1" --> "*" Participant
    Fonograma "1" --> "*" Review
    Fonograma "1" --> "0..1" LegalReview
    Fonograma "1" --> "0..1" Finalist
    Fonograma "1" --> "*" PopularVote
    Participant "*" --> "0..1" Technician
    Review "1" --> "*" ReviewScore
    EvaluationCriterion "1" --> "*" ReviewScore
    JudgePanel "1" --> "*" JudgePanelMember
    JudgePanelMember "*" --> "1" User
    CmsPage "1" --> "*" CmsPage : blocks

    SubscriptionService ..> Subscription
    LegalValidationService ..> LegalReview
    LegalValidationService ..> Finalist
    EvaluationService ..> Review
    PopularVoteService ..> PopularVote
```

### 6.1 Enumerações de domínio

- `PhaseType`: `inscricao_f1`, `inscricao_f2`, `juridico`, `avaliacao_f1`, `avaliacao_f2`, `votacao`
- `Category`: `profissional`, `estudantil`
- `SongCategory`: `cancao`, `instrumental`
- `FonogramaStatus`: `rascunho`, `fase1_ok`, `documentos_enviados`, `em_validacao`, `aprovado`, `reprovado`, `finalista`
- `ParticipantRole`: `author`, `composer`, `main_interpreter`, `interpreter`, `musician`, `arranger`, `tech_recording`, `tech_mixing`, `tech_mastering`
- `LegalStatus`: `pendente`, `aprovado`, `reprovado`

---

## 7. Diagrama de Estados

### 7.1 Ciclo de vida do Fonograma

O estado do fonograma é o eixo que conecta inscrição, jurídico, avaliação e resultado.

```mermaid
stateDiagram-v2
    [*] --> Rascunho : proponente inicia (Fase 1)
    Rascunho --> Fase1_Dados_Enviados : fonograma + dados do<br/>intérprete/compositor salvos
    Fase1_Dados_Enviados --> Rascunho : edição durante janela F1
    Fase1_Dados_Enviados --> Em_Avaliacao_F1 : jurados avaliam todos<br/>os fonogramas (Fase 1)
    
    Em_Avaliacao_F1 --> Finalistas_Selecionados : definidos 50 finalistas<br/>e 15 suplentes
    Em_Avaliacao_F1 --> Nao_Classificado : fora dos 50+15 suplentes
    Nao_Classificado --> Encerrado

    Finalistas_Selecionados --> Documentos_Enviados : proponentes enviam<br/>PDFs (Fase 2)
    Documentos_Enviados --> Em_Validacao : jurídico assume o item
    Em_Validacao --> Aprovado : documentação conforme
    Em_Validacao --> Reprovado : documentação irregular
    
    Reprovado --> Documentos_Enviados : reenvio dentro do prazo
    Reprovado --> Convocar_Suplente : substituição por suplente
    Convocar_Suplente --> Em_Avaliacao_F2

    Aprovado --> Em_Avaliacao_F2 : jurados reavaliam (Fase 2)
    Em_Avaliacao_F2 --> Premiado : vencedor por categoria/prêmio
    Em_Avaliacao_F2 --> Encerrado : sem premiação
    
    Premiado --> [*]
    Encerrado --> [*]

    note right of Documentos_Enviados
        Regra: pelo menos 1 componente
        para cada categoria (música,
        composição, interpretação,
        técnico) - pode ser o proponente
    end note
    note right of Em_Avaliacao_F2
        Votação Popular ocorre em
        paralelo sobre os 50 finalistas.
        Suplentes aguardam substituição
        se necessário.
    end note
```

### 7.2 Ciclo de vida do Voto Popular (com verificação SMS)

```mermaid
stateDiagram-v2
    [*] --> Pending : público informa CPF + telefone + fonograma
    Pending --> Code_Sent : reCAPTCHA ok + SMS disparado
    Code_Sent --> Verified : código correto informado
    Code_Sent --> Expired : tempo esgotado
    Code_Sent --> Cancelled : CPF/telefone já votou (antifraude)
    Expired --> [*]
    Cancelled --> [*]
    Verified --> Counted : voto persistido e contabilizado
    Counted --> [*]
```

### 7.3 Ciclo de vida da Inscrição do Proponente

```mermaid
stateDiagram-v2
    [*] --> Nao_Verificado : conta criada
    Nao_Verificado --> Verificado : e-mail confirmado
    Verificado --> Perfil_Completo : dados pessoais/escola preenchidos
    Perfil_Completo --> Com_Fonogramas : 1..N fonogramas (limite parametrizado)
    Com_Fonogramas --> Perfil_Completo : remove fonograma (janela aberta)
    Perfil_Completo --> Somente_Leitura : período encerrado
    Com_Fonogramas --> Somente_Leitura : período encerrado
    Somente_Leitura --> [*]
```

---

## 8. Diagrama de Atividades

### 8.1 Fluxo ponta-a-ponta do Festival

```mermaid
flowchart TD
    A([Início da Edição]) --> B[/Gestor parametriza edição:<br/>fases, prazos, limite de fonogramas,<br/>categorias e critérios/]
    B --> C{Categoria do proponente}
    
    C -->|Profissional| D[Proponente autentica]
    C -->|Estudantil| E[Diretor autentica<br/>login vinculado à escola]
    E --> F[Cadastra dados da escola e do aluno]
    D --> G
    F --> G
    
    G[Fase 1: cadastra fonograma +<br/>intérprete e compositor principal]
    G --> H{Janela F1 e limite<br/>de fonogramas OK?}
    H -->|Não| I[Aguardar ou bloqueado]
    H -->|Sim| J[Jurados avaliam TODOS<br/>os fonogramas da Fase 1]
    
    J --> K{Classificado entre<br/>50 finalistas ou<br/>15 suplentes?}
    K -->|Não| L[Encerrado]
    K -->|Sim| M[Publica finalistas e<br/>suplentes no Hotsite]
    
    M --> N[Fase 2: selecionados enviam<br/>todos os participantes<br/>música, composição,<br/>interpretação e técnicos]
    N --> O{>=1 componente<br/>por categoria?}
    O -->|Não| N
    O -->|Sim| P[Anexa PDFs dos documentos]
    
    P --> Q[Jurídico confere dados + PDFs]
    Q --> R{Documentação<br/>conforme?}
    R -->|Não| S[Reprova com observação]
    S --> T{Prazo de<br/>reenvio?}
    T -->|Sim| N
    T -->|Não| U[Convoca suplente]
    U --> N
    
    R -->|Sim| V[Aprova documentação]
    V --> W[Fase 2: Jurados reavaliam<br/>os fonogramas aprovados]
    
    Y --> X[Votação Popular aberta<br/>verificação por SMS]
    W --> Y[Coordenador consolida notas<br/>visão ampliada da categoria]
    X --> Z
    Y --> Z[Apuração e resultado final]
    Z --> AA([Premiação])

    classDef start fill:#dfeee0,stroke:#3c7a3c,color:#173d17;
    classDef dec fill:#fbf3df,stroke:#946b28,color:#4e370f;
    class A,AA start;
    class C,H,K,O,R,T dec;
```

### 8.2 Raias (swimlane) — Fase de Avaliação em duas etapas

```mermaid
flowchart TD
    subgraph GESTOR
        G1[Abre Fase de Avaliação 1]
        G5[Abre Fase de Avaliação 2]
    end
    subgraph JURADO
        J1[Acessa fila de fonogramas da<br/>sua categoria]
        J2[Atribui notas por critério<br/>canção: letra+qualidade+música+arranjo+interpretação<br/>instrumental: sem letra]
        J3[Registra observação opcional]
        J6[Reavalia finalista vendo<br/>a nota anterior]
    end
    subgraph JURIDICO
        L1[Valida documentação]
        L2[Dispara classificação 50 finalistas]
    end
    subgraph COORDENADOR
        C1[Consulta notas individuais,<br/>médias e divergências]
        C2[Consolida resultado da categoria]
    end

    G1 --> J1 --> J2 --> J3 --> L1
    L1 --> L2 --> G5 --> J6 --> C1 --> C2

    classDef a fill:#eef2fb,stroke:#3b5b92,color:#1a2c4e;
    class G1,G5,J1,J2,J3,J6,L1,L2,C1,C2 a;
```

---

## 9. Diagrama de Implantação

### 9.1 Topologia de produção

```mermaid
flowchart TB
    subgraph Internet
        USR["Navegador<br/>Proponente / Jurado / Admin"]
        PUBU["Navegador<br/>Público (votação)"]
    end

    subgraph CDN["CDN / DNS"]
        CF["CDN + TLS + WAF"]
    end

    subgraph DMZ["Zona Pública"]
        NGX1["Nginx (Reverse Proxy)<br/>nó 1"]
        NGX2["Nginx (Reverse Proxy)<br/>nó 2"]
    end

    subgraph AppTier["Servidores de Aplicação (auto-scaling)"]
        PHP1["PHP-FPM 8.3 + Laravel 12<br/>app node 1"]
        PHP2["PHP-FPM 8.3 + Laravel 12<br/>app node 2"]
        WRK["Worker Horizon<br/>filas: email, sms, pdf"]
        SCH["Scheduler (cron)<br/>abre/fecha fases"]
    end

    subgraph DataTier["Zona de Dados (privada)"]
        MYSQLM[("MySQL 8 - Primário")]
        MYSQLR[("MySQL 8 - Réplica leitura")]
        REDIS[("Redis - cache/sessão/fila")]
        S3[("Object Storage S3<br/>PDFs / MP3 / imagens")]
    end

    subgraph ExtSvc["Serviços Externos"]
        SMTP["Servidor SMTP"]
        SMSGW["Gateway SMS"]
        SEDUC["API/Import SEC-BA · INEP"]
        RECAP["reCAPTCHA"]
    end

    USR --> CF
    PUBU --> CF
    CF --> NGX1 & NGX2
    NGX1 --> PHP1 & PHP2
    NGX2 --> PHP1 & PHP2
    PHP1 & PHP2 --> MYSQLM
    PHP1 & PHP2 --> MYSQLR
    PHP1 & PHP2 --> REDIS
    PHP1 & PHP2 --> S3
    WRK --> MYSQLM
    WRK --> REDIS
    WRK --> SMTP & SMSGW
    SCH --> MYSQLM
    PHP1 & PHP2 --> RECAP
    WRK -. importação .-> SEDUC
    MYSQLM --> MYSQLR

    classDef app fill:#eaf3ea,stroke:#3c7a3c,color:#173d17;
    classDef data fill:#e8eef7,stroke:#3b5b92,color:#1a2c4e;
    classDef ext fill:#f7f0e8,stroke:#946b28,color:#4e370f;
    class PHP1,PHP2,WRK,SCH,NGX1,NGX2 app;
    class MYSQLM,MYSQLR,REDIS,S3 data;
    class SMTP,SMSGW,SEDUC,RECAP ext;
```

### 9.2 Nós, artefatos e protocolos

| Nó | Artefato | Tecnologia | Protocolo |
|----|----------|------------|-----------|
| Reverse Proxy | build do SPA + TLS | Nginx | HTTPS 443 |
| App node | `festival-api` (Laravel) | PHP-FPM 8.3 | FastCGI / HTTP interno |
| Worker | jobs de fila | Laravel Horizon | Redis protocol |
| Scheduler | comandos artisan | cron/systemd | — |
| Banco primário | schema único | MySQL 8 (InnoDB, utf8mb4) | TCP 3306 (privado) |
| Réplica | leitura/relatórios | MySQL 8 | TCP 3306 (privado) |
| Cache/Fila | sessões, cache, filas | Redis 7 | TCP 6379 (privado) |
| Storage | PDFs, MP3, imagens | S3-compatível | HTTPS |

### 9.3 Ambientes

- **Desenvolvimento:** Docker Compose (app + mysql + redis + minio) — paridade com produção.
- **Homologação:** réplica reduzida da produção, com base anonimizada.
- **Produção:** conforme topologia acima, com backups diários do MySQL (point-in-time via binlog) e versionamento no object storage.

### 9.4 Pipeline CI/CD (resumo)

```mermaid
flowchart LR
    DEV[Commit / PR] --> CI[CI: PHPUnit + Pint + PHPStan +<br/>Vitest + build Vite]
    CI --> ART[Artefato versionado]
    ART --> HML[Deploy Homologação<br/>migrate --pretend]
    HML --> APR{Aprovação}
    APR -->|ok| PRD[Deploy Produção<br/>zero-downtime + migrate]
    PRD --> OBS[Observabilidade:<br/>logs, métricas, alertas]
    classDef c fill:#eef2fb,stroke:#3b5b92,color:#1a2c4e;
    class DEV,CI,ART,HML,PRD,OBS c;
```

---

## 10. Estrutura de Dados e Contratos

### 10.1 Dicionário de dados — destaques

**`edition_settings`** — coração da parametrização. Exemplos de chaves:

| key | type | exemplo | efeito |
|-----|------|---------|--------|
| `max_fonogramas_por_usuario` | int | `1` (já foi `2`) | limita quantos fonogramas cada proponente cadastra |
| `finalistas_por_categoria` | int | `50` | tamanho do corte da classificação |
| `permite_reenvio_documentos` | bool | `true` | habilita reenvio após reprovação jurídica |
| `votacao_exige_sms` | bool | `true` | ativa verificação por SMS no voto |
| `categorias_ativas` | json | `["profissional","estudantil"]` | categorias da edição |

**`evaluation_criteria`** — substitui as colunas fixas de nota. Configuração típica reproduzindo o legado:

| category | song_category | phase | code | label | weight |
|----------|---------------|-------|------|-------|--------|
| profissional | cancao | 1 | lyrics | Letra | 1.0 |
| profissional | cancao | 1 | quality | Qualidade | 1.0 |
| profissional | cancao | 1 | music | Música | 1.0 |
| profissional | cancao | 1 | arrangement | Arranjo | 1.0 |
| profissional | cancao | 1 | interpreter | Interpretação | 1.0 |
| profissional | instrumental | 1 | quality/music/arrangement/interpreter | (sem letra) | 1.0 |
| profissional | * | 2 | music/arrangement/interpreter | (fase finalista) | 1.0 |

> Observação fiel ao código legado: na Fase 1 a nota da **canção** soma `letra+qualidade+música+arranjo+interpretação`; o **instrumental** não usa `letra`. Na Fase 2 (finalistas) o legado pontua `música+arranjo+interpretação`. Tudo isso passa a ser dado, não código.

**`participants`** — consolidação das 8 tabelas legadas. O `role` distingue a função; `technician_id` liga aos perfis técnicos reutilizáveis. A regra de negócio "≥1 componente por categoria" é verificada por `Fonograma::hasAllRequiredParticipants()` agrupando por `role`.

### 10.2 Superfície da API (REST /api/v1) — principais recursos

| Método | Rota | Perfil | Descrição |
|--------|------|--------|-----------|
| POST | `/auth/login` | público | autenticação SPA (Sanctum) |
| GET | `/editions/current` | autenticado | edição vigente + fases abertas |
| GET/POST | `/subscriptions` | proponente/diretor | cria/consulta inscrição |
| POST | `/subscriptions/{id}/students` | diretor | dados do aluno (estudantil) |
| GET/POST/PUT/DEL | `/fonogramas` | proponente | CRUD do fonograma (respeita limite) |
| POST | `/fonogramas/{id}/participants` | proponente | adiciona participante por role |
| POST | `/fonogramas/{id}/documents` | proponente | upload de PDF (MediaLibrary) |
| POST | `/fonogramas/{id}/submit` | proponente | envia para o jurídico |
| GET | `/legal/queue` | jurídico | fila de validação |
| POST | `/legal/{fonograma}/decision` | jurídico | aprova/reprova + observação |
| POST | `/legal/classify` | jurídico/admin | classifica 50 finalistas |
| GET | `/reviews/queue?phase=` | jurado | fila de avaliação da categoria |
| POST | `/reviews` | jurado | envia notas por critério |
| GET | `/reviews/{fonograma}/previous` | jurado | nota anterior (Fase 2) |
| GET | `/coordination/overview` | coordenador | visão ampliada da categoria |
| GET/POST/PUT | `/admin/editions/{id}/settings` | admin | parametrização |
| GET/POST/PUT | `/admin/schools` | admin | gestão de escolas/diretores |
| GET/POST/PUT | `/cms/pages` · `/cms/news` | editor rádio | CMS do hotsite |
| GET | `/public/finalists` | público | finalistas publicadas |
| POST | `/public/votes/request-code` | público | solicita código SMS |
| POST | `/public/votes/confirm` | público | confirma voto |

Respostas seguem **API Resources** (JSON) padronizados; validação por **Form Requests**; autorização por **Policies** (ex.: `ReviewPolicy@create` verifica se o jurado pertence ao painel da categoria e se a fase está aberta).

### 10.3 Requisitos não-funcionais

| Categoria | Requisito |
|-----------|-----------|
| Segurança | TLS obrigatório; senhas com bcrypt/argon2; CSRF/SPA via Sanctum; rate limit em login e voto; reCAPTCHA no voto; LGPD (CPF/RG cifrados em repouso ou tokenizados; consentimento registrado). |
| Antifraude (voto) | unicidade por CPF e telefone; verificação SMS; registro de IP; `blacklisted_email_domains` na inscrição. |
| Desempenho | picos de votação/inscrição suportados via cache Redis, réplica de leitura e filas para SMS/e-mail/PDF. |
| Auditoria | `activity_log` (quem alterou o quê) e `accesses` (acesso de jurados). |
| Disponibilidade | app stateless (escala horizontal); sessões/carrinho em Redis. |
| Acessibilidade/SEO | hotsite com SSR/SSG, semântica e metadados para indexação. |
| Backup/DR | backup diário + binlog (PITR) do MySQL; versionamento no object storage. |

---

## 11. Roadmap de Migração e Integração

### 11.1 Estratégia geral

A migração é **por consolidação**: cria-se a base única nova e migram-se os dados das 5 bases legadas com scripts idempotentes, deduplicando `users`/`subscriptions`/`fonogramas` (que hoje aparecem repetidos). O alvo é Laravel 12 + Vue 3; como o legado é Laravel 7, recomenda-se **reescrita incremental orientada a módulos** em vez de upgrade in-place (o salto de 5 versões maiores torna o upgrade direto arriscado).

```mermaid
flowchart LR
    F0[Fase 0<br/>Base única + infra<br/>Laravel 12 esqueleto] --> F1[Fase 1<br/>Identidade, Edição,<br/>Parametrização]
    F1 --> F2[Fase 2<br/>Inscrição + Fonograma<br/>+ Participantes unificados]
    F2 --> F3[Fase 3<br/>Escolas + Estudantil]
    F3 --> F4[Fase 4<br/>Jurídico + Classificação]
    F4 --> F5[Fase 5<br/>Avaliação 2 fases<br/>+ Coordenação]
    F5 --> F6[Fase 6<br/>CMS + Hotsite<br/>+ Votação popular]
    F6 --> F7[Fase 7<br/>Migração de dados +<br/>go-live + descomissionar legado]

    classDef c fill:#eef2fb,stroke:#3b5b92,color:#1a2c4e;
    class F0,F1,F2,F3,F4,F5,F6,F7 c;
```

### 11.2 Mapeamento de dados legado → novo

| Legado | Novo | Regra de migração |
|--------|------|-------------------|
| `users` (5 bases) | `users` | deduplicar por e-mail; unificar papéis |
| `subscriptions` (prof/est/fases) | `subscriptions` (+`students`, `school_id`) | mesclar por CPF+edição; separar dados do aluno |
| `fonogramas` (todas as bases) | `fonogramas` | chave = subscription+nome+edição; consolidar status |
| `authors`/`arrangers`/`musicians`/`soloists`/`main_interprets` | `participants` | `role` conforme origem; normalizar `id_*`→FKs |
| `recording_/mixing_/mastering_technicals` + `technicals` | `participants` (role tech_*) + `technicians` | perfil técnico em `technicians`, papel no fonograma em `participants` |
| `reviews` (lyrics/quality/music/arrangement/interpreter) | `reviews` + `review_scores` | uma linha por critério em `review_scores`; `phase` conforme base |
| `review_finalists` | `reviews` (phase=2) + `review_scores` | idem |
| `finalists` | `finalists` | acrescentar `song_category`/`rank` |
| `escolas` | `schools` | preservar `codigo`/`codigo_inep`; recriar diretor em `school_director_users` |
| `votes`/`votes_pending`/`sms_templates` | `popular_votes`/`popular_votes_pending`/`sms_templates` | adotar padrão do painel profissional (com SMS) |
| `fonogram_observation` | `fonogram_observations` | direto |
| `accesses`, `activity_log`, `black_list_mail_domain` | idem | direto |

### 11.3 Riscos e mitigação

| Risco | Mitigação |
|-------|-----------|
| Duplicidade de registros entre bases | scripts de dedupe por CPF/e-mail + relatório de conflitos revisado manualmente |
| Perda de arquivos (media) na troca para S3 | migração verificada por checksum; período de dupla escrita |
| Regressão de regras de nota | testes automatizados reproduzindo somatórios do legado por categoria/fase |
| Janela de virada durante edição ativa | migrar entre edições (fora de período de inscrição/avaliação) |

---

## 12. Apêndices

### 12.1 Papéis e permissões (matriz resumida)

| Papel | Inscrição | Fase 2/Docs | Jurídico | Avaliar F1 | Reavaliar F2 | Visão coord. | Parametrizar | Escolas | CMS | Relatórios |
|-------|:--------:|:-----------:|:--------:|:----------:|:------------:|:------------:|:------------:|:-------:|:---:|:----------:|
| Gestor (admin) | ✔ | ✔ | ✔ | — | — | ✔ | ✔ | ✔ | ✔ | ✔ |
| Proponente | ✔ | ✔ | — | — | — | — | — | — | — | — |
| Diretor de escola | ✔ | ✔ | — | — | — | — | — | próprio | — | — |
| Jurídico (legal) | — | — | ✔ | — | — | — | — | — | — | ✔ |
| Jurado (judge) | — | — | — | ✔ | ✔ | — | — | — | — | — |
| Coordenador | — | — | — | ✔ | ✔ | ✔ | — | — | — | ✔ |
| Editor Rádio (cms_editor) | — | — | — | — | — | — | — | — | ✔ | — |

### 12.2 Regras de negócio-chave (rastreabilidade)

| RN | Regra | Origem |
|----|-------|--------|
| RN-01 | Nº de fonogramas por proponente é parametrizável (já foi 2, hoje 1) | requisito do cliente → `edition_settings.max_fonogramas_por_usuario` |
| RN-02 | Fase 1: fonograma + intérprete/compositor principal | legado `fonogramas` + requisito |
| RN-03 | Estudantil informa dados da escola e do aluno | legado estudantil (`escolas`, `director_*`) + `students` |
| RN-04 | Fase 2 exige ≥1 componente por categoria (pode ser o próprio) | requisito → `participants` agrupado por `role` |
| RN-05 | Jurídico valida dados + PDFs antes da classificação | requisito → `legal_reviews` |
| RN-06 | Classificam-se 50 finalistas por categoria | legado + `edition_settings.finalistas_por_categoria` |
| RN-07 | Fase 2 de avaliação exibe a nota anterior ao jurado | requisito → `reviews.phase` + `/reviews/{f}/previous` |
| RN-08 | 5 jurados profissionais + 5 estudantis; 1 coordenador por categoria | requisito → `judge_panels` + `judge_panel_members.is_coordinator` |
| RN-09 | Canção pontua letra+qualidade+música+arranjo+interpretação; instrumental sem letra | código legado `ReviewController` → `evaluation_criteria` |
| RN-10 | Votação popular sobre as 50 finalistas com verificação | legado profissional (SMS) → `popular_votes*` |
| RN-11 | Hotsite gerenciável pela equipe da Rádio | requisito → módulo CMS |

### 12.3 Stack-alvo (resumo)

- **Backend:** PHP 8.3, Laravel 12, Sanctum, Spatie Permission v6, Spatie MediaLibrary v11, Horizon.
- **Frontend:** Vue 3 (Composition API), Pinia, Vue Router, Vite, TypeScript.
- **Hotsite:** SSR/SSG (Inertia+SSR ou Nuxt) para SEO.
- **Dados:** MySQL 8 (InnoDB, utf8mb4), Redis 7, Object Storage S3.
- **Qualidade:** PHPUnit/Pest, PHPStan, Laravel Pint, Vitest, CI/CD.

### 12.4 Artefatos entregues com esta documentação

| Arquivo | Conteúdo |
|---------|----------|
| `Documentacao_Festival_Educadora_FM.md` | Este documento (especificação + todos os diagramas) |
| `novo_modelo_de_dados.sql` | DDL completo da base única (41 tabelas, MySQL 8) |

### 12.5 Observações finais

- A stack real do legado é **Laravel 7 / PHP 7.2 / Vue 2.6** (e não Laravel 8): recomenda-se **reescrita incremental modular** em vez de upgrade in-place.
- O maior ganho da unificação é eliminar a replicação de `users`/`subscriptions`/`fonogramas` entre 5 bases e mover regras fixas (limites e fórmula de nota) para dados parametrizáveis.
- Antes do go-live, executar a migração fora de um período ativo de inscrição/avaliação (idealmente entre edições).
