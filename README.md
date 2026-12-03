# 🖥️ Servidor Kali Linux com Acesso Remoto via AnyDesk

> Laboratório doméstico de cibersegurança — servidor sem monitor físico, acessível de qualquer lugar

---

## 📋 Sobre o Projeto

Este repositório documenta a montagem e configuração de um servidor dedicado rodando **Kali Linux**, projetado para operar sem monitor físico e acessível remotamente através do **AnyDesk**. O objetivo é manter um ambiente permanente de estudo e prática de cibersegurança, redes e administração de sistemas.

---

## 🛠️ Especificações do Hardware

| Componente | Especificação |
|---|---|
| **Processador** | Intel Core i3-4160 (4ª Geração) — 3.6GHz, 4 threads |
| **Memória RAM** | 8 GB DDR3 |
| **Armazenamento** | SSD Kingston 120 GB |
| **Sistema Operacional** | Kali Linux (Rolling Release) |
| **Acesso Remoto** | AnyDesk 8.1 |

---

## 🎯 Objetivos do Projeto

- ✅ Instalar e configurar o Kali Linux em equipamento dedicado
- ✅ Configurar acesso remoto seguro sem necessidade de monitor físico
- ✅ Garantir inicialização automática do serviço de acesso remoto
- ✅ Criar um ambiente permanente para estudo de ferramentas de segurança:
  - 🔍 Varredura e análise de redes — **Nmap**
  - 🔑 Teste de autenticação — **Medusa, Hydra**
  - 🛡️ Exploração e testes — **Metasploit Framework**
- ✅ Acessar o ambiente de qualquer dispositivo, a qualquer momento

---

## 📦 Instalação do AnyDesk via Repositório Oficial

### Por que usar o repositório oficial?
Adicionar o repositório oficial garante que você receberá atualizações de segurança automaticamente, sem precisar baixar e reinstalar o programa manualmente.

### 1. Importar a chave GPG de verificação
```bash
wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | sudo gpg --dearmor -o /usr/share/keyrings/anydesk-archive-keyring.gpg
