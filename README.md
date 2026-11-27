# Opervia — plataforma operacional para assistências técnicas

> SaaS multi-tenant e modular que organiza a operação de assistências técnicas de eletrodomésticos: do pedido do cliente até a entrega do aparelho consertado, com estoque, financeiro e acompanhamento online.
> **Em produção** com o primeiro cliente, a **Abralux Refrigeração** (Campo Grande-MS).

🇺🇸 [Read in English](README.en.md)

![Visão geral do painel](telas/inicio.png)

## O problema

Assistências técnicas pequenas controlam ordens de serviço em papel, WhatsApp e planilhas. O resultado são visitas esquecidas, orçamentos sem resposta, peças sem controle e nenhuma visão de quanto cada serviço realmente deu de lucro.

## A solução

Uma plataforma focada na **operação**, não só no cadastro comercial. Cada empresa contrata apenas os módulos que precisa, ligados por *feature flags* por empresa.

| Módulo | O que faz |
|---|---|
| **Ordens de serviço** | Fluxo de 8 etapas (recebida → diagnóstico → orçamento → conserto → entrega), validado no banco; histórico de quem fez o quê; garantia |
| **Agenda e App do técnico** | Visitas por técnico e por dia, endereço com mapa, registro técnico (código de erro, causa, solução) |
| **CRM** | Pipeline de pedidos (o site da empresa envia direto para o painel) e cadastro de clientes |
| **Estoque** | Peças, fornecedores, entradas e saídas, baixa automática ao usar a peça numa OS, alerta de reposição |
| **Financeiro** | Receitas e despesas; a receita da OS é lançada sozinha na entrega |
| **Portal do cliente** | O cliente final acompanha a OS pelo número e telefone, sem login |
| **Equipe e notificações** | 4 papéis (dono, atendente, técnico, financeiro), cada um vê só o que precisa; avisos push |
| **Relatórios** | Equipamentos mais problemáticos, peças mais usadas, produtividade por técnico, regiões mais lucrativas |
| **Usabilidade** | Busca única (nome, telefone, rua ou nº da OS) e painel simplificado por usuário para quem tem pouca familiaridade com tecnologia |

<table>
<tr>
<td width="62%"><img src="telas/os-detalhe.png" alt="Ordem de serviço"></td>
<td width="19%"><img src="telas/tecnico-celular.png" alt="App do técnico no celular"></td>
<td width="19%"><img src="telas/busca-celular.png" alt="Busca única no celular"></td>
</tr>
<tr><td>Ordem de serviço: andamento, agenda, registro técnico, peças e histórico</td><td>App do técnico</td><td>Busca única</td></tr>
</table>

## Arquitetura

```mermaid
flowchart LR
  subgraph Interfaces
    SITE["Site da empresa<br/>(apps/site)"]
    PAINEL["Painel da equipe<br/>(apps/web)"]
    PORTAL["Portal do cliente final"]
  end
  SITE -->|pedido de orçamento| PAINEL
  PAINEL --> CORE["packages/core<br/>regras de negócio puras"]
  PAINEL --> PORTS["packages/integrations<br/>ports: WhatsApp, IA, mapas"]
  CORE --> DATA["packages/data<br/>repositórios"]
  DATA -->|"DATA_DRIVER=mock"| MOCK["Adaptador em memória<br/>desenvolvimento e testes"]
  DATA -->|"DATA_DRIVER=supabase"| DB[("Supabase Postgres<br/>RLS + funções SQL")]
  DB --- EDGE["Edge Functions<br/>acesso da equipe, push"]
```

Decisões que guiam o projeto:

- **Regras de negócio num núcleo puro em TypeScript, espelhadas no banco.** A mesma regra (ex.: "não conclui a OS sem registrar a solução") vale no painel e nas funções SQL. O banco recusa mesmo que alguém tente pela API.
- **Multi-tenant de verdade.** O isolamento entre empresas é garantido por *Row Level Security* no Postgres, não só pela tela. Fuso horário, cidade padrão e módulos são configurados por empresa.
- **Camada de dados desacoplada.** Um adaptador em memória para desenvolvimento e testes e outro do Supabase para produção, trocados por variável de ambiente. As telas não sabem qual está em uso.
- **Integrações "prontas para receber".** WhatsApp, IA e Google Maps existem como interfaces (*ports*) com implementação simulada; ligar um fornecedor real é trocar um adaptador.

## Qualidade e segurança

- **448 testes automatizados:**
  - 53 de regras de negócio;
  - 25 da camada de dados;
  - **205 de permissões**, que rodam as migrations num Postgres em memória (PGlite) e conferem a matriz de acesso de cada papel;
  - 165 de ponta a ponta;
  - mais uma varredura automática de todas as páginas para cada papel.
- **No banco:** RLS em todas as tabelas, funções privilegiadas controladas, permissões por papel conferidas no banco.
- **No painel:** cabeçalhos de segurança (CSP) e limite de requisições nas rotas públicas.
- **Operação:** autenticação em dois fatores nas contas de infraestrutura, backup semanal automatizado com verificação de restauração, auditoria de segurança documentada.

## IA aplicada (em desenvolvimento)

Antes de construir um **assistente por voz** para a equipe (a pessoa fala e o sistema cadastra cliente, abre OS ou agenda visita), montei uma avaliação com áudios e notas fiscais reais, comparando provedores em acerto, tempo e custo:

| Tarefa | Escolha | Resultado medido |
|---|---|---|
| Áudio → ações no sistema | Whisper turbo (transcrição) + Claude Haiku (interpretação, saída em JSON estruturado) | 13 de 14 cenários corretos · ~4 s · ~US$ 2 a cada 3.000 áudios |
| Foto da nota fiscal → itens no estoque | Claude Sonnet (leitura de imagem) | 9 de 9 notas corretas, conferidas contra as fotos |

Nenhum dado é gravado sem a confirmação de uma pessoa, e conflitos de agenda e validação de telefone são feitos por regra no sistema, não pela IA.

## Tecnologias

Next.js 15 (App Router, Server Actions) · React 19 · TypeScript · Tailwind CSS · Zod · Turborepo + pnpm · Supabase (Postgres, Auth, RLS, Edge Functions, Storage) · Vercel · Upstash · PGlite · Node test runner

## Mais telas

| | |
|---|---|
| ![Lista de ordens de serviço](telas/os-lista.png) | ![CRM](telas/crm.png) |
| Ordens de serviço com filtro por etapa | Pipeline de pedidos (CRM) |
| ![Estoque](telas/estoque.png) | ![Relatórios](telas/relatorios.png) |
| Estoque com alerta de reposição | Relatórios de decisão |

*Telas do modo de demonstração, com dados fictícios.*

## Como foi desenvolvido

Projeto conduzido por mim, do levantamento com o cliente à operação em produção, com **desenvolvimento assistido por IA** (Claude Code como par de programação). Fiquei responsável por:

- produto e levantamento com o cliente;
- todas as decisões de negócio e a priorização a partir do feedback de quem usa;
- validação das telas com os usuários reais;
- implantação, banco de produção, backups e segurança das contas.

Site do primeiro cliente, que alimenta o CRM: [abralux-site.vercel.app](https://abralux-site.vercel.app)

## Código-fonte

O Opervia é um produto comercial, por isso o código fica em repositório privado. **Para avaliação técnica em processos seletivos, libero acesso de leitura mediante pedido.** Contato: lucas.gimenes200803@gmail.com 

---

© 2026 Lucas Oliveira Gimenes. Todos os direitos reservados. Veja [LICENSE](LICENSE).
