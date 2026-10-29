Welcome to the Alpha-key-Mobile-Accessories-shop wiki!
create table if not exists public.products (
  id text primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  sku text,
  cost_price numeric(12,2) default 0,
  sell_price numeric(12,2) default 0,
  stock_qty integer default 0,
  created_at timestamptz default now()
);

create table if not exists public.sales (
  id text primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  product_id text,
  product_name text not null,
  qty integer not null,
  unit_price numeric(12,2) default 0,
  unit_cost numeric(12,2) default 0,
  total numeric(12,2) default 0,
  profit numeric(12,2) default 0,
  payment_method text default 'Cash',
  created_at timestamptz default now()
);