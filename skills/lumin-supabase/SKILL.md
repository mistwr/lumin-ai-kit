---
name: lumin-supabase
description: Padrões Supabase para produtos LUMIN — multi-empresa com RLS, migrações, auth, roles (super-admin, admin, vendedor), Edge Functions. Usar ao criar tabelas, políticas, queries ou rever segurança de dados.
metadata:
  origin: LUMIN AI
---

# LUMIN AI — Supabase

## Multi-empresa (obrigatório em SaaS)

```sql
create table public.companies (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  created_at timestamptz default now()
);

create table public.profiles (
  id uuid primary key references auth.users on delete cascade,
  company_id uuid references public.companies not null,
  role text not null check (role in ('super_admin','admin','supervisor','vendedor')),
  full_name text
);

create or replace function public.my_company() returns uuid
language sql stable security definer set search_path = public as
$$ select company_id from public.profiles where id = auth.uid() $$;

create or replace function public.my_role() returns text
language sql stable security definer set search_path = public as
$$ select role from public.profiles where id = auth.uid() $$;
```

Cada tabela de negócio tem `company_id uuid not null` e:

```sql
alter table public.leads enable row level security;
create policy "leads da minha empresa" on public.leads
  for all using (company_id = public.my_company() or public.my_role() = 'super_admin')
  with check (company_id = public.my_company() or public.my_role() = 'super_admin');
```

## Checklist

- [ ] RLS ativo em **todas** as tabelas `public` (`select relname from pg_class where relrowsecurity = false and relnamespace = 'public'::regnamespace and relkind = 'r';` deve vir vazio)
- [ ] `service_role` só em Edge Functions / servidor, nunca no cliente
- [ ] Índice em `company_id` e nas FKs usadas em filtros
- [ ] Alterações de schema sempre por migração em `supabase/migrations/AAAAMMDDHHMMSS_nome.sql`
- [ ] Dados pessoais (NIF, telefone, morada de clientes) → RGPD: acesso mínimo, sem logs em claro
- [ ] Correr os Advisors do Supabase (security + performance) depois de cada migração

## Roles LUMIN

`super_admin` (dono da plataforma) → `admin` (dono da empresa cliente) → `supervisor` (chefe de equipa) → `vendedor`.
