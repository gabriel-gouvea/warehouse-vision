# Warehouse Vision

Sistema web para visualizar a ocupação de armazéns: indicadores, mapa 2D, mapa 3D e relatório de estoque a partir de uma planilha Excel.

**[Testar online](https://gabrielgouvea2.github.io/warehouse-vision/)** (acesso: `admin` ou `viewer`, senha `demo1234`)

> Versão de demonstração. Todos os galpões, clientes, produtos, lotes e quantidades são fictícios.

![Dashboard](prints/dashboard.png)

## O problema

Em uma planilha de estoque é difícil enxergar onde há espaço livre, quais corredores estão cheios e quais posições estão bloqueadas. O Warehouse Vision transforma essa planilha em uma visão clara do armazém.

## Funcionalidades

- **Dashboard:** ocupação, toneladas e posições livres por galpão
- **Mapa 2D:** ocupação por corredor, posição e nível, com busca e zoom
- **Mapa 3D:** porta-paletes navegável, com destaque para itens bloqueados ou vencidos
- **Relatório:** busca e filtros por galpão e grupo
- **Importação de Excel:** atualiza todas as telas a partir de uma planilha
- **Exportação:** CSV e JSON
- **Perfis:** administrador e visualizador
- **Temas:** claro e escuro

![Mapa 3D](prints/mapa-3d.png)
![Mapa 2D](prints/mapa-2d.png)
![Relatório](prints/relatorio.png)

## Como usar

Acesse a [versão online](https://gabrielgouvea2.github.io/warehouse-vision/) ou baixe o repositório e abra o `index.html` no navegador, com internet (as bibliotecas vêm de CDN).

Acesso de demonstração: `admin` ou `viewer`, senha `demo1234`.

### Formato da planilha

| Aba | Colunas obrigatórias |
|---|---|
| Relatório | `ENDERECO`, `DESCRICAO`, `NOME_GRUPO`, `QUANTIDADE` |
| Resumo (opcional) | `GALPAO`, `POSICOES` |

O endereço segue o padrão `Galpão Corredor Posição.Nível`, por exemplo `G1 1 001.01`.

## Tecnologias

HTML, CSS e JavaScript puro, com Chart.js (gráficos), Three.js (3D), SheetJS (leitura de Excel) e IndexedDB (dados salvos no navegador).

## Próximos passos

Esta versão de demonstração roda direto no navegador, sem instalação. A evolução planejada para uso em uma operação real:

- Autenticação e banco de dados em servidor (o login atual é demonstrativo)
- Análise do histórico de ocupação
- Mapa de calor de ocupação e bloqueios
- Alertas configuráveis

## Sobre o desenvolvimento

Protótipo funcional que idealizei a partir da minha vivência em logística e desenvolvi com apoio de IA.
