# Arquitetura — Nossa Conquista

## Visão geral

A edição comercial é um aplicativo de planejamento financeiro local para Windows. Um controlador de desktop inicia o servidor web privado e abre o navegador; os usuários não precisam instalar Python para executar a distribuição empacotada. Este documento é uma descrição pública de alto nível e não contém código-fonte.

```mermaid
flowchart TD
    A["Usuário · Windows"] --> B["Controlador de desktop"]
    B --> C["Servidor local · FastAPI / Uvicorn"]
    A --> D["Navegador · HTML / CSS / JavaScript"]
    D <--> C
    C --> E["Rotas e validações"]
    E --> F["Serviços · regras financeiras e planejamento"]
    F --> G["SQLAlchemy · persistência"]
    G --> H[("SQLite · perfil local")]
    F --> I["Relatórios PDF e Excel"]
    F --> J["Backups e restauração"]
    K["Alembic · migrações versionadas"] --> H
```

## Responsabilidades

| Camada | Papel |
|---|---|
| Apresentação | Interface renderizada com Jinja2, estilos responsivos e JavaScript local |
| Rotas | Recebem e validam as solicitações, verificam autenticação e encaminham operações |
| Serviços | Aplicam regras de negócio, valores em centavos e transições de estado |
| Persistência | Modelo relacional, transações e evolução de esquema com SQLAlchemy e Alembic |
| Controle de desktop | Inicialização e encerramento, abertura do navegador e utilitários locais |
| Empacotamento | Inno Setup e runtime Python independente, com dependências fixadas e verificação de integridade |

## Planejamento e patrimônio

O planejamento mantém projeções de depósitos separadas dos lançamentos reais. Uma revisão pode mudar os valores futuros sem registrar dinheiro fictício.

```mermaid
flowchart TD
    A["Meta, prazo e saldo real"] --> B["Calendário de aportes"]
    B --> C["Modelo automático ou personalizado"]
    C --> D["Simulação"]
    D --> E{"Confirmação?"}
    E -->|Não| C
    E -->|Sim| F["Revisão do plano vigente"]
    F --> G["Histórico preservado"]
    H["Registro de movimento real"] --> I["Patrimônio e extrato"]
    I --> A
```

- **Precisão monetária:** valores manipulados em centavos inteiros, com distribuição determinística de diferenças de arredondamento.
- **Coerência:** depósitos passados ou concluídos não são reescritos pela calculadora; aportes parciais mantêm o mínimo já realizado.
- **Revisão explícita:** a simulação é separada da confirmação e a revisão desatualizada é recusada.
- **Rastreabilidade:** histórico de planejamento, movimentações, revisões e campanhas.

## Privacidade e instalação

- O acesso padrão ocorre no computador local; rede doméstica HTTPS é uma opção específica, não uma implantação pública na internet.
- Credenciais individuais são armazenadas com hash de senha, e solicitações autenticadas utilizam sessões e proteções contra CSRF.
- Banco e backups ficam separados dos arquivos do programa e são preservados nos procedimentos de atualização e desinstalação previstos.
- O banco local e os backups não são criptografados pelo aplicativo. O usuário deve proteger o perfil do Windows e as cópias externas.
- O instalador é gerado no Windows e utiliza um conjunto fixado de dependências. Arquivos autorizados são verificados por SHA-256.

## Validação

A suíte automatizada da versão 2.2.0 contém 218 testes aprovados em Linux. Cenários incluem contas, autenticação, calendário, metas, depósitos parciais, alterações concorrentes, campanhas, relatórios e backups. Os testes usam bases temporárias e não reutilizam informações financeiras pessoais.

A homologação nativa completa em Windows 10/11, compatibilidade com antivírus e revisão comercial ainda precisam ser concluídas. A arquitetura e as verificações realizadas não constituem certificação de segurança.

## Versionamento

- **main:** linha de versões estáveis do código.
- **develop:** linha de trabalho para novas funcionalidades.
- **v2.2.0:** marco de versionamento da edição comercial com planejamento personalizado.

O código-fonte é mantido privadamente. Este repositório contém somente documentação e capturas demonstrativas.
