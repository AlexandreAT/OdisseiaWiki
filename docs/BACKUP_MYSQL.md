# Backup e recuperação do MySQL de produção

Em 10/12/2026, foi exportado um backup lógico consistente de `defaultdb` na Aiven. O backup inclui as definições e os dados de 63 tabelas, com 2.878 linhas. A validação em um MySQL isolado confirmou o catálogo e os hashes dos dados por tabela.

As duas cópias cifradas ficam fora da infraestrutura da Aiven, em discos diferentes. A aba **PROJETOS DEV** da Central de Reconstrução registra o local das cópias. O script `restaurar-backup-aiven.py` e o relatório de validação ficam junto ao arquivo principal. O perfil do Windows que criou o backup abre a chave protegida por DPAPI. A restauração independe da Aiven.

Para restaurar, confira o SHA-256 com o relatório e execute o script com Docker Desktop em execução e Python com `cryptography`. O script abre um MySQL 8.4 isolado, importa o snapshot e executa `CHECK TABLE`.

```powershell
python .\restaurar-backup-aiven.py .\aiven-mysql-20261210-115028.sql.gz.dpapi
```

## Banco de produção após a migração

O Render usa o banco `defaultdb` na instância `odisseiawiki-prod` do TiDB Cloud Starter MySQL em AWS Oregon, com limite de gastos de US$ 0. `ConnectionStrings__DefaultConnection` usa `SslMode=VerifyFull` e uma conta limitada a leitura e escrita. `Database__ApplyMigrationsOnStartup` e `Database__SeedOnStartup` estão desativadas. Mudanças de estrutura exigem uma conta administrativa e uma operação planejada.

O snapshot de corte, também guardado nos dois discos, conferiu com o backup inicial. Os testes em produção cobriram `/health/live`, `/health/ready`, `/api/racas`, o frontend, login com JWT e leitura e edição de perfil. A edição foi confirmada no TiDB e a conta de teste foi removida.

O encerramento da Aiven não afeta a aplicação em produção. Enquanto a origem estiver disponível, um retorno para a Aiven exige pausar as escritas e reconciliar os dados criados ou alterados no TiDB desde o corte. Após o encerramento, restaure em uma instância compatível e use os backups e dados mais recentes do TiDB para recuperar as escritas posteriores à migração.
