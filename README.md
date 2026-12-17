# Java RPA & API Automation — Sincronização de Dados

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=java&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-Automation-green?style=for-the-badge&logo=selenium&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-API-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> Pipeline de RPA em **Java 21** que lê cursos de uma planilha no Google Sheets, acessa um sistema institucional web via **Selenium WebDriver** (headless), coleta métricas de inscrições e ouvintes e grava os resultados de volta em lote.

> [!NOTE]
> Este repositório é apenas uma **versão pública de demonstração** e não está em uso para execuções reais. A versão operacional roda em um repositório privado separado, com a mesma estrutura e as credenciais reais.

## Principais Recursos

* **Automação headless:** controle do Google Chrome via Selenium WebDriver para ambientes sem interface gráfica.
* **Filtragem e validação de dados:** leitura das colunas configuradas, descarte de registros inválidos, extração de `TurmaId` via regex e validação temporal com `java.time` / `LocalDate` (ignora cursos passados ou que vencem na data atual).
* **Atualização em lote:** envio consolidado via Google Sheets **Batch API**, reduzindo chamadas individuais.
* **Configuração centralizada:** `AutomationConfig` (imutável) valida URL, ID da planilha, aba, caminho das credenciais, login/senha e tempos positivos, com prioridade **`variável de ambiente > .env`**.
* **Observabilidade segura:** logs estruturados com SLF4J + Logback (sem `System.out` e sem vazar senhas ou conteúdo do JSON).
* **Qualidade de build:** Maven com Java 21, UTF-8, JUnit 5, AssertJ, Mockito, JaCoCo, validação de versões Java/Maven e análise opcional de vulnerabilidades com OWASP Dependency-Check.

## Arquitetura

```text
Google Sheets (leitura e filtro de cursos)
     │
     ▼
Automation (carrega/valida config e orquestra o fluxo)
     │
     ▼
SistemaNavegador / Selenium (login headless e coleta de indicadores)
     │
     ▼
GoogleSheetsService (atualização em lote via Batch API)
```

O processo encerra sempre fechando o navegador e removendo credenciais temporárias (no GitHub Actions).

### Estrutura do Projeto

```text
├── .github/workflows/
│   └── automation.yml              # Execução manual no GitHub Actions
├── src/
│   ├── main/
│   │   ├── java/com/rpa/api/automation/
│   │   │   ├── Automation.java            # Ponto de entrada e orquestração
│   │   │   ├── AutomationConfig.java      # Leitura e validação de configurações
│   │   │   ├── CursoModel.java            # Modelo de dados do curso
│   │   │   ├── GoogleSheetsService.java   # Integração com Google Sheets API
│   │   │   └── SistemaNavegador.java      # Automação web com Selenium
│   │   └── resources/
│   │       └── logback.xml                # Configuração de logs
│   └── test/java/com/rpa/api/automation/
│       └── AutomationConfigTest.java      # Testes de validação da configuração
├── .env.example                    # Modelo de configuração local
├── .gitignore                      # Ignora arquivos sensíveis e artefatos
├── pom.xml                         # Dependências, build e plugins Maven
└── README.md
```

## Configuração e Segurança

### Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
|---|:---:|:---:|---|
| `URL_SISTEMA` | Sim | — | URL base do sistema institucional |
| `SPREADSHEET_ID` | Sim | — | ID da planilha no Google Sheets |
| `NOME_ABA` | Sim | — | Nome da aba utilizada |
| `GOOGLE_CREDENTIALS_PATH` | Sim | — | Caminho do JSON de credenciais Google (uso local) |
| `USUARIO_LOGIN` | Sim | — | Usuário do sistema institucional |
| `SENHA_LOGIN` | Sim | — | Senha do sistema institucional |
| `TEMPO_ESPERA_SEGUNDOS` | Não | `15` | Timeout padrão de espera do navegador |
| `TEMPO_ESPERA_LOGIN_SEGUNDOS` | Não | `60` | Timeout máximo para o login |

### Boas práticas no GitHub Actions

