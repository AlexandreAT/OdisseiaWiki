# Backup e recuperação do MySQL de produção

Em 10/12/2026, foi exportado um backup lógico consistente de `defaultdb` na Aiven. O backup inclui as definições e os dados de 63 tabelas, com 2.878 linhas. A validação em um MySQL isolado confirmou o catálogo e os hashes dos dados por tabela.

As duas cópias cifradas ficam fora da infraestrutura da Aiven, em discos diferentes. A aba **PROJETOS DEV** da Central de Reconstrução registra o local das cópias. O script `restaurar-backup-aiven.py` e o relatório de validação ficam junto ao arquivo principal. O perfil do Windows que criou o backup abre a chave protegida por DPAPI. A restauração independe da Aiven.

Para restaurar, confira o SHA-256 com o relatório e execute o script com Docker Desktop em execução e Python com `cryptography`. O script abre um MySQL 8.4 isolado, importa o snapshot e executa `CHECK TABLE`.

```powershell
python .\restaurar-backup-aiven.py .\aiven-mysql-20261210-115028.sql.gz.dpapi
```

## Troca de provedor

O estado operacional continua descrito no [guia de deploy](DEPLOYMENT.md). Use o backup inicial para testar o destino. Durante a troca, interrompa as escritas na origem, importe um snapshot final e confira estrutura, contagem e conteúdo antes de apontar o Render para o novo banco. Preserve a conexão anterior no armazenamento de segredos e use TLS com `SslMode=VerifyFull` na conexão nova. Confira `/health/live`, `/health/ready`, autenticação e operações essenciais antes de concluir. Uma reversão após a abertura de escritas no destino precisa reconciliar os dados novos antes de religar a origem.
