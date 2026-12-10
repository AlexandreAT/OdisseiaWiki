# Fase 4 — estabilidade, backup e rollback

## Cold start e timeout

Em produção, o Render usa readiness para promover deploys, e o frontend aguarda
`GET /health/ready`. Se o Render estiver dormindo ou o banco ainda estiver reconectando, uma
notificação informa **Iniciando o servidor...**. Requisições `GET` que falharem por timeout, ausência
de resposta, HTTP 502, 503 ou 504 aguardam readiness e são repetidas uma única vez.

Operações `POST`, `PUT`, `PATCH` e `DELETE` nunca são repetidas automaticamente, evitando cadastros ou
alterações duplicadas. Em falha persistente, **Tentar novamente** refaz somente o health check e
recarrega a tela depois que o servidor responder.

O timeout geral do Axios é de 20 segundos. Cada consulta de readiness possui timeout de 15 segundos;
o aquecimento fica limitado a 140 segundos, com 3 segundos entre tentativas e sem loop infinito. A
busca da Wiki preserva timeout específico, cancelamento e resultados parciais.

`/health/live` isola a saúde do processo. `/health/ready` também confirma a conexão com o banco. Consulte [o runbook do Render e TiDB Cloud](DEPLOYMENT.md#6-runbook--falha-de-conexão-entre-render-e-tidb-cloud).

As rotas principais são carregadas sob demanda com `React.lazy`, evitando enviar Home, Wiki,
Management, Hub, Login e ficha de personagem no mesmo bundle inicial.

## Limitações aceitas dos planos gratuitos

- Render pode dormir e não possui SLA no plano gratuito.
- TiDB Cloud Starter com limite de gastos de US$ 0 está sujeito às cotas gratuitas de armazenamento e Request Units.
- Cloudinary continua sendo storage, não backup único das imagens e metadados.
- O pool permanece limitado a 10 conexões por instância.
- Paginação de catálogos deve ser adicionada quando o volume real justificar alteração dos contratos.

## Backup antes de migrations

1. Exporte um backup lógico do TiDB Cloud com TLS e valide a restauração. Consulte [BACKUP_MYSQL.md](BACKUP_MYSQL.md).
2. Guarde o dump em dois locais privados e registre o conteúdo de `__EFMigrationsHistory`.
3. Exporte do banco as URLs e public IDs das imagens; o Cloudinary não substitui esses metadados.
4. Revise a migration e prefira mudanças compatíveis com a versão anterior da API.

Exemplo de dump com senha interativa durante uma pausa nas escritas:

```bash
mysqldump --host=<HOST> --port=<PORT> --user=<USER> --password \
  --ssl-mode=VERIFY_IDENTITY --ssl-ca=<CA> --skip-lock-tables --no-tablespaces --set-gtid-purged=OFF --skip-add-locks --skip-disable-keys <DATABASE> > odisseia-backup.sql
```

## Rollback

- Frontend: em **Deploys > Publish deploy**, no Netlify, publique novamente o último deploy aprovado.
- Backend: use **Events > Rollback**, no Render, ou publique novamente o commit anterior.
- Banco: se a migration alterou dados, restaure o dump primeiro em um banco de validação. Não reverta
  migration destrutiva diretamente sem testar a restauração.
- Depois do rollback, valide `/health/ready`, login, Wiki, CRUD protegido e uploads.

## Checklist recorrente de deploy

- Confirmar que Render, Netlify, TiDB Cloud e Cloudinary continuam nos planos gratuitos.
- Validar `/health/live` e `/health/ready` após cada deploy do backend.
- Confirmar que o health check do Render aponta para `/health/ready`.
- Testar migrations no TiDB isolado e aplicá-las com uma conta administrativa em operação controlada.
- Manter `Database__ApplyMigrationsOnStartup=false` e `Database__SeedOnStartup=false` em cold starts
  normais.
- Confirmar seeder idempotente e exatamente uma mesa `ODISSEIA_PADRAO`.
- Testar login manual e Google, CORS, upload, substituição e exclusão de imagem.
- Abrir diretamente rotas SPA no Netlify e testar um cold start real após inatividade.
- Revisar logs sem tokens, senhas, connection strings ou payloads sensíveis.
