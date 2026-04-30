# 🤖 EC2 Auto Terminator — AWS Lambda

Função Lambda que verifica automaticamente instâncias EC2 em execução e as encerra caso estejam rodando há mais de 1 hora. Ideal para ambientes de estudo, evitando cobranças desnecessárias.

---

## 📐 Arquitetura

```
EventBridge Scheduler (a cada 2 dias)
        │
        ▼
  Lambda Function
  (ec2-auto-terminator)
        │
        ▼
  EC2 API (describe + terminate)
        │
        ▼
  CloudWatch Logs (registro das execuções)
```

---

## ☁️ Serviços utilizados

| Serviço | Nome do recurso | Finalidade |
|---|---|---|
| AWS Lambda | `ec2-auto-terminator` | Executa o código de verificação |
| IAM Role | `lambda-ec2-terminator-role` | Permissões de acesso ao EC2 |
| EventBridge Scheduler | `ec2-terminator-every-2-days` | Agendamento automático |
| CloudWatch Logs | `/aws/lambda/ec2-auto-terminator` | Registro de execuções |

---

## 🐍 Código da função

```python
import boto3
from datetime import datetime, timezone

ec2 = boto3.client('ec2')

def verify_time_services(launch_time):
    now = datetime.now(timezone.utc)
    time = (now - launch_time)
    return int(time.total_seconds() / 3600)


def terminate_service(instance_id):
    ec2.terminate_instances(InstanceIds=[instance_id])
    print(f"EC2 Terminada: {instance_id}")


def check_and_terminate(horas_rodando, instance_id):
    if horas_rodando >= 1:
        terminate_service(instance_id)


def lambda_handler(event, context):  # event e context são obrigatórios na AWS
    print("Iniciando verificação de instâncias EC2...")
    response = ec2.describe_instances()

    for reservation in response['Reservations']:
        for instance in reservation['Instances']:
            if instance['State']['Name'] == 'running':
                horas = verify_time_services(instance['LaunchTime'])
                print(f"ID: {instance['InstanceId']} | Horas rodando: {horas}")
                print(f"Lançada em: {instance['LaunchTime']}")
                check_and_terminate(horas, instance['InstanceId'])

    print("Verificação concluída!")
    return {"status": "ok"}
```

> ⚠️ **Atenção:** O `lambda_handler` **obrigatoriamente** precisa receber os parâmetros `event` e `context`, pois a AWS os injeta automaticamente em toda execução.

---

## 🛠️ Passo a passo de configuração

### Etapa 1 — IAM Role (permissões)

1. Acesse **IAM → Roles → Create role**
2. **Trusted entity type:** `AWS Service`
3. **Use case:** `Lambda`
4. Adicione as policies:
   - `AmazonEC2FullAccess`
   - `AWSLambdaBasicExecutionRole`
5. **Role name:** `lambda-ec2-terminator-role`
6. Clique em **Create role**

---

### Etapa 2 — Criar a Lambda Function

1. Acesse **Lambda → Create function**
2. Selecione **Author from scratch**
3. Preencha:
   - **Function name:** `ec2-auto-terminator`
   - **Runtime:** `Python 3.12`
   - **Architecture:** `x86_64`
4. Em **Permissions → Change default execution role:**
   - `Use an existing role` → selecione `lambda-ec2-terminator-role`
5. Clique em **Create function**

---

### Etapa 3 — Subir o código

1. Na aba **Code**, clique em `lambda_function.py`
2. Apague o código padrão e cole o código acima
3. Clique em **Deploy**

> ✅ Confirme que aparece "Changes deployed" antes de continuar.

---

### Etapa 4 — Ajustar configurações

1. Vá em **Configuration → General configuration → Edit**
2. Altere:
   - **Timeout:** `1 min`
   - **Memory:** `128 MB`
3. Clique em **Save**

---

### Etapa 5 — Testar manualmente

1. Na aba **Test → Create new test event**
2. **Event name:** `teste`
3. JSON do evento: `{}`
4. Clique em **Save** e depois em **Test**
5. Verifique o resultado em **Execution results**

**Exemplo de log de sucesso (sem instâncias rodando):**
```
START RequestId: 81f7ad07-...
Iniciando verificação de instâncias EC2...
Verificação concluída!
END RequestId: 81f7ad07-...
Duration: 329.56 ms | Memory Used: 103 MB
```

---

### Etapa 6 — Agendar com EventBridge

1. Acesse **EventBridge → Schedules → Create schedule**
2. **Schedule name:** `ec2-terminator-every-2-days`
3. Em **Schedule pattern:**
   - `Recurring schedule`
   - `Cron-based schedule`
   - Expressão cron:
     ```
     0 3 */2 * ? *
     ```
4. Em **Target:**
   - **Target type:** `AWS Lambda`
   - **Function:** `ec2-auto-terminator`
5. Clique em **Create schedule**

#### 🔍 Lendo a expressão Cron

```
0   3   */2   *   ?   *
│   │    │    │   │   └── Ano (qualquer)
│   │    │    │   └────── Dia da semana (? = ignorado)
│   │    │    └────────── Mês (qualquer)
│   │    └─────────────── A cada 2 dias
│   └──────────────────── Hora: 03:00 UTC (meia-noite no horário de Brasília)
└──────────────────────── Minuto: 0
```

---

### Etapa 7 — Verificar logs

Após cada execução (manual ou agendada), os logs ficam em:

```
CloudWatch → Log groups → /aws/lambda/ec2-auto-terminator
```

---

## ❗ Erros comuns

| Erro | Causa | Solução |
|---|---|---|
| `lambda_handler() takes 0 positional arguments but 2 were given` | Função sem `event, context` | Adicionar os parâmetros e fazer Deploy |
| `AccessDeniedException` | IAM Role sem permissão | Verificar se a policy `AmazonEC2FullAccess` está anexada |
| Timeout | Muitas instâncias ou rede lenta | Aumentar o timeout em Configuration |

---

## 📌 Observações

- O threshold atual é de **1 hora** de execução para encerrar uma instância. Ajuste a constante em `check_and_terminate` conforme necessário.
- Em ambiente de produção, substitua `AmazonEC2FullAccess` por uma policy customizada com permissões mínimas (`ec2:DescribeInstances` e `ec2:TerminateInstances` apenas).
- O horário do cron está em **UTC**. Para Brasília (BRT = UTC-3), `03:00 UTC` equivale a `00:00 BRT`.