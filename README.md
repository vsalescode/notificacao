# Agendador de Tarefas: serviço de notificação

Microsserviço que envia os lembretes por e-mail do [Agendador de Tarefas](https://github.com/vsalescode/bff-agendador-tarefas). Recebe os dados da tarefa, monta um e-mail em HTML com Thymeleaf e envia por SMTP.

## Funcionalidades

- Envio de e-mail em HTML a partir de um template Thymeleaf
- Remetente e nome do remetente configuráveis
- SMTP com autenticação e STARTTLS, com timeouts de conexão, leitura e escrita

## Tecnologias

Java 17, Spring Boot 4, Spring Mail, Thymeleaf, Lombok e Gradle.

## Rodando localmente

Pré-requisitos: Java 17 e uma conta SMTP. No Gmail, use uma [senha de app](https://support.google.com/accounts/answer/185833).

```powershell
git clone https://github.com/vsalescode/notificacao.git
cd notificacao
.\gradlew.bat bootRun
```

O serviço sobe na porta `8082`. O SMTP é configurado por variáveis de ambiente:

| Variável | Padrão | Uso |
|---|---|---|
| `MAIL_HOST` | `smtp.gmail.com` | Servidor SMTP |
| `MAIL_USERNAME` | vazio | Conta que envia os e-mails |
| `MAIL_PASSWORD` | vazio | Senha da conta (no Gmail, a senha de app) |
| `MAIL_REMETENTE` | vazio | Endereço que aparece como remetente |

```powershell
$env:MAIL_USERNAME = "voce@gmail.com"
$env:MAIL_PASSWORD = "sua-senha-de-app"
$env:MAIL_REMETENTE = "voce@gmail.com"
.\gradlew.bat bootRun
```

## Uso

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/email` | Envia o lembrete da tarefa para `emailUsuario` |

```powershell
Invoke-RestMethod -Method Post http://localhost:8082/email -ContentType 'application/json' -Body '{
  "id": "6612f0c2a1b2c3d4e5f60718",
  "nomeTarefa": "Reunião",
  "descricao": "Revisar sprint",
  "emailUsuario": "ana@exemplo.com",
  "dataEvento": "20-12-2026 14:30:00",
  "statusNotificacaoEnum": "PENDENTE"
}'
```

O template fica em `src/main/resources/templates/notificacao.html` e recebe `nomeTarefa`, `descricao`, `dataEvento`, `statusNotificacaoEnum`, `emailUsuario` e `id`.

## Testes

Ainda não há testes automatizados. O CI no GitHub Actions compila o projeto em cada pull request para a `master`.

## Decisões de projeto

- **Serviço isolado para e-mail:** trocar o provedor ou o canal (por exemplo, SMS) não afeta os outros serviços.
- **Template fora do código:** o HTML do e-mail fica em um arquivo Thymeleaf e pode mudar sem mexer em Java.

## Limitações e próximos passos

- Testes automatizados, com um servidor SMTP falso
- Consumir uma fila de mensagens em vez de receber chamadas HTTP síncronas
