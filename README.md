# Meu Caixa — Arquitetura de Mini-ERP & Controle Financeiro Serverless (Showcase)

![Arquitetura](https://img.shields.io/badge/Arquitetura-Serverless%20%7C%20Multi--Tenant-0EA5E9?style=flat-square)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages%20%7C%20Functions%20%7C%20D1%20%7C%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![IA Local](https://img.shields.io/badge/IA%20Local-Ollama%20%2B%20Conector%20Python-1E293B?style=flat-square&logo=python&logoColor=white)
![PWA](https://img.shields.io/badge/App-PWA%20(Desktop%20%26%20Mobile)-22C55E?style=flat-square)
![Codigo](https://img.shields.io/badge/C%C3%B3digo--Fonte-Privado%20(Vitrine)-64748B?style=flat-square)

> **Nota:** Este repositório é uma **vitrine pública de arquitetura, escopo funcional e decisões técnicas** do sistema **Meu Caixa** (atualmente na versão `v1.48+`). O código-fonte completo permanece em repositório privado por se tratar de um produto autoral/comercial em evolução.

---

## Visão Geral do Produto

O **Meu Caixa** nasceu para substituir planilhas complexas por um sistema web moderno (PWA instalável no celular e otimizado para monitores ultrawide), unindo **gestão financeira, operação de serviços (pequeno negócio), módulo fiscal brasileiro e assistente de IA local**.

### Principais Módulos Implementados
- **Financeiro Completo:** contas a pagar/receber, contas fixas, transferências, cartões de crédito (faturas virtuais, limites e pagamentos antecipados/parciais), importação de extratos bancários, limites de gastos e relatórios (PDF e Excel).
- **Gestão de Serviços (Mini-ERP):** clientes, fornecedores, catálogo de produtos/serviços, orçamentos, ordens de serviço (OS), garantias, formas de pagamento com taxas de maquininha e controle de compras.
- **Módulo Fiscal Brasileiro:** consulta automática de **CNPJ** (BrasilAPI), leitura e validação de **XML de NF-e / NFC-e (DANFE)** e consulta de notas pela chave/QR Code.
- **Patrimônio, Veículos & Energia:** acompanhamento de carteira de investimentos, metas/simuladores, controle de abastecimento/documentação/FIPE de veículos e monitoramento de consumo de energia por aparelho.
- **Administração Multi-Tenant:** suporte a múltiplas contas de clientes com bases isoladas, controle de acesso por perfil (RBAC), lixeira, histórico de alterações (auditoria), backups e privacidade (LGPD).

---

## Arquitetura Técnica (Serverless + IA Híbrida Local)

```mermaid
flowchart TB
    User["Usuário (Desktop Ultrawide / Mobile PWA)"]

    subgraph CF["Cloudflare (Camada Cloud Serverless)"]
        Pages["Cloudflare Pages<br/>Frontend Web / PWA"]
        Func["Cloudflare Pages Functions<br/>API REST + Autenticação + Regras"]
        D1[("Cloudflare D1<br/>Banco SQL Multi-Tenant")]
        R2[("Cloudflare R2<br/>Armazenamento de Anexos PDF/Fotos")]
    end

    subgraph Local["Ambiente Local do Usuário (Privacy-First AI)"]
        Py["Conector Local em Python<br/>localhost:8000 (CORS + Chave)"]
        Ollama["Ollama (LLM Local)<br/>Análises e Assistente Financeiro"]
    end

    subgraph Deploy["Fluxo de Deploy & Homologação"]
        GitT["Branch teste<br/>Preview + D1/R2 de Teste"] --> GitM["Branch main<br/>Produção (Deploy Automático)"]
    end

    User -->|HTTPS| Pages
    Pages -->|REST JSON| Func
    Func --> D1
    Func --> R2
    Pages -.->|"Somente no PC local<br/>(dados nunca vão p/ IA na nuvem)"| Py
    Py --> Ollama
```

---

## Decisões de Engenharia, Segurança e Governança

1. **Separação de Ambientes (Homologação vs. Produção):**
   - Toda alteração passa primeiro pelo branch **`teste`** (ambiente *Preview* com banco D1 e bucket R2 completamente isolados e faixa visual de *MODO TESTE*). Somente após validação funcional o merge é feito na **`main`** com deploy automático.
2. **Segurança e Controle de Acesso:**
   - Autenticação obrigatória com hash de senha **`PBKDF2-SHA256`**.
   - Sessão protegida por cookies **`HttpOnly` + `Secure`**.
   - Proteção contra força bruta (bloqueio temporário após 5 tentativas incorretas).
   - Controle de acesso por perfis (**RBAC** + Super Administrador) e isolamento de dados por cliente (**Multi-Tenant**).
3. **Resiliência e Backups:**
   - Backups automáticos na nuvem (**D1 Time Travel** com retenção de 30 dias) + exportação/restauração sob demanda em `.json` e `.zip` de anexos.
   - Limite de segurança de armazenamento (`CAP_MB`) para controle de cotas no R2.
   - Proteção rigorosa via `.gitignore` para que bancos `.db`, backups e dados sensíveis nunca sejam versionados.
4. **Arquitetura de IA (*Trade-off* Privacidade × Escala):**
   - **Modelo atual (Privacy-First / Custo Zero):** IA rodando localmente via **Ollama** conectado por um micro-servidor Python com validação estrita de origem (`CORS`) e chave de acesso, garantindo que dados financeiros pessoais nunca saiam do computador.
   - **Evolução planejada para escala SaaS (Mobile/Multi-usuário):** substituição opcional do conector local por chamadas de API de IA no backend serverless (ex.: Gemini API / Cloudflare Workers AI) com controle de cota por plano e anonimização de dados sensíveis.

---

## Stack & Tecnologias Utilizadas
- **Cloud & Infraestrutura:** Cloudflare Pages, Cloudflare Pages Functions, Cloudflare D1 (SQL), Cloudflare R2 (Object Storage), Wrangler CLI.
- **Frontend & PWA:** HTML5, CSS3 (design system multi-tema com variáveis CSS), JavaScript, Chart.js, jsPDF, SheetJS (XLSX), Service Worker.
- **Automação, Integração & IA:** Python (servidor local/conector e scripts de sincronização/backup), Ollama (LLM local), APIs públicas (BrasilAPI, FIPE, SEFAZ/XML), Git & GitHub.

---

## Capturas de Tela (Ambiente de Demonstração)
> *(Espaço reservado para prints das telas principais com dados fictícios — Dashboard, Módulo Financeiro, Módulo Fiscal e Painel Administrativo.)*

---

## Autor
**Vitor Lopes** — Analista de Suporte N2 & Sistemas | Infraestrutura, Redes, Linux & Windows, Automação e ERP  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vitor%20Lopes-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vitor-lopes-100/)
