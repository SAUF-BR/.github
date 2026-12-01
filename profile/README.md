<div align="center">

<img src="https://raw.githubusercontent.com/SAUF-BR/.github/main/profile/assets/banner.svg" alt="SAUF.BR: cursos, universidades, notas de corte e simulados num lugar só, a partir de dados oficiais" width="100%"/>

<br/>

**Serviço de Admissão para Universidades e Faculdades**

Plataforma de orientação acadêmica para quem vai entrar no ensino superior brasileiro.

[![Front](https://img.shields.io/badge/sauf--web--front-React%2019-61DAFB?style=flat-square&logo=react&logoColor=white)](https://github.com/SAUF-BR/sauf-web-front)
[![API](https://img.shields.io/badge/sauf--api-Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://github.com/SAUF-BR/sauf-api)
[![Scraper](https://img.shields.io/badge/sauf--scraper-Python%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/SAUF-BR/sauf-scraper)
[![Docs](https://img.shields.io/badge/sauf--docs-ADRs%20%26%20diagramas-E2B93B?style=flat-square&logo=readthedocs&logoColor=white)](https://github.com/SAUF-BR/sauf-docs)

</div>

---

## 🎯 O problema

Escolher um curso exige abrir dezenas de abas. A informação está espalhada entre o site de cada universidade, o **Censo da Educação Superior (INEP)**, o **IGC** e o **Sisu (MEC)**, e essas fontes nem sempre concordam entre si. Foram **4,81 milhões** de inscritos no Enem 2025, escolhendo entre **45.772 cursos** de **2.561 instituições** (Censo 2024).

## 💡 A solução

O **SAUF.BR** junta tudo isso numa visão só por curso, **sempre com a fonte e o ano** de cada dado. O foco são as **universidades públicas**.

<table>
  <tr>
    <td align="center" width="33%">
      <h3>🧭 Visitante</h3>
      <sub>sem login</sub><br/><br/>
      <div align="left">
        → Busca por cursos<br/>
        → Busca por universidades<br/>
        → Teste vocacional<br/>
        → Calendário<br/>
        → Lista de favoritos<br/>
      </div>
    </td>
    <td align="center" width="33%">
      <h3>👤 Logado</h3>
      <sub>conta gratuita</sub><br/><br/>
      <div align="left">
        → Busca por cursos<br/>
        → Busca por universidades<br/>
        → Teste vocacional<br/>
        → Calendário<br/>
        → Lista de favoritos<br/>
        ★ Simulados do ENEM<br/>
      </div>
    </td>
    <td align="center" width="33%">
      <h3>⭐ Assinante</h3>
      <sub>Basic · Plus · Premium</sub><br/><br/>
      <div align="left">
        → Busca por cursos<br/>
        → Busca por universidades<br/>
        → Teste vocacional<br/>
        → Calendário<br/>
        → Lista de favoritos<br/>
        → Simulados do ENEM<br/>
        ★ Ranking de usuários<br/>
        ★ Cronômetro de estudo<br/>
        ★ Meu acompanhamento
    </div>
    </td>
  </tr>
</table>

> [!NOTE]
> **Regra de ouro dos dados:** quando as fontes discordam, vale o **site da universidade**, que é o mais atualizado. O Censo só completa o que o site não mostra (vagas, área, gratuidade).

---

## 🏗️ Como os repositórios se conectam

```mermaid
flowchart LR
    estudante(["👩‍🎓 Estudante<br/><sub>navegador</sub>"])

    subgraph fontes["🌐 Fontes oficiais"]
        direction TB
        sites["🏛️ Sites das<br/>universidades"]
        censo["📊 Censo<br/>INEP"]
        igc["🏅 IGC<br/>MEC"]
        sisu["🎯 Sisu<br/>MEC"]
    end

    subgraph sauf["SAUF.BR"]
        direction LR
        front["⚛️ <b>sauf-web-front</b><br/>React 19 · Vite · SPA"]
        api["☕ <b>sauf-api</b><br/>Java 21 · Spring Boot 4"]
        scraper["🐍 <b>sauf-scraper</b><br/>Python 3.12 · CLI"]
        db[("🐘 <b>PostgreSQL 17</b><br/>Docker · Supabase")]
    end

    estudante -- "HTTPS" --> front
    front -- "REST /api/v1 · JSON<br/>axios + React Query" --> api
    api -- "JPA / JDBC<br/>migrations Flyway" --> db
    scraper -- "POST /api/v1/ingestao/**<br/>header X-Api-Key" --> api
    sites -- "HTML<br/>coleta educada" --> scraper
    censo -- "microdados CSV" --> scraper
    igc -- "planilha .xlsx" --> scraper
    sisu -- "planilha .xlsx" --> scraper

    classDef frontCls fill:#E3F7FD,stroke:#0EA5C6,stroke-width:2px,color:#0B3B47
    classDef apiCls fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B3A1E
    classDef scraperCls fill:#E8EEF8,stroke:#3776AB,stroke-width:2px,color:#16324F
    classDef dbCls fill:#E4EBEC,stroke:#204B57,stroke-width:2px,color:#204B57
    classDef fonteCls fill:#FBF0D2,stroke:#C9A227,stroke-width:1.5px,color:#5C4708
    classDef userCls fill:#F5F1E8,stroke:#1F5E4B,stroke-width:2px,color:#143B30

    class front frontCls
    class api apiCls
    class scraper scraperCls
    class db dbCls
    class sites,censo,igc,sisu fonteCls
    class estudante userCls
    style sauf fill:#F5F1E8,stroke:#1F5E4B,stroke-width:2px,color:#143B30
    style fontes fill:#FFFBEF,stroke:#C9A227,stroke-dasharray:4 3,color:#5C4708
```

| Conexão | Como funciona |
|---|---|
| **Front ➜ API** | O front é uma SPA que só fala com a API, por REST em `/api/v1`. O axios centraliza as chamadas e o React Query guarda o cache. Erro, paginação e datas seguem um contrato único para o sistema todo. |
| **API ➜ Banco** | A API é a **única porta de entrada do banco**. O schema é versionado com Flyway. Cada pessoa usa um Postgres local em Docker, e o Supabase recebe só o que está na `main`. |
| **Scraper ➜ API** | O scraper envia **um lote por instituição**, autenticado com `X-Api-Key`. A API faz o upsert idempotente pela chave natural e decide o que gravar. O scraper nunca toca no banco. |
| **Fontes ➜ Scraper** | Os sites das universidades são lidos com respeito ao `robots.txt`, com User-Agent próprio e 2 s de intervalo entre as páginas. Censo, IGC e Sisu entram por arquivo oficial baixado à mão, porque o gov.br bloqueia robôs. |

### 🔄 Como o banco é populado

```mermaid
sequenceDiagram
    autonumber
    participant S as 🐍 sauf-scraper
    participant A as ☕ sauf-api
    participant D as 🐘 PostgreSQL

    S->>A: POST /ingestao/censo (instituições + cursos do Censo)
    A->>D: upsert instituicao, curso genérico, censo_curso
    S->>A: POST /ingestao/lotes (um lote por universidade)
    A->>D: upsert oferta_curso pela chave natural
    Note over A,D: o site manda, o Censo completa<br/>(vagas, área, gratuidade)
    S->>A: POST /ingestao/igc (nota MEC)
    A->>D: indicador_ies por ano
    S->>A: POST /ingestao/sisu (notas de corte)
    A->>D: nota_corte_sisu por curso, turno e ano
    A-->>S: { criados, atualizados, inalterados, inativados, rejeitados }
```

---

## 🧰 Stack

<table>
  <tr>
    <th width="25%">⚛️ Frontend</th>
    <th width="25%">☕ Backend</th>
    <th width="25%">🐍 Scraper</th>
    <th width="25%">🗄️ Dados e infra</th>
  </tr>
  <tr valign="top">
    <td>
      <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/><br/>
      <img src="https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Sass_Modules-CC6699?style=for-the-badge&logo=sass&logoColor=white"/>
    </td>
    <td>
      <img src="https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black"/><br/>
      <img src="https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white"/>
    </td>
    <td>
      <img src="https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Requests-2B5B84?style=for-the-badge&logo=python&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=python&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black"/>
    </td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL_17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"/><br/>
      <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white"/>
    </td>
  </tr>
</table>

> [!TIP]
> Cada escolha de tecnologia está registrada numa **ADR** (Architecture Decision Record) no [sauf-docs](https://github.com/SAUF-BR/sauf-docs/tree/main/ADRs), com as opções avaliadas e o porquê. Next.js, Tailwind, styled-components e Lombok foram avaliados e rejeitados.

---

## 📦 Repositórios

| | Repositório | O que faz |
|:---:|---|---|
| ⚛️ | [**sauf-web-front**](https://github.com/SAUF-BR/sauf-web-front) | Aplicação web usada pelo estudante: busca de cursos e universidades, perfil, assinatura e simulados. Organizada por feature, com guards de rota para login e assinatura. |
| ☕ | [**sauf-api**](https://github.com/SAUF-BR/sauf-api) | API REST com as regras de negócio. Serve o catálogo, as universidades, a nota MEC, os cortes do Sisu e as assinaturas, e recebe os lotes do scraper. Documentada no Swagger. |
| 🐍 | [**sauf-scraper**](https://github.com/SAUF-BR/sauf-scraper) | Coletor de dados com um spider por universidade, mais importadores de arquivo para o Censo, o IGC e o Sisu. Tem `--dry-run` para gerar o JSON sem enviar nada. |
| 📚 | [**sauf-docs**](https://github.com/SAUF-BR/sauf-docs) | ADRs, System Design, estudo de mercado, diagramas UML e de atividades, e o passo a passo para rodar o projeto. |

## 🛡️ Princípios

- 🔐 **Segredos só em variáveis de ambiente.** Nenhuma chave vai para o Git.
- 🧾 **Todo dado oficial com fonte e ano.** O usuário sabe de onde veio cada número.
- 🤖 **Coleta educada.** O scraper respeita o `robots.txt`, se identifica e nunca contorna bloqueios.
- 🙈 **LGPD desde a coleta.** O scraper não guarda nomes, e-mails ou depoimentos das páginas.
- 🧱 **O banco é versionado por migrations.** O schema nunca é alterado à mão.

---

<div align="center">

### 👥 Equipe

**Antonio Ferreira** · **Carlos Favarão** · **Gabrielle Morente** · **Heloísa Scarante** · **Karen Tanaka** · **Leonardo Souza**

<sub>Engenharia de Software · ESOFT-N-A · 8º semestre · 2026</sub>

</div>
