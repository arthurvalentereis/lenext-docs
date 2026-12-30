---
title: Identity and Access
context: identity-and-access
database: identity
tags: [domain, bounded-context]
last_reviewed: 2026-12-30
---

# Bounded Context: Identity and Access

## Responsabilidade

Autenticação, autorização, empresas (UserGroup), funcionários e roles.

## Agregados

| Agregado | Raiz | Invariantes |
|----------|------|-------------|
| User | User | E-mail único, senha hash |
| Company | UserCompany | Vinculada a UserGroup |
| Employee | Employee | Pertence a uma empresa; no máximo um responsável direto, sem ciclos |

## Hierarquia de funcionários (organograma)

Cada funcionário guarda só o seu **responsável** direto (`employee.manager_employee_id`, opcional). Os **liderados** são quem aponta para ele, então não existe uma segunda lista para manter igual. O organograma é montado só com esses vínculos.

| Regra | Comportamento |
|-------|---------------|
| Quantidade | No máximo um responsável; um responsável pode ter vários liderados |
| Quem pode ser vinculado | Funcionários ativos da mesma organização (`UserGroup`) e da mesma empresa |
| Ciclo | Ninguém é responsável por si mesmo nem por quem está acima dele |
| Remoção | Os liderados de quem é removido ficam sem responsável |
| Nível do cargo | Responsável com cargo de nível mais baixo gera só um aviso na tela, porque o nível é opcional |
| Histórico | A troca de responsável é registrada no histórico do funcionário afetado |

A API valida tudo antes de gravar. No cadastro e na edição, os vínculos vão no bloco opcional `hierarchy`:

- bloco ausente: os vínculos atuais não mudam;
- `managerEmployeeId` nulo: o funcionário fica sem responsável;
- `subordinateIds`: lista completa; quem sair dela fica sem responsável. Nulo mantém os liderados atuais.

Vínculo entre empresas do mesmo grupo não é permitido nesta versão.

```mermaid
flowchart TD
    A[Diretora] --> B[Coordenador]
    A --> C[Coordenadora]
    B --> D[Vendedora]
    B --> E[Vendedor]
```

## DbContext

- `IdentityDbContext` — database `identity`
- Relacionados: `IdentityCreditProviderDbContext`, `IdentityDebtCollectionAgencyDbContext`, `IdentityUserErpProviderDbContext`

## Casos de uso

- Login JWT
- Gestão de empresas e funcionários
- Vínculo de responsável e liderados, e organograma da empresa
- Roles e permissões por módulo

## Serviços

- [[Letmesee]] — AuthController, AccountController, ManagerController, UserCompanyController (funcionários)
- [[LMS Web]] — tela Minha Organização > Funcionários e beneficiários

## Relacionado

- [[Glossário Lenext]] — UserGroup
- Segurança: [docs/security/](../security/Security Index.md)
