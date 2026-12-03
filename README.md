<p align="center">
  <img src="frontend/public/favicon.svg" alt="Ícone do SupportFlow" width="64" height="64">
</p>

<h1 align="center">SupportFlow</h1>

<p align="center">
  Gestão operacional de suporte técnico em um só lugar, do registro do atendimento à análise de problemas recorrentes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-13-FF2D20?style=flat&logo=laravel&logoColor=white" alt="Laravel 13">
  <img src="https://img.shields.io/badge/Vue.js-3-35495E?style=flat&logo=vuedotjs&logoColor=4FC08D" alt="Vue.js 3">
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL 8.4">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite 8">
</p>

---

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Principais funcionalidades](#principais-funcionalidades)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Arquitetura do sistema](#arquitetura-do-sistema)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Instalação e configuração](#instalação-e-configuração)
- [Qualidade e testes](#qualidade-e-testes)
- [Documentação complementar](#documentação-complementar)

## Sobre o projeto

O **SupportFlow** centraliza informações da rotina operacional de equipes de suporte técnico. O projeto nasceu para uso individual e reúne o histórico de atendimentos, as ações pendentes e os retornos programados em uma interface em português brasileiro.

Quando informações ficam espalhadas entre conversas e anotações, fica mais difícil retomar um caso, acompanhar um encaminhamento ou perceber que o mesmo problema voltou a ocorrer. O SupportFlow reúne esses registros e usa os vínculos entre atendimentos, sistemas e classificações para dar continuidade aos casos e identificar recorrências.

## Principais funcionalidades

### Operação diária

| Módulo                                    | O que permite fazer                                                                                                                                                                          |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard operacional**                 | Consultar indicadores da rotina, atendimentos recentes, pendências em atraso e lembretes de hoje, atrasados e futuros.                                                                       |
| **Atendimentos**                          | Registrar, filtrar, editar e acompanhar casos por situação. No encerramento, é possível registrar a solução e como ela foi confirmada.                                                       |
| **Pendências**                            | Acompanhar ações com prazo opcional, vinculadas a um atendimento ou avulsas, e registrar sua conclusão. O encerramento de um atendimento com pendências abertas exige confirmação explícita. |
| **Lembretes e retornos**                  | Agendar e concluir lembretes internos de acompanhamento, com vínculo opcional a um atendimento.                                                                                              |
| **Histórico e atendimentos relacionados** | Vincular um novo contato a um atendimento anterior sobre o mesmo problema. Cada registro mantém sua própria situação e seu próprio encerramento.                                             |
| **Base de conhecimento**                  | Consultar e registrar problemas recorrentes e procedimentos de resolução, com associação opcional a um sistema.                                                                              |

### Cadastros e classificação

| Módulo                                 | O que permite fazer                                                                                                                      |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Clientes e contatos**                | Manter cadastros independentes para identificar quem entrou em contato e qual cliente está relacionado ao atendimento, quando aplicável. |
| **Sistemas**                           | Cadastrar e desativar sistemas atendidos, preservando as referências no histórico.                                                       |
| **Categorias e subcategorias**         | Classificar um atendimento por categoria e múltiplas subcategorias, conforme as associações disponíveis para o sistema.                  |
| **Identificação e histórico veicular** | Cadastrar veículos por placa, marca, modelo e linha, vinculá-los a atendimentos e consultar o histórico filtrável de cada veículo.       |

### Métricas e relatórios

| Módulo                                  | O que permite fazer                                                                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Métricas e indicadores**              | Filtrar atendimentos, acompanhar a evolução mensal, comparar volumes por sistema e classificação e consultar indicadores de recorrência veicular. |
| **Relatório estatístico configurável**  | Selecionar seções, indicadores e agrupamentos do PDF com base nos filtros aplicados, com opção de pré-visualização.                               |
| **Relatório analítico de atendimentos** | Selecionar registros e campos, configurar agrupamento e paginação e pré-visualizar o PDF com os detalhes dos casos.                               |
| **Exportações**                         | Baixar métricas em PDF ou Excel (`.xlsx`) e gerar em PDF o relatório analítico ou a ficha de um atendimento individual.                           |

## Tecnologias utilizadas

As versões das dependências vêm dos arquivos de bloqueio do repositório. A versão do PHP é a usada no fluxo de integração contínua, e a do MySQL corresponde à série registrada no guia do banco de dados.

| Responsabilidade          | Tecnologias                                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Backend**               | PHP 8.5, Laravel 13.37.0 e Eloquent                                                                                         |
| **Frontend operacional**  | Vue 3.5.44, Vue Router 5.4.0, JavaScript e CSS                                                                              |
| **Banco de dados**        | MySQL 8.4 no ambiente local documentado, SQLite em memória nos testes automatizados do backend                              |
| **Ferramentas de build**  | Composer 2 e npm para dependências, Vite 8.3.5 em `frontend/` e Vite Plus 0.3.0 na raiz                                     |
| **Geração de relatórios** | Blade e Dompdf 3.1.6 para PDF, PhpSpreadsheet 5.12.0 para Excel                                                             |
| **Testes automatizados**  | Pest 5.3.3 e PHPUnit 13.4.3 no backend, Vitest 4.1.11, Vue Test Utils 2.5.1 e jsdom 30.1.3 no frontend                      |
| **Qualidade de código**   | PHPStan 2.3.1 com Larastan 3.13.0, Laravel Pint 1.32.1, Prettier 3.9.6, `vue-tsc` 2.2.12 e verificação do Vite Plus na raiz |

## Arquitetura do sistema

O Laravel fica na raiz do repositório e expõe a API REST em `/api`. A interface operacional é uma aplicação de página única em `frontend/`. Ela usa o Vue Router para navegação e um cliente HTTP com `fetch`. Em desenvolvimento, o Vite encaminha as chamadas de `/api` ao Laravel em `127.0.0.1:8000`.

```mermaid
flowchart LR
    UI["Navegador · SPA Vue"]
    API["Laravel · API REST"]
    DB[(MySQL)]
    REPORTS["Serviços de relatórios"]

    UI -->|Requisições HTTP em /api| API
    API -->|JSON ou arquivo para download| UI
    API -->|Eloquent| DB
    API --> REPORTS
    REPORTS -->|Consultas de dados| DB
    REPORTS -->|PDF ou XLSX| API
```

Os controladores coordenam as requisições, os `FormRequest` validam as entradas e os recursos da API formatam as respostas JSON. As ações concentram operações como a gravação e a classificação de atendimentos. O Eloquent mapeia os relacionamentos, as migrations definem o esquema e os serviços de relatórios preparam os dados e os arquivos exportados. A rota web do Laravel renderiza a página inicial do starter kit Vue com Inertia.

### Validação e segurança

- A API valida campos, referências e regras de negócio, incluindo a compatibilidade da classificação com o sistema e a prevenção de ciclos entre atendimentos relacionados.
- Chaves estrangeiras preservam a integridade dos vínculos. A gravação de atendimentos usa transações para manter o registro e suas classificações consistentes.
- As respostas das exportações usam `Cache-Control: private, no-store` e `X-Content-Type-Options: nosniff`.
- As rotas da API aceitam requisições sem autenticação. O uso previsto para a configuração atual é local.

## Estrutura do projeto

```text
supportflow/
├── app/
│   ├── Actions/            # Operações e regras de negócio
│   ├── Http/               # Controladores, validação e respostas da API
│   ├── Models/             # Entidades e relacionamentos do Eloquent
│   └── Services/           # Métricas e geração de relatórios
├── database/
│   ├── migrations/        # Esquema e evolução do banco
│   └── seeders/            # Catálogos e cargas de demonstração e teste
├── docs/                   # Guias técnicos e roteiros de validação
├── frontend/
│   ├── public/             # Arquivos estáticos da interface
│   └── src/                # Telas, componentes, rotas, cliente HTTP e testes
├── resources/views/reports/ # Modelos Blade dos relatórios
├── routes/                  # Rotas web e da API
└── tests/                   # Testes e utilitários de validação do backend
```

## Instalação e configuração

### Pré-requisitos

- Git, PHP 8.5 e Composer 2. Habilite o PDO para MySQL (`pdo_mysql`) e as extensões exigidas pelo `composer.lock`, incluindo DOM, GD, Mbstring e Zip. Para os testes do backend, habilite também `pdo_sqlite`.
- Node.js 22.22.2 ou posterior na série 22, com npm. Essa versão atende aos requisitos do frontend e do jsdom registrados no arquivo de bloqueio.
- MySQL 8.4 em execução e acesso a um banco de desenvolvimento.

Os comandos a seguir usam PowerShell no Windows.

### 1. Clonar e configurar o backend

Informe a URL de clonagem fornecida pelo repositório ao executar o primeiro comando.

```powershell
$repositorio = Read-Host 'URL de clonagem do SupportFlow'
git clone $repositorio supportflow
Set-Location supportflow
composer install

if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
    php artisan key:generate
}
```

Se já houver um `.env` com `APP_KEY` vazia, execute `php artisan key:generate`. Crie um banco MySQL vazio chamado `supportflow` ou escolha outro nome e ajuste o `.env` com os dados do seu ambiente.

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=supportflow
DB_USERNAME=seu_usuario_local
DB_PASSWORD=sua_senha_local
```

### 2. Aplicar migrations e carregar dados opcionais

Na raiz do projeto, aplique as migrations.

```powershell
php artisan migrate
```

Para importar o catálogo de marcas em um banco novo, execute o primeiro seeder abaixo. Para explorar os fluxos com dados fictícios em um banco de desenvolvimento, execute também o segundo, depois do catálogo.

```powershell
php artisan db:seed --class=VehicleBrandSeeder
php artisan db:seed --class=SupportFlowCommercialDemoSeeder
```

### 3. Iniciar a API e a interface

Na raiz, inicie o servidor da API.

```powershell
php artisan serve --host=127.0.0.1 --port=8000
```

Em outro terminal, a partir da raiz, instale as dependências da interface e inicie o Vite.

```powershell
Set-Location frontend
npm.cmd ci
npm.cmd run dev
```

Abra a URL indicada pelo Vite, normalmente `http://localhost:5173`. O navegador faz as chamadas em `/api`, e o Vite as encaminha ao Laravel pelo proxy definido em `frontend/vite.config.js`.

### 4. Gerar o build de produção

Com as dependências já instaladas, gere o build dentro de `frontend/`.

```powershell
npm.cmd run build
```

O build da interface fica em `frontend/dist/`. Para servi-lo, configure o servidor para encaminhar `/api` ao Laravel e servir `index.html` nas rotas da SPA. Para compilar os assets da página Inertia e executar as verificações do starter kit, use `npm.cmd ci` e `npm.cmd run build` na raiz do repositório.

## Qualidade e testes

| Escopo                                                                            | Diretório                                        | Comando                                                                                              |
| --------------------------------------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Testes do Laravel com Pest e SQLite em memória                                    | Raiz                                             | `php artisan test`                                                                                   |
| Análise estática do PHP com PHPStan e Larastan                                    | Raiz                                             | `composer types:check`                                                                               |
| Verificação de formatação PHP com Pint                                            | Raiz                                             | `composer lint:check`                                                                                |
| Verificações do Vite Plus e tipos do starter kit, análise PHP e testes do backend | Raiz, com as dependências npm da raiz instaladas | `composer ci:check`                                                                                  |
| Testes de componentes e fluxos da interface                                       | `frontend/`                                      | `npm.cmd run test:unit -- --run`                                                                     |
| Verificação de formatação da interface e de suas configurações                    | `frontend/`                                      | `npm.cmd exec prettier -- --check src/ vite.config.js vite.qa.config.js vitest.config.js index.html` |

Os testes do backend exercitam a API, os relacionamentos, as regras de encerramento e os relatórios. Os do frontend cobrem formulários, filtros, fluxos de navegação e downloads. A integração contínua no GitHub Actions valida as migrations em SQLite, compila os dois projetos JavaScript e roda as verificações e suítes automatizadas. Para validação no navegador com uma base descartável, consulte o [roteiro de validação funcional](docs/validation.md).

## Documentação complementar

| Tema                              | Guias                                                                                                                                                                                                                                                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Arquitetura e integração**      | [API REST](docs/api.md) · [Frontend](docs/frontend.md) · [Banco de dados](docs/database.md)                                                                                                                                                                                                                                           |
| **Cadastros e regras de negócio** | [CPF e CNPJ no cadastro de clientes](docs/customer-document.md) · [Categorias e subcategorias](docs/problem-categories.md) · [Classificação de atendimentos](docs/ticket-classification.md) · [Múltiplas subcategorias](docs/ticket-multiple-subcategories.md) · [Identificação e histórico veicular](docs/vehicle-identification.md) |
| **Métricas e relatórios**         | [Aba Métricas](docs/dashboard-metrics.md) · [Indicadores e filtros](docs/ticket-metrics.md) · [Relatórios estatísticos](docs/statistical-reports.md) · [Relatório analítico](docs/analytical-ticket-report.md) · [PDF individual](docs/ticket-pdf-export.md)                                                                          |
| **Dados fictícios**               | [Demonstração comercial](docs/commercial-demo-data.md) · [Dados de validação](docs/demo-data.md)                                                                                                                                                                                                                                      |
| **Qualidade e validação**         | [Integração contínua](docs/ci.md) · [Validação funcional](docs/validation.md) · [Auditoria do PDF estatístico](docs/statistical-reports-validation.md) · [Auditoria do relatório analítico](docs/analytical-ticket-report-audit.md)                                                                                                   |
