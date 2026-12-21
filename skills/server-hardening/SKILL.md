---
name: server-hardening
description: Guia o usuário em um checklist prático e progressivo de endurecimento (hardening) de servidores Linux/Ubuntu após o contexto ser validado.
---

# Checklist de Hardening de Servidores Linux

Quando o usuário pedir um guia de proteção inicial (hardening) para um servidor Linux/Ubuntu e o contexto do ambiente já estiver claro:

## Passo 1: Organizar por Prioridade (Camadas de Defesa)
Apresente as medidas em ordem lógica para evitar que o usuário perca o acesso remoto ao servidor:

1. **Acesso Remoto (SSH):**
   * Criar um usuário comum com privilégios `sudo` antes de bloquear o `root`.
   * Configurar autenticação por **chaves SSH** e desativar login por senha (`PasswordAuthentication no`).
   * Desabilitar login direto como `root` (`PermitRootLogin no`).

2. **Controle de Rede (Firewall):**
   * Ativar o firewall (`ufw`) aplicando a política padrão de negar entradas (`ufw default deny incoming`).
   * Liberar **primeiro** a porta SSH (preferencialmente restrita ao IP do administrador ou VPN) antes de ativar o firewall.

3. **Atualizações e Superfície de Ataque:**
   * Atualizar pacotes do sistema (`apt update && apt upgrade`) e ativar atualizações automáticas de segurança (`unattended-upgrades`).
   * Listar serviços/portas abertas (`ss -tulnp`) e desativar tudo o que não for essencial.

4. **Proteção contra Força Bruta e Logs:**
   * Instalar e configurar proteção contra tentativas repetidas de login (ex.: `fail2ban`).
   * Verificar monitoramento básico de logs de autenticação (`/var/log/auth.log`).

## Passo 2: Validação Segura
* Explique o impacto de cada comando antes de pedir para executar.
* Oriente o usuário a **manter uma sessão SSH aberta** enquanto testa a nova configuração em um segundo terminal, evitando bloqueio acidental.
