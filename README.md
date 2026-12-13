# MOD Apparel

Base completa de frontend para a loja digital MOD Apparel, construída com Vite, JavaScript, CSS e Supabase.

## O que inclui

- Homepage e navegação responsiva.
- Catálogo de designs com pesquisa e filtros.
- Janela de detalhes do produto e descrição do Tech Pack.
- Registo e login Supabase (quando configurado).
- Área de conta e histórico de compras (quando configurado).
- Painel administrativo básico para criar produtos e alterar disponibilidade (quando configurado e o utilizador tem role `admin`).
- Espaços neutros para imagens: não foram incluídas fotografias nem ilustrações de produtos.
- Estrutura SQL com Row Level Security.

## 1. Instalar e iniciar

Requer Node.js 22.12.0 ou superior compatível com a versão instalada do Vite.

```bash
npm install
npm run dev
```

Abrir o endereço que o Vite mostrar, normalmente `http://localhost:5173/`.

## 2. Configurar Supabase

1. Criar um projeto no Supabase.
2. Abrir o SQL Editor e executar `supabase/schema.sql`.
3. Copiar `.env.example` para um ficheiro chamado `.env` na raiz do projeto.
4. Preencher `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` com os valores do teu projeto Supabase.
5. Reiniciar o servidor Vite depois de criar ou alterar `.env`.

A chave anon/public pode estar no frontend quando a RLS está corretamente configurada. Nunca colocar `service_role`, segredos de pagamento ou outras chaves privadas em variáveis `VITE_` nem no código do navegador.

## 3. Criar o primeiro administrador

Por segurança, os novos registos criam sempre perfis com `role = 'customer'`.

Depois de criares a tua conta pela página, abre o SQL Editor do Supabase e executa, substituindo o email:

```sql
update public.profiles
set role = 'admin'
where id = (
  select id from auth.users where email = 'O-TEU-EMAIL'
);
```

Só promover a administrador uma conta que controlas.

## 4. Pagamentos e entrega digital — ainda não ativados

A interface não simula pagamentos nem marca compras como pagas. Para lançar vendas reais ainda é necessário:

- Escolher e contratar um fornecedor de pagamentos que aceite comerciantes em Cabo Verde e confirmar as condições diretamente com o fornecedor.
- Criar uma Supabase Edge Function ou backend seguro que crie a sessão de pagamento.
- Validar notificações/webhooks assinados pelo fornecedor.
- Só depois da confirmação do pagamento, registar a compra como `paid` e disponibilizar um URL assinado para o Tech Pack no bucket privado.
- Implementar reservas temporárias/concorrência para impedir que duas pessoas paguem o mesmo design ao mesmo tempo.

Nunca confiar num resultado de pagamento enviado pelo browser. O estado `paid` só deve ser definido pelo servidor após validação junto do fornecedor.

## 5. Observações sobre exclusividade

O schema impede mais do que uma compra com estado `paid` para o mesmo produto. Para uma loja de produção, o processo de checkout também deve reservar temporariamente o produto com uma transação no servidor e libertar a reserva caso o pagamento expire ou falhe. Esse processo depende da integração com o fornecedor escolhido e não está ativado nesta base.

## 6. Modo de demonstração

Sem ficheiro `.env`, o catálogo usa quatro produtos de exemplo em memória. Registo, login, administração, compras e persistência não funcionam no modo de demonstração. Os exemplos não são produtos reais e não podem ser comprados.
