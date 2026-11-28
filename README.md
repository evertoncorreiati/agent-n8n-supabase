# Agent n8n + Supabase (controle de produtos e estoque)

Atividade Individual: Agent n8n e banco de dados.

Agente de IA no n8n que conversa pelo chat e gerencia a tabela `produtos` no Supabase (consultar, cadastrar, atualizar e excluir), incluindo a quantidade em estoque.

## Arquivos

- `agent-supabase-estoque.json`: workflow exportado do n8n
- `supabase.sql`: criação da tabela `produtos` com a coluna `estoque (int4)` e dados de teste

## Estrutura do fluxo

O nó **When chat message received** (chat público) envia a mensagem para o **AI Agent**, que usa o **OpenAI Chat Model** (gpt-4o-mini), a **Simple Memory** para lembrar a conversa e quatro ferramentas do Supabase: **Buscar produtos**, **Criar produto**, **Atualizar produto** e **Excluir produto**.

## Melhorias implementadas

**Tratamento de homônimos na atualização:** o System Message obriga o agente a buscar o produto antes de atualizar. Se existir mais de um registro com o mesmo nome, ele lista id, nome, preço e estoque e pergunta qual id alterar. A ferramenta de update filtra sempre pelo `id` exato.

**Confirmação antes de excluir:** o agente mostra os dados do registro e só aciona a ferramenta Excluir produto depois que o usuário responde "sim".

**Coluna estoque:** adicionada no Supabase como `int4`, e as ferramentas Criar produto e Atualizar produto passaram a gravar também a quantidade de itens.

**Chat público:** o workflow está ativo com o Chat Trigger em modo público, permitindo testar pelo celular.

## Como usar

Rode o `supabase.sql` no SQL Editor do Supabase. No n8n, importe o JSON, selecione a credencial OpenAI no modelo e a credencial Supabase nas quatro ferramentas, salve e publique. A URL do chat aparece no nó When chat message received.

## Exemplos de teste

- "Liste os produtos"
- "Cadastre Monitor por 899 com 3 unidades"
- "Atualize o estoque do Mouse para 20" (o agente pergunta qual dos dois Mouse)
- "Exclua o Teclado" (o agente pede confirmação)

## URL pública do chat

https://evertoncorreiati.app.n8n.cloud/webhook/6974231c-7f3f-425f-bbf5-4e8171cef2f1/chat
