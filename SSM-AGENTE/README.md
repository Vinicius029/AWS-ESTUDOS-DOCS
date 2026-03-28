# AWS SSM Agent — Guia de Estudos

> Guia prático baseado em laboratório real: criando um EC2 com Ubuntu e acessando via Session Manager sem SSH.

---

## O que é o SSM Agent?

O **AWS Systems Manager Agent (SSM Agent)** é um serviço que roda em segundo plano dentro do servidor EC2. Ele abre um canal seguro de comunicação com a AWS, permitindo que você execute comandos, acesse o terminal e gerencie a instância — **sem precisar de SSH, sem abrir portas e sem chave `.pem`**.

### Como funciona

```
Você (Console / CLI)  →  AWS Systems Manager  →  Servidor EC2 (SSM Agent)
                      ←  resposta segura via HTTPS  ←
```

- Sem porta 22 aberta
- Sem senha
- O agente inicia a conexão de dentro do servidor para a AWS (não o contrário)
- Tudo criptografado pela AWS

---

## SSM Agent no Ubuntu

O SSM Agent **já vem instalado por padrão** nas AMIs oficiais do Ubuntu com identificador `20180627` ou posterior, incluindo:

- Ubuntu 16.04 LTS (Snap)
- Ubuntu 18.04, 20.04, 22.04, 23.10
- Ubuntu 24.04 LTS e 24.10
- Ubuntu 25.04

---

## Pré-requisitos

### 1. Criar IAM Role para o EC2

1. Vá em **IAM → Roles → Create Role**
2. Tipo: **AWS Service → EC2**
3. Adicione a policy: `AmazonSSMManagedInstanceCore`
4. Nomeie a role, ex: `EC2-SSM-Role`

### 2. Criar a instância EC2

| Campo | Valor |
|---|---|
| AMI | Ubuntu Server 22.04 ou 24.04 LTS |
| Instance type | t2.micro (free tier) |
| Key pair | None — não é necessário |
| Security Group | Sem regra de entrada (sem porta 22) |
| IAM Instance Profile | `EC2-SSM-Role` |


---

## Acessar via Console da AWS

1. Vá em **EC2 → Instances → selecione sua instância**
2. Clique em **Connect**
3. Aba **Session Manager**
4. Clique em **Connect**

Terminal disponível direto no navegador, sem nenhuma configuração extra.

---

## Acessar via Terminal Local (AWS CLI)

### Instalar o Plugin do Session Manager

```bash
# Linux (Debian/Ubuntu)
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" \
  -o "session-manager-plugin.deb"
sudo dpkg -i session-manager-plugin.deb
```

> O AWS CLI já deve estar configurado com `aws configure` antes desse passo.

### Descobrir o Instance ID

```bash
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,Tags[?Key=='Name'].Value|[0],State.Name]" \
  --output table
```

Retorna algo como:

```
+----------------------+------------+---------+
|  i-0a1b2c3d4e5f67890 |  meu-ec2   | running |
+----------------------+------------+---------+
```

### Conectar na instância

```bash
aws ssm start-session --target i-XXXXXXXXXXXXXXXXX
```

---

## Comportamento do usuário SSM

Ao conectar via Session Manager, a sessão abre com um usuário dedicado chamado `ssm-user`.

```bash
$ whoami
ssm-user

$ pwd
/var/snap/amazon-ssm-agent/12322
```

> O diretório home fica dentro do snap pois o agente foi instalado via Snap no Ubuntu.

### Por que `$USER` mostra `root` mas `whoami` mostra `ssm-user`?

| Comando | O que faz | Resultado |
|---|---|---|
| `$USER` | Lê variável de ambiente (herdada do processo pai) | `root` |
| `whoami` | Consulta o kernel em tempo real | `ssm-user` |

O `whoami` e o `id` são sempre mais confiáveis:

### Usar sudo

O `ssm-user` tem permissão de `sudo` por padrão:

```bash
sudo su
# ou
sudo -i
```

Para trocar para o usuário padrão do Ubuntu:

```bash
sudo su ubuntu
cd ~
pwd
# /home/ubuntu
```

---
## Comandos para verificar sessões `SSM`
```bash
    # Verificar as sessões ativas
    aws ssm describe-sessions --state Active

    # Verificar os históricos
    aws ssm describe-sessions --state History
```
---

## Resumo rápido

| O que fazer | Como fazer |
|---|---|
| Pré-requisito | IAM Role com `AmazonSSMManagedInstanceCore` |
| Acessar pelo navegador | EC2 → Connect → Session Manager |
| Acessar pelo terminal | `aws ssm start-session --target i-XXXX` |
| Ver usuário real | `whoami` ou `id` |
| Usar permissões elevadas | `sudo su` |
| Listar instâncias | `aws ec2 describe-instances --output table` |

---

## Vantagens do SSM sobre SSH

| | SSH | SSM Agent |
|---|---|---|
| Porta aberta | Porta 22 necessária | Nenhuma porta necessária |
| Chave `.pem` | Obrigatória | Não precisa |
| Auditoria | Manual | Logs automáticos no CloudTrail |
| Acesso em massa | Trabalhoso | Run Command em múltiplas instâncias |