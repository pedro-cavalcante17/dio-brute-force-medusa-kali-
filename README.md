# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO**, com foco em auditoria de segurança, testes de força bruta em ambiente controlado (**Metasploitable 2** e **DVWA**) e medidas de mitigação.

> **Aviso Legal:** Todos os testes foram executados exclusivamente em laboratório local isolado (VirtualBox em rede Host-Only), para fins educacionais e defensivos.

---

## 1. Configuração do Ambiente

* **Hypervisor:** Oracle VM VirtualBox
* **Máquina Atacante:** Kali Linux (rede `Host-Only`)
* **Máquina Alvo:** Metasploitable 2 (rede `Host-Only`)
* **Ferramentas utilizadas:** `nmap`, `medusa`, `enum4linux` / `smbclient`, `ftp`

### Descoberta e Reconhecimento (Nmap)
```bash
nmap -sV -p 21,80,445 192.168.56.101