* Armazene **todas** as variáveis em **GitHub Secrets** — incluindo `GOOGLE_CREDENTIALS_JSON` (conteúdo do JSON), `URL_SISTEMA`, `SPREADSHEET_ID`, `NOME_ABA`, `USUARIO_LOGIN`, `SENHA_LOGIN` e os tempos.
* Nenhuma credencial precisa ser digitada na interface ao disparar o workflow; tudo é injetado via variáveis de ambiente.
* O JSON do Google é gravado apenas em arquivo temporário no runner e removido ao final, inclusive em caso de falha.
* O workflow opera com permissões mínimas, timeout e bloqueio contra execuções simultâneas. Restrinja o disparo a operadores confiáveis e, em produção, prefira um GitHub Environment protegido.

> [!WARNING]
> Nunca faça commit de `.env`, arquivos JSON de credenciais, senhas ou logs com dados sensíveis.

## Como Executar

### Localmente

**Pré-requisitos:** Java 21, Maven 3.9+, Google Chrome, acesso à planilha e ao sistema institucional e credencial Google com permissão na planilha.

1. Copie `.env.example` para `.env` e preencha seus valores (mantenha o JSON do Google fora do versionamento):

   ```dotenv
   URL_SISTEMA=https://seu-sistema.example.com/
   SPREADSHEET_ID=seu_spreadsheet_id
   NOME_ABA=NomeDaAba
   GOOGLE_CREDENTIALS_PATH=credentials/google-credentials.json

   USUARIO_LOGIN=seu_usuario
   SENHA_LOGIN=sua_senha

   TEMPO_ESPERA_SEGUNDOS=15
   TEMPO_ESPERA_LOGIN_SEGUNDOS=60
   ```

2. Valide e execute:

   ```bash
   mvn -B -ntp clean verify
   mvn -B -ntp exec:java -Dexec.mainClass="com.rpa.api.automation.Automation"
   ```

### GitHub Actions

O workflow fica em `.github/workflows/automation.yml` e executa:
`Checkout → Java 21 → Arquivo temporário de credenciais → mvn clean verify → Execução headless → Limpeza`.

1. Abra a aba **Actions** do repositório.
2. Selecione **RPA - Cloud Execution**.
3. Clique em **Run workflow** e confirme (não há campos para preencher; tudo vem dos Secrets).

> [!TIP]
> Na primeira execução, teste com poucos registros ou em uma cópia controlada da planilha.

### Agendamento automático (opcional)

Por padrão, o workflow roda apenas via disparo manual (`workflow_dispatch`). Para agendar execuções automáticas, adicione o bloco `schedule` em `.github/workflows/automation.yml`:

```yaml
on:
  workflow_dispatch:
  schedule:
    - cron: "0 11 * * 1-5" # Seg. a sex. às 08:00 (horário de Brasília, UTC-3)
```

O GitHub Actions interpreta o `cron` sempre em **UTC** (para Brasília, some 3 horas). Manter `workflow_dispatch` permite continuar disparando manualmente quando necessário.

## Testes e Build

```bash
# Limpeza, compilação, testes e relatório de cobertura (JaCoCo)
mvn -B -ntp clean verify

# Apenas testes unitários
mvn -B -ntp test

# Análise de vulnerabilidades das dependências (OWASP — a 1ª execução é mais lenta)
mvn -B -ntp verify -Ddependency-check.skip=false
```

## Próximos Passos

* Processamento parcial com retomada após falhas e status individual por curso.
* Retry com backoff para chamadas externas.
* Seletores mais estáveis ou padrão Page Objects.
* Modo `dry-run` para testes sem alterar a planilha.
* Autenticação Google sem chave JSON permanente.
* Expansão dos testes (parsing da planilha e processamento de cursos).
* Relatórios operacionais por execução.

## Contato

* **Email:** jorge.paiv4@gmail.com
* **LinkedIn:** [Jorge Henrique](https://www.linkedin.com/in/jorge-henrique-16b567263/)
