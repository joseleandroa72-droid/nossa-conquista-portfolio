# Nossa Conquista
**Um sonho. Um plano. Uma conquista.**

Aplicativo de planejamento financeiro pessoal e familiar para Windows, desenvolvido para transformar metas de longo prazo em um plano de aportes que se adapta à realidade de cada pessoa.

**Edição comercial · v2.2.0 · Candidata à distribuição**

![Visão geral do Nossa Conquista com patrimônio, meta, contribuições e evolução.](assets/painel.png)

*Captura da aplicação real em ambiente isolado; todos os valores e perfis são fictícios.*

## O problema

Guardar dinheiro para um objetivo não é apenas dividir um valor por meses. A renda pode variar, imprevistos acontecem e cada pessoa de uma família pode contribuir em ritmos diferentes. O Nossa Conquista reúne planejamento, registro financeiro e acompanhamento do progresso em um único espaço.

## Principais funcionalidades

| Módulo | Recursos |
|---|---|
| Patrimônio e extrato | Contas, aportes planejados ou extras, retiradas, rendimentos, transferências e comprovantes |
| Planejamento | Calendário, frequência semanal, mensal ou duas vezes por mês, valores parciais, antecipações e mudanças de data |
| Metas | Modelos equilibrado, progressivo, personalizado ou fixo, simulação de revisões, prorrogação e histórico original |
| Jornada | Conquistas proporcionais à meta, retrospectivas, diário e campanhas |
| Uso individual ou familiar | Credenciais individuais e patrimônio compartilhado no mesmo espaço |
| Relatórios e manutenção | PDF, Excel, backups, restauração, verificação de integridade e auditoria |
| Experiência Windows | Instalador gráfico, inicialização do servidor local, abertura do navegador, atalhos e manutenção pelo controlador |

O aplicativo **organiza registros informados pelo usuário**. Não movimenta dinheiro nem se conecta automaticamente a contas bancárias.

## Demonstração

### Cada meta, no seu ritmo

Escolha um modelo automático ou defina quanto deseja guardar em cada mês e em cada data. A calculadora acompanha o valor planejado e a diferença que ainda falta distribuir. O plano pode ficar abaixo da meta: o usuário decide quando e como ajustar.

![Calculadora de planejamento personalizado com valores distribuídos por mês e por data.](assets/planejamento.png)

Previsões não alteram o patrimônio real. As revisões exigem confirmação; depósitos realizados e o histórico original são preservados.

### Acompanhe o calendário

![Calendário financeiro da aplicação.](assets/calendario.png)

### Uma interface que acompanha a rotina

<table>
  <tr>
    <td width="72%" valign="top"><img src="assets/acesso.png" alt="Tela de acesso da aplicação" width="100%"><br>Login e primeiro acesso</td>
    <td width="28%" valign="top"><img src="assets/celular.png" alt="Calculadora em tela estreita" width="100%"><br>Interface responsiva</td>
  </tr>
</table>

*As imagens usam exclusivamente um cenário demonstrativo, sem dados de clientes.*

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Dados | SQLite, SQLAlchemy, Alembic |
| Frontend | Jinja2, HTML, CSS, JavaScript |
| Documentos | OpenPyXL, ReportLab |
| Distribuição | Inno Setup, runtime Python privado, dependências fixadas para Windows x64 |
| Engenharia | Git, versionamento semântico, testes de unidade, integração e regressão |

## Arquitetura

O programa utiliza um servidor local e uma interface acessada pelo navegador. Regras financeiras ficam separadas da apresentação e da persistência. Os cálculos monetários usam centavos inteiros, e as mudanças no esquema do banco são gerenciadas por migrações versionadas.

[Conheça a arquitetura e as decisões de engenharia →](docs/ARQUITETURA.md)

## Qualidade e evolução

- **218 testes automatizados aprovados** na regressão da v2.2.0, executada em ambiente Linux com as dependências fixadas.
- **155 arquivos** do programa conferidos por SHA-256 na preparação do instalador e na inclusão no Git.
- **35 dependências empacotadas** no conjunto offline, com hashes conferidos.
- Windows 10: o responsável relatou instalação, reinstalação, uso sem Python no PATH e preservação do patrimônio na v2.1.2; os testes funcionais da calculadora v2.2.0 foram aprovados.
- Interface responsiva testada no navegador, incluindo o planejamento personalizado.
- Homologação adicional de segurança, Windows 11, antivírus e revisão jurídica ainda pendentes.

[Histórico público das versões →](docs/CHANGELOG.md)

## Sobre este repositório

Este espaço apresenta o **portfólio técnico** do Nossa Conquista. O código-fonte da edição comercial permanece em repositório privado. Não estão disponíveis aqui o instalador, bancos de dados, backups, credenciais, arquivos de clientes nem as bibliotecas de distribuição.

**Responsável pelo projeto:** [joseleandroa72-droid](https://github.com/joseleandroa72-droid).

O material é uma apresentação do produto, não uma oferta de compra ou autorização de uso do código-fonte. Os componentes de terceiros mantêm suas próprias condições de licenciamento.
