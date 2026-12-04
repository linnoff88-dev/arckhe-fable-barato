# fable-barato

[![Seu Fable mais barato](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-fable-barato/guia/index.html)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Fable 5.2 é o modelo mais forte da Anthropic e também o mais caro: cada token de entrada e de saída custa o dobro do Opus. Quem usa o Claude Code pela assinatura gasta o limite do Fable bem mais rápido do que imagina, porque parte do trabalho roda em modelos que você não escolheu. A Anthropic publicou um documento explicando onde está esse gasto e como cortar. Este repositório traz o que o documento diz, o que nós medimos na prática e o **fable-barato**: um kit gratuito que você instala em um minuto no Claude Code.

## 📖 Guia de uso

Guia completo (o documento oficial, as medições e o passo a passo): **https://linnoff88-dev.github.io/arckhe-fable-barato/guia/**

## O que medimos (15/11/2026, Claude Code 2.1.325, pela assinatura, pasta isolada)

| Medição | Resultado |
|---|---|
| Busca de arquivo numa sessão Fable, sem o kit | rodou no **Opus**: US$ 0,05–0,12 por busca |
| A mesma busca com o `Explore.md` do kit | rodou no **Haiku**: US$ 0,002 por busca, **22× a 48× mais barata** (por par de rodadas), a mesma resposta nas 12 rodadas |
| Tarefa pequena: Opus só / Fable só / Fable chefiando ajudantes | US$ 0,19 / 0,46 / 0,83, todos com nota máxima |
| Tarefa grande (20 módulos): os mesmos três jeitos | US$ 0,42 / 0,62 / 1,01, todos com nota máxima |

Os valores são o "equivalente de API" que o Claude Code informa (na assinatura, viram consumo do limite). Dados brutos em [`medicao/resultados/`](medicao/resultados/). As fontes oficiais, com os trechos, estão no guia (seção "O documento").

## O kit

| Arquivo | O que faz |
|---|---|
| `agentes/Explore.md` | Substitui a busca embutida: só leitura, `model: haiku`, `effort: medium` |
| `agentes/revisor-fable.md` | Revisão final no Fable 5.2 (high), só quando você pede "revisão fable" |
| `regras/QUANDO-DIVIDIR.md` | Bloco para o CLAUDE.md: modelo padrão, modelo por tipo de ajudante, quando dividir, briefing de 5 itens |
| `skill/arckhe-fable-barato/SKILL.md` | `/fable-barato status`, `auditar` e `dividir <tarefa>` |
| `auditar/PROMPT.md` | Auditoria do ambiente sem mudar nada (rodar no Fable a cada modelo novo) |
| `instalar.sh` | Instala, reinstala sem duplicar (com backup) e desfaz |
| `medicao/` | Scripts para refazer as medições no seu projeto |

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/arckhe-fable-barato ~/fable-barato` | 🧠 você |
| 2 | Instalar: para todos os projetos, ou só num projeto | `~/arckhe-fable-barato/instalar.sh` ou `cd ~/meu-projeto && ~/arckhe-fable-barato/instalar.sh --projeto` | ⚙️ script |
| 3 | Conferir a busca no Haiku | no Claude Code: peça uma busca, rode `/tasks` e `/fable-barato status` | 🧠 você |
| 4 | Trabalhar no dia a dia | a regra do CLAUDE.md orienta modelo, esforço e quando dividir | 🤖 Claude Code |
| 5 | Decidir se divide uma tarefa grande | `/fable-barato dividir "<tarefa>"` | 🤖 Claude Code |
| 6 | Revisão final de trabalho importante | `revisão fable` | 🤖 Claude Code (Fable) |
| 7 | Auditar a cada modelo novo | `/fable-barato auditar` → responder `aplica` | 🧠 você + 🤖 |
| 8 | Medir (opcional, Linux) | `cd ~/arckhe-fable-barato/medicao && PEDIDO="..." ./medir-explore.sh ~/meu-projeto 3 fable medium` | ⚙️ script |
| 9 | Desfazer | `~/arckhe-fable-barato/instalar.sh --desfazer` (ou `--desfazer --projeto` dentro do projeto) | ⚙️ script |

Testes do kit (nunca tocam o seu `~/.claude`): `bash tests/rodar.sh`.

## Nível 2: maestro-roteador

Para escolher modelo e esforço por tarefa (inclusive de cada ajudante), use o [maestro-roteador](https://github.com/linnoff88-dev/arckhe-maestro-roteador), versão 1.3 com as regras do Fable 5.2.

## Licença

MIT. Grátis no [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-fable-barato/guia/index.html).
