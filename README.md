# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o bootcamp da DIO, demonstrando enumeração SMB e testes de força bruta / *password spraying* em ambiente controlado.

> **Aviso ético:** Todos os testes foram executados exclusivamente em laboratório virtualizado isolado (VirtualBox com rede Host-Only), utilizando Kali Linux e Metasploitable 2.

## Ambiente do Laboratório
- **Alvo (Metasploitable 2):** `192.168.56.101` (Samba 3.0.20-Debian, Workgroup `WORKGROUP`)
- **Atacante:** Kali Linux
- **Ferramentas:** `enum4linux` (v0.9.1) e `Medusa`

## Arquivos do Repositório
- `enum4_output.txt`: saída completa da enumeração realizada no alvo (`192.168.56.101`).
- `pass.txt`: wordlist simples de senhas para testes de força bruta (`123456`, `password`, `qwerty`, `msfadmin`).
- `senhas_spray.txt`: wordlist utilizada para *password spraying* (`password`, `123456`, `Welcome123`, `msfadmin`).

## Principais Achados na Enumeração (`enum4_output.txt`)
- **Sessão nula permitida:** o servidor aceitou conexões com usuário e senha vazios (`''`).
- **Compartilhamento exposto:** `//192.168.56.101/tmp` com mapeamento e listagem liberados (`OK`).
- **Contas identificadas:** entre usuários do sistema e de serviços, foram enumeradas contas como `msfadmin`, `user`, `service`, `root`, `postgres`, `mysql`, `ftp` e `tomcat55`.
- **Política de senhas fraca:** complexidade desabilitada (`Password Complexity: Disabled`), tamanho mínimo de `5` (e `0` via `rpcclient`) e sem limite de bloqueio de conta (`Account Lockout Threshold: None`).

## Cenários Abordados
- **Enumeração SMB (`enum4linux`):** identificação de domínio/workgroup, compartilhamentos, política de senhas e lista de usuários via RID cycling.
- **Força bruta / Password Spraying (`Medusa`):** testes controlados usando as wordlists `pass.txt` e `senhas_spray.txt`.

## Medidas de Mitigação
1. **Desabilitar sessões nulas (anonymous/null sessions)** no Samba/SMB e restringir permissões de compartilhamentos (como `tmp`).
2. **Ativar política de senhas fortes e complexidade**, além de remover ou alterar credenciais padrão (como `msfadmin`).
3. **Configurar bloqueio de conta (*Account Lockout*) e *rate limiting*** (ex.: Fail2Ban) para mitigar tentativas automatizadas.
4. **Ativar autenticação multifator (MFA)** sempre que disponível.
5. **Desativar serviços legados** não utilizados e manter o sistema atualizado (o ambiente utiliza Samba 3.0.20, versão obsoleta e vulnerável).
