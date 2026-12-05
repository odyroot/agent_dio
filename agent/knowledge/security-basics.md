# Fundamentos de segurança

## Conceitos
- **Vulnerabilidade:** fraqueza em um sistema, processo ou configuração. Ex.: SQL montado juntando o texto digitado.
- **Ameaça:** quem ou o que pode explorar a fraqueza. Ex.: um atacante na internet.
- **Risco:** a chance de a ameaça explorar a vulnerabilidade, combinada com o estrago que isso causaria.

## Tríade CIA
- **Confidencialidade:** só quem tem permissão acessa a informação.
- **Integridade:** a informação não é alterada indevidamente.
- **Disponibilidade:** o sistema está acessível quando necessário.

## Boas práticas
- Usar consultas parametrizadas.
- Validar as entradas.
- Armazenar senhas com hash próprio para senhas (Argon2, bcrypt ou scrypt).
- Dar a cada usuário e serviço só o privilégio necessário.
- Manter sistemas atualizados.
- Expor apenas os serviços necessários.
- Registrar e revisar logs.
- Fazer backup e testar a restauração.
- Testar somente em sistemas próprios ou com autorização.
