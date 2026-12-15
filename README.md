# Laboratório de Pentest — Brute Force e Exploração (Kali Linux)

Projeto prático desenvolvido para o desafio de cibersegurança da **DIO (Digital Innovation One)**, simulando ataques de força bruta e exploração de vulnerabilidades em ambiente controlado e isolado, com foco em compreensão de vulnerabilidades, limitações reais de ferramentas automatizadas, e medidas de mitigação.

> ⚠️ **Aviso:** Todos os testes foram realizados exclusivamente em máquinas virtuais isoladas, de propriedade do autor, em rede *host-only* sem qualquer exposição à internet ou a redes de terceiros. Este material tem fins exclusivamente educacionais.

---

## 📋 Sumário

- [Objetivo](#objetivo)
- [Ambiente de Laboratório](#ambiente-de-laboratório)
- [Ferramentas Utilizadas](#ferramentas-utilizadas)
- [Reconhecimento com Nmap](#reconhecimento-com-nmap)
- [Cenário 1 — Medusa, módulo http (falso positivo)](#cenário-1--medusa-módulo-http-falso-positivo)
- [Cenário 2 — Medusa, módulo web-form (falha com redirect 302)](#cenário-2--medusa-módulo-web-form-falha-com-redirect-302)
- [Cenário 3 — Hydra (achado adicional: também gerou falso positivo)](#cenário-3--hydra-achado-adicional-também-gerou-falso-positivo)
- [Laboratório próprio — ataque por padrão de senha (crunch)](#laboratório-próprio--ataque-por-padrão-de-senha-crunch)
- [Enumeração e Password Spray em SMB](#enumeração-e-password-spray-em-smb)
- [Teste de Negação de Serviço (DoS) no Samba](#teste-de-negação-de-serviço-dos-no-samba)
- [Exploração do backdoor do vsftpd 2.3.4](#exploração-do-backdoor-do-vsftpd-234)
- [Recomendações de Mitigação](#recomendações-de-mitigação)
- [Aprendizados](#aprendizados)
- [Referências](#referências)

---

## 🎯 Objetivo

Demonstrar, em ambiente controlado, como ataques de força bruta e exploração de vulnerabilidades funcionam contra diferentes serviços (FTP, aplicação web, SMB), utilizando Kali Linux, Medusa, Hydra e Metasploit Framework — e documentar tanto os sucessos quanto as limitações reais encontradas no processo, validando sempre os resultados manualmente.

## 🖥️ Ambiente de Laboratório

| Máquina | Função | IP (rede Host-only) |
|---|---|---|
| Kali Linux | Atacante | `192.168.56.102` |
| Metasploitable2 / DVWA | Alvo | `192.168.56.101` |

As VMs foram configuradas em **Host-only Adapter** no VirtualBox, isolando o laboratório da rede física e da internet, com IPs atribuídos na faixa padrão `192.168.56.0/24`.

![IP da Metasploitable2](images/01-ip-metasploitable.png)
![IP do Kali Linux](images/02-ip-kali.png)

## 🛠️ Ferramentas Utilizadas

- **Kali Linux** — distribuição voltada a testes de segurança
- **Nmap** — varredura e enumeração de portas/serviços
- **Medusa** e **Hydra** — ferramentas de força bruta para múltiplos serviços
- **crunch** — geração de wordlists por padrão/máscara
- **enum4linux** — enumeração de usuários via SMB
- **Metasploit Framework** — exploração de vulnerabilidades e testes de DoS
- **Metasploitable2** e **DVWA** — ambientes intencionalmente vulneráveis

## 🔍 Reconhecimento com Nmap

```bash
nmap -sV 192.168.56.101
```

Principais portas e serviços identificados:

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 (vulnerável a backdoor) |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139/445 | SMB (Samba) | Samba smbd 3.X - 4.X |
| 3306 | MySQL | MySQL 5.0.51a |

![Resultado completo do nmap -sV](images/03-nmap-scan-completo.png)

## 🔑 Cenário 1 — Medusa, módulo http (falso positivo)

Seguindo o padrão de material de referência de bootcamps de cibersegurança, o módulo `http` do Medusa foi usado contra o formulário de login do DVWA:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:"/dvwa/login.php" \
  -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
  -m "FAIL=Login failed" -t 6
```

**Resultado:** o Medusa retornou `[SUCCESS]` para praticamente todas as combinações testadas — fisicamente improvável, indicando **falso positivo**. O módulo `http` é destinado a autenticação HTTP Basic/Digest, não a formulários web com POST e sessão.

![Medusa módulo http com múltiplos falsos positivos](images/04-medusa-http-falsos-positivos.png)

**Confirmação manual:** testando uma das combinações marcadas como sucesso diretamente no navegador, o resultado foi "Login failed", confirmando o falso positivo.

![Confirmação manual do login falhando no navegador](images/05-login-manual-falha-confirmada.png)

## 🌐 Cenário 2 — Medusa, módulo web-form (falha com redirect 302)

Identificado o módulo correto para formulários web, o ataque foi refeito:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M web-form \
  -mFORM:"dvwa/login.php" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Login failed" -t 6
```

**Resultado:** erro repetido em todas as tentativas (`error code 302`). O DVWA sempre responde com um redirecionamento HTTP 302 de corpo vazio após qualquer tentativa de login, e essa versão do Medusa não processa corretamente essa resposta — ele não consegue verificar o `DENY-SIGNAL` sem conteúdo, falhando de forma consistente, independentemente da credencial testada.

![Medusa módulo web-form com erro 302 repetido](images/06-medusa-webform-erro302.png)

## 🐉 Cenário 3 — Hydra (achado adicional: também gerou falso positivo)

O material de referência indica que o Hydra lida corretamente com o redirecionamento 302 e identifica a credencial válida sem falsos positivos. **Nesta reprodução, porém, isso não se confirmou:**

```bash
hydra -L users.txt -P pass.txt 192.168.56.101 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -t 6 -V
```

**Resultado:** o Hydra também retornou sucesso para **as 16 combinações testadas** (4 usuários × 4 senhas) — igualmente impossível.

![Hydra retornando falso positivo generalizado](images/07-hydra-dvwa-falso-positivo.png)

**Causa provável (achado desta investigação):** a versão do DVWA usada neste laboratório provavelmente tem a proteção **CSRF token** ativa no formulário de login (um campo oculto que muda a cada carregamento da página). Sem capturar e reenviar esse token a cada tentativa, o servidor rejeita a requisição com uma mensagem diferente de "Login failed" — fazendo a condição de falha nunca bater, e todas as tentativas aparecerem como sucesso.

**Validação manual:** testando a credencial padrão (`admin`/`password`) diretamente no navegador, o login foi bem-sucedido de fato.

![Confirmação manual do login admin bem-sucedido](images/08-login-manual-admin-confirmado.png)

> 💡 **Nota importante:** diferente do que relatos de outros ambientes sugerem, **nem o Medusa nem o Hydra** conseguiram validar corretamente este alvo sem ajuste adicional (captura de token CSRF). Isso reforça ainda mais a conclusão central deste laboratório: **a validação manual é indispensável**, independentemente da ferramenta usada.

## 🧪 Laboratório próprio — ataque por padrão de senha (crunch)

Para aprofundar o entendimento sobre ataques direcionados, foi criado um mini sistema de login em PHP, rodando localmente no próprio Kali (`192.168.56.102:8080`), simulando o comportamento de resposta do DVWA:

```bash
mkdir ~/lab-php && cd ~/lab-php
php -S 0.0.0.0:8080
```

![Criação do login.php](images/09-login-php-criacao.png)

Geração de senhas por padrão conhecido (3 números + 1 caractere especial), usando `crunch` — ataque de máscara, muito mais eficiente que uma wordlist genérica:

```bash
echo "JOSE" > users.txt
crunch 4 4 -t %%%^ -o senhas.txt
```

Isso gerou **33.000 combinações** (1.000 números × 33 símbolos possíveis).

![Criação da lista de usuário e geração das senhas com crunch](images/10-users-crunch-geracao-senhas.png)

```bash
hydra -f -u -L users.txt -P senhas.txt 192.168.56.102 -s 8080 http-post-form \
  "/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" -t 4 -V
```

**Resultado:** o Hydra encontrou a credencial em poucos segundos (`login: JOSE` / `password: 123@`), comprovando que restringir o espaço de busca (conhecendo o padrão da senha ou o nome de usuário) reduz drasticamente o tempo de um ataque de força bruta.

![Hydra encontrando a credencial JOSE/123@ via ataque de máscara](images/11-hydra-crunch-sucesso.png)

## 🗂️ Enumeração e Password Spray em SMB

Enumeração de usuários do sistema via SMB:

```bash
echo "" | enum4linux -a 192.168.56.101 > enum_output.txt 2>&1
grep "Local User" enum_output.txt
```

Usuários locais identificados: `Administrator`, `nobody`, `root`, `daemon`, `bin`, `sys`, `sync`, `games`, `man`, `lp`, `mail`, `news`, `uucp`, `proxy` — majoritariamente contas de serviço padrão do Linux.

![Enumeração de usuários SMB com enum4linux](images/12-enum4linux-usuarios-smb.png)

Teste de password spray focado na conta `root`, com lista ampliada de 16 senhas comuns (`toor`, `metasploitable`, `root123`, `P@ssw0rd`, etc.):

```bash
medusa -h 192.168.56.101 -U root_user.txt -P senhas_root.txt -M smbnt -t 4
```

**Resultado:** nenhuma das 16 senhas teve correspondência — indicando que, por padrão, a conta `root` não está habilitada para autenticação SMB nesse sistema, mesmo sendo uma conta real e de alto privilégio.

![Password spray na conta root via Medusa — sem sucesso](images/13-medusa-smb-password-spray-root.png)

## 💥 Teste de Negação de Serviço (DoS) no Samba

Usando módulo auxiliar do Metasploit compatível com a versão Samba 3.X/4.X identificada no reconhecimento:

```bash
msfconsole
use auxiliary/dos/samba/lsa_addprivs_heap
set rhosts 192.168.56.101
run
```

**Resultado:** o módulo avançou até a etapa de chamar a função vulnerável via RPC, mas retornou `RubySMB::Error::CommunicationError — Read timeout expired` antes de concluir.

![Timeout na execução do módulo de DoS no Samba](images/14-dos-samba-timeout.png)

**Confirmação pós-teste:** o serviço Samba continuou respondendo normalmente após a tentativa (login anônimo aceito, compartilhamentos listados normalmente), indicando que o teste de DoS **não derrubou o serviço** neste ambiente.

```bash
smbclient -L 192.168.56.101 -N
```

![Confirmação de que o Samba segue ativo após o teste de DoS](images/15-smbclient-confirmacao-pos-dos.png)

## 🐚 Exploração do backdoor do vsftpd 2.3.4

O scan de reconhecimento identificou a versão `vsftpd 2.3.4` no serviço FTP — versão com um backdoor intencional conhecido: ao receber um nome de usuário terminado em `:)` via FTP, o serviço abre uma shell de comando na porta 6200.

```bash
msfconsole
use exploit/unix/ftp/vsftpd_234_backdoor
set RHOSTS 192.168.56.101
set payload cmd/unix/generic
set CMD id
exploit
```

**Resultado:** o módulo confirmou a ativação do backdoor (`[+] Backdoor has been spawned!`), validando a vulnerabilidade.

> ⚠️ **Limitação observada:** a captura manual de uma shell interativa na porta 6200 (via `nc 192.168.56.101 6200` ou disparo manual via FTP com usuário `backdoor:)`) não foi bem-sucedida neste ambiente — as tentativas retornaram `Connection refused` ou o erro interno do próprio vsftpd `500 OOPS: priv_sock_get_result`. Isso indica uma instabilidade conhecida desse backdoor específico, relacionada à janela de tempo entre o disparo do gatilho via FTP e a abertura efetiva do socket. A vulnerabilidade foi considerada confirmada pela própria mensagem do módulo Metasploit, ainda que sem shell interativa capturada manualmente.

*(print pendente de anexação, caso uma nova tentativa capture a shell com sucesso)*

## 🛡️ Recomendações de Mitigação

| Vulnerabilidade | Mitigação |
|---|---|
| Senhas fracas/padrão | Política de senha forte, exigindo complexidade e tamanho mínimo |
| Sem bloqueio de tentativas | Implementar *account lockout* após N tentativas falhas |
| Sem MFA | Habilitar autenticação multifator (MFA) em serviços críticos |
| FTP sem criptografia / com backdoor | Substituir por SFTP/FTPS; manter serviços sempre atualizados |
| Exposição desnecessária de serviços | Restringir acesso via firewall, VPN ou segmentação de rede |
| Falta de monitoramento | Implementar logs e alertas (fail2ban, SIEM) para tentativas repetidas |
| Enumeração de usuários (SMB) | Desabilitar sessões nulas/anônimas, restringir enumeração |
| Serviços SMB legados vulneráveis a DoS | Atualizar/substituir versões antigas do Samba, aplicar patches |

## 📚 Aprendizados

- Diferenças práticas entre força bruta tradicional e ataques direcionados por padrão de senha (máscara via `crunch`).
- **Nenhuma ferramenta automatizada é confiável por padrão** contra aplicações web modernas com proteções de sessão/CSRF: tanto o Medusa quanto o Hydra precisaram de ajustes ou falharam silenciosamente neste ambiente, reforçando a necessidade de validação manual sistemática.
- Restringir o espaço de busca (usuário ou padrão de senha conhecido) reduz drasticamente o tempo de um ataque de força bruta bem-sucedido.
- A enumeração SMB permite mapear contas do sistema antes de qualquer tentativa de senha, mas nem toda conta enumerada está necessariamente vulnerável a brute force.
- Vulnerabilidades de backdoor intencional (vsftpd 2.3.4) podem ser confirmadas mesmo quando a captura de shell interativa apresenta instabilidades práticas.
- Testes de DoS em serviços legados podem não ter efeito garantido — um resultado de timeout, por si só, não confirma indisponibilidade do serviço.

## 🔗 Referências

- [Medusa – Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Hydra – Repositório oficial](https://github.com/vanhauser-thc/thc-hydra)
- [Nmap – Manual oficial](https://nmap.org/book/)
- [DVWA – Site oficial](http://www.dvwa.co.uk/)
- [Kali Linux – Site oficial](https://www.kali.org/)
- [Metasploit Framework – Documentação](https://docs.metasploit.com/)
