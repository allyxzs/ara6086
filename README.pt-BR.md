# Planejador de Festas e Tradições do Bairro · ARA 6086

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Festas e Tradições do Bairro logo">

**Calendário de festas de rua e do bairro.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Calendário de festas de rua e do bairro. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Fixe primeiro as datas fixas do calendário e depois encaixe as festas móveis.
- Confirme as datas com os organizadores todo ano; a tradição é firme, o horário nem sempre.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60860> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Festas no meu calendário** = `24.0`
- **Já agendadas** = `6.0`
- **Agendadas por mês** = `2.0`
- **Meses à frente** = `6.0`

Saídas:

- **Falta agendar**: `18.0`
- **Necessário por mês**: `3.0`
- **Projeção de agendadas**: `18.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara6086 demo
Neighborhood Festivals & Traditions Planner
{"agent": "ara6086", "name": "Neighborhood Festivals & Traditions Planner", "inputs": [24.0, 6.0, 2.0, 6.0], "result": [18.0, 3.0, 18.0, 25.0]}
$ ./bin/ara6086 calculate 24.0 6.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6086","port":60860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só a `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes fixam os três nos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Respeite o patrimônio, as regras locais e as autorizações; em multidão ou emergência, siga as autoridades locais e ligue para os serviços de emergência. Confirme as datas com os organizadores todo ano; a tradição é firme, o horário nem sempre.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
