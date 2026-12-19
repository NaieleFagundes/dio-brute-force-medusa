# Simulando Ataques de Brute Force com Medusa e Kali Linux

Projeto prático desenvolvido para o bootcamp **Santander Cibersegurança - Do Zero à Prática** da DIO. O objetivo é simular cenários de força bruta e enumeração em ambiente controlado e documentar limitações e medidas de mitigação.

## Ambiente Utilizado
- **VirtualBox** (ambiente de laboratório local)
- **Máquina Atacante:** Kali Linux (`192.168.1.143`)
- **Máquina Alvo:** Metasploitable 2 / DVWA (`192.168.1.215`)
- **Ferramentas:** Nmap, Medusa, `ftp`, `smbclient`

## Evidências e Capturas (`images/`)
- `images/ping and nmap.png` — Teste de conectividade e varrimento de portas/serviços.
- `images/medusa.png` / `images/pass-medusa.png` — Tentativas de automação com Medusa (incluindo análise de falsos positivos no `FAIL=` do formulário web).
- `images/dwva-login.png` — Validação manual de acesso ao DVWA (`http://192.168.1.215/dvwa/index.php`).
- `images/sbmclient.png` — Listagem de partilhas SMB com `smbclient -L //192.168.1.215 -U msfadmin`.

## Observações Técnicas
- Durante os testes, houve atenção ao endereçamento IP (`192.168.1.143` corresponde ao Kali Linux e `192.168.1.215` ao alvo).
- No teste HTTP contra `/dvwa/login.php`, a configuração de falha (`FAIL=`) e proteções da aplicação geraram falsos positivos no Medusa, exigindo validação manual no navegador.
- A enumeração de partilhas SMB foi concluída; o *password spraying* automatizado ficou registado como etapa opcional/futura por gestão de prazo.

## Medidas de Atenção
- **Política de senhas fortes:** evitar credenciais padrão, curtas ou previsíveis.
- **Bloqueio de conta e Rate Limiting:** limitar tentativas consecutivas de autenticação.
- **Autenticação Multifator (MFA):** reduzir o impacto de credenciais comprometidas.
- **Redução de superfície:** desativar ou restringir serviços legados (como FTP e SMB expostos).
- **Monitorização e auditoria:** acompanhar logs de falhas de login e alertas de enumeração.
