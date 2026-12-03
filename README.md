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

### 1. Adicionar a chave GPG de verificação
```bash
wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | sudo gpg --dearmor -o /usr/share/keyrings/anydesk-archive-keyring.gpg

Adicionar o repositório oficial:
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/anydesk-archive-keyring.gpg] http://deb.anydesk.com/ all main" | sudo tee /etc/apt/sources.list.d/anydesk.list

Atualizar lista de pacotes:
sudo apt update

Instalar o AnyDesk:
sudo apt install -y anydesk

Habilitar inicialização automática com o sistema:
sudo systemctl enable anydesk
sudo systemctl start anydesk

💡 Com  systemctl enable , o AnyDesk inicia automaticamente em segundo plano toda vez que o computador é ligado — sem necessidade de ninguém fazer login ou abrir a janela manualmente.

🔒 Configuração de Acesso Não Assistido
 
Para acessar sem precisar de alguém aceitando a conexão no servidor:
 
1. Abra o AnyDesk → Configurações ⚙️ → Segurança

2. Ative: Permitir acesso não assistido

3. Defina uma senha de acesso seguro:
anydesk --set-password

🌍 Como Acessar de Qualquer Lugar
 
1. Instale o aplicativo AnyDesk no seu dispositivo móvel ou outro computador

2. Digite o número de identificação do seu servidor

3. Informe a senha de acesso não assistido

4. ✅ Conexão estabelecida — controle total do sistema
Cenário	Comportamento
🔌 Ligar o computador	O sistema inicia → AnyDesk sobe automaticamente em segundo plano
📱 Acesso remoto	Conecta de qualquer rede — celular, trabalho, casa
🔄 Reinicialização	Reconecta sozinho após religar
⚡ Queda de energia	Quando a energia volta, o sistema liga e fica acessível novamente
🖥️ Sem monitor	Funciona perfeitamente — não precisa de tela conectada

⚠️ Aviso de Uso Responsável
 
Este ambiente é destinado exclusivamente para fins educacionais e de estudo autorizado. Todas as ferramentas instaladas devem ser utilizadas em ambientes controlados, com permissão explícita do proprietário dos sistemas alvo. O uso indevido é de responsabilidade do usuário.

Rafael Cardoso— Estudos de Cibersegurança e Tecnologia da Informação
📅 Dezembro de 2026
