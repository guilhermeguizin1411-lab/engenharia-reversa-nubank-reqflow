# Engenharia Reversa de Produto — Nubank (Saldo Limpo & Módulo Investimentos)

<p align="center">
  <a href="https://guilhermeguizin1411-lab.github.io/engenharia-reversa-nubank-reqflow/" target="_blank">
    <img src="https://img.shields.io/badge/▶_Abrir_Protótipo_Interativo-Ao_Vivo-820AD1?style=for-the-badge&logo=githubpages&logoColor=white" alt="Demo ao vivo" />
  </a>
  <img src="https://img.shields.io/badge/Trilha-13%20Semanas%20ReqFlow.br-0284C7?style=for-the-badge" alt="ReqFlow" />
  <img src="https://img.shields.io/badge/Foco-Análise%20de%20Requisitos%20%26%20PM-0F172A?style=for-the-badge" alt="PM" />
</p>

> **Estudo de caso prático e independente** desenvolvido ao longo de **13 semanas** na formação em Análise de Requisitos, Histórias de Usuário com IA e Gestão de Produtos (**ReqFlow.br**), aplicando engenharia reversa no ecossistema **Nubank** (*Conta Digital, Caixinhas e Investimentos*).
>
> 🔗 **Teste agora o protótipo navegável:** [https://guilhermeguizin1411-lab.github.io/engenharia-reversa-nubank-reqflow/](https://guilhermeguizin1411-lab.github.io/engenharia-reversa-nubank-reqflow/)

---

## O Problema Identificado no Discovery

A partir de entrevistas qualitativas, mapeamento de dores e benchmarking competitivo (*Banco Inter, C6 Bank, PicPay e BTG Pactual*), emergiram **3 dores centrais**:

1. **Ilusão Financeira de Curto Prazo ("Saldo Misturado"):** o salário cai junto com o saldo livre, induzindo gastos por impulso com dinheiro de contas fixas.
2. **Atrito nas Caixinhas ("Preguiça Operacional"):** criar e transferir manualmente para múltiplas caixinhas todos os meses gera abandono — e o resgate imediato favorece gastos impulsivos.
3. **Evasão de Investidores:** clientes adoram a simplicidade da conta digital, mas transferem recursos para corretoras concorrentes por falta de visão consolidada (Open Finance) e orientação inteligente de aportes.

---

## Arquitetura da Solução Proposta

```mermaid
flowchart LR
    PIX["Entrada de Salário (Pix/TED)"] --> ENGINE["Motor de Regras Automáticas (HU 01)"]
    ENGINE --> FIXAS["Reserva de Contas Fixas (HU 03)"]
    ENGINE --> CAIX["Caixinhas + Trava Anti-Impulso (HU 07)"]
    ENGINE --> LIMPO["Visualização de Saldo Limpo (HU 02)"]
    CAIX --> CRUD["CRUD Aportes Recorrentes (BDD)"]
    LIMPO --> IA["Camada de IA (Insights PF & PJ)"]
    IA --> INVEST["Hub de Investimentos + Open Finance"]
```

---

## Documentação Completa (13 Semanas)

| Etapa | Documento | Conteúdo |
| :--- | :--- | :--- |
| **01** | [`docs/01-discovery-stakeholders-benchmarking.md`](./docs/01-discovery-stakeholders-benchmarking.md) | Stakeholders (PF, PJ, Reguladores, Parceiros), Entrevistas, Dores, Brainwriting e Benchmarking (*Inter, C6, PicPay, BTG*) |
| **02** | [`docs/02-backlog-moscow-invest.md`](./docs/02-backlog-moscow-invest.md) | Backlog priorizado com **10 Histórias de Usuário via MoSCoW** + auditoria técnica **INVEST** item a item |
| **03** | [`docs/03-historias-usuario-bdd-crud.md`](./docs/03-historias-usuario-bdd-crud.md) | Histórias de Usuário completas com critérios de aceite em **BDD (`Dado / Quando / Então`)** e especificação **CRUD** de Aportes Recorrentes |
| **04** | [`docs/04-prd-roadmap-estrategia-ia.md`](./docs/04-prd-roadmap-estrategia-ia.md) | **PRD completo**, Personas (*Thiago, Mariana e Lucas*), **Estratégia de IA (PF e PJ)**, Roadmap **Now / Next / Later** e KPIs (`ARPU`, `AUM`, `tNPS`) |
| **05** | [`docs/05-brief-unibolso-mvp.md`](./docs/05-brief-unibolso-mvp.md) | Bônus: **Brief de Produto — UniBolso** (gestão financeira coletiva para universitários com escopo MVP CRUD) |
| **Demo** | [`index.html`](./index.html) | **Protótipo interativo navegável** (Saldo Limpo, Trava Anti-Impulso, CRUD com validação BDD/PIN e Insights de IA PF/PJ) |

---

## Métricas de Sucesso (KPIs)

| Pilar | Indicador | Meta / Objetivo |
| :--- | :--- | :--- |
| **Negócio** | Conversão de recomendações de IA | **30%** de conversão alerta → aporte |
| **Negócio** | Crescimento de **AUM** e **ARPU** | Reduzir evasão de Pix/TED para corretoras concorrentes |
| **Experiência (UX)** | Tempo de configuração da regra | **< 30 segundos** (eliminar atrito) |
| **Engenharia** | Estabilidade / Uptime | **99,99%** de disponibilidade |

---

*Projeto de estudo independente sem afiliação oficial ao Nubank.*
