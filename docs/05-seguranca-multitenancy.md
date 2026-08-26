# Segurança, autenticação e isolamento multi-tenant

## Modelo de isolamento

Cada empresa usuária é um `tenant`. Um usuário só age dentro de um tenant ao qual possui `membership` ativa. O servidor extrai essa associação da sessão; ele não aceita `tenant_id` informado pelo navegador como fonte de autorização.

Defesa em profundidade:

1. Middleware exige sessão autenticada.
2. Serviço de autorização verifica papel e membership para cada ação.
3. Consultas carregam o `tenant_id` confiável da sessão.
4. PostgreSQL aplica RLS em tabelas com dados de tenant.
5. Auditoria registra operações sensíveis e tentativas relevantes.

O PostgreSQL aplica políticas por linha para `SELECT`, `INSERT`, `UPDATE` e `DELETE`. Sem política aplicável, o comportamento é negação por padrão; porém donos de tabelas e papéis com `BYPASSRLS` podem contornar essa barreira. Por isso a conta de runtime não terá esses privilégios. [Documentação RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).

## Padrão de RLS

Em cada transação, o servidor define `app.current_tenant_id` com o tenant obtido da sessão. A política compara esse contexto com a coluna `tenant_id`:

```sql
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON customers
  FOR ALL
  USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
```

O mesmo padrão será aplicado às tabelas de domínio. A configuração será feita dentro de transação e com `SET LOCAL`, para evitar reaproveitamento indevido em conexões agrupadas. Migrações e testes devem validar explicitamente que uma empresa A não consegue ler nem criar registros na empresa B.

## Login seguro

- Hash Argon2id com parâmetros atuais, salt único e comparação segura.
- Senha mínima de 12 caracteres; bloqueio de senhas expostas será avaliado na implementação.
- Sessão opaca guardada no banco: rotação na autenticação, expiração, revogação por usuário e logout de todos os dispositivos.
- Cookies `HttpOnly`, `Secure` em produção, `SameSite=Lax` ou mais restritivo quando possível; proteção CSRF nas ações mutáveis.
- Limite de tentativas por IP e conta; atraso progressivo e registro de falhas.
- Verificação de e-mail antes de acesso a produção; recuperação por token de uso único com validade curta.
- 2FA TOTP como etapa posterior para Owner/Admin; arquitetura deve aceitar esse fator.

## Proteção de dados e operação

- TLS para aplicação e banco fora de localhost.
- Segredos somente em variáveis de ambiente, nunca no repositório nem no navegador.
- Banco com usuário de migração separado do usuário da aplicação.
- Backups automáticos, criptografados e testados por restauração periódica antes de produção.
- Logs sem senha, token, CPF/CNPJ completo, telefone completo ou conteúdo de sessão.
- Exportações limitadas por papel e registradas em auditoria.
- Fotos de gôndola em armazenamento privado, com URLs temporárias e autorização antes da entrega.

## Critérios de aceite de segurança

- Tentativa de acessar URL/ID de outro tenant retorna 404 ou 403 sem vazar metadados.
- Testes de integração executam consultas sob dois tenants diferentes.
- Desativar usuário revoga suas sessões.
- Não existe endpoint mutável sem autenticação, validação de entrada e autorização.
- Backup de homologação é restaurado e validado antes do primeiro uso real.
