# Baixa Latência em Streaming Esportivo

Estudo técnico e proposta de projeto piloto para diagnosticar e reduzir a latência percebida em transmissões esportivas ao vivo por streaming, com foco em YouTube Brasil, TV conectada, qualidade 1080p60, estabilidade e experiência do espectador.

## Sobre o projeto

Este repositório apresenta um estudo preliminar sobre o problema de delay em transmissões esportivas ao vivo. A proposta parte de uma dor comum do público: em eventos como futebol, poucos segundos de atraso podem fazer o espectador ouvir o gol pelo vizinho, receber uma notificação no celular ou ver comentários nas redes sociais antes de assistir ao lance na própria transmissão.

O projeto não busca apontar culpados nem afirmar causa raiz sem dados internos. A premissa é que a latência nasce de uma cadeia complexa, envolvendo produção, encoder, ingestão, transcodificação, CDN/cache, ISP, rede local, player, buffer, dispositivo e tela final.

A proposta foi organizada como um projeto piloto de diagnóstico e validação, com base em princípios de Lean Six Sigma/DMAIC.

## Objetivo

Propor um modelo de piloto controlado para medir, comparar e validar oportunidades de redução de latência em transmissões esportivas ao vivo, sem comprometer qualidade, estabilidade ou experiência em TV conectada.

## Problema observado

Em transmissões esportivas ao vivo por streaming, é comum que o espectador perceba atraso em relação à TV aberta, notificações, redes sociais ou outras fontes em tempo real.

Esse atraso se torna mais crítico em momentos como:

* gols;
* pênaltis;
* decisões de arbitragem;
* finais;
* disputas de título;
* transmissões em ambientes coletivos;
* uso de telões;
* consumo simultâneo com redes sociais.

A dor do usuário pode ser resumida em:

> Quero ver o gol no mesmo momento em que o jogo acontece, sem spoiler e sem travar.

## Hipóteses principais

O projeto considera que o delay pode ser influenciado por múltiplos fatores:

* buffer do player;
* configuração da live;
* modo de baixa latência ou ultra baixa latência;
* CDN/cache;
* ISP e última milha;
* rede local do usuário;
* TV conectada e dispositivos de sala;
* qualidade 1080p60;
* encoder e origem da transmissão;
* ambientes com telões ou public viewing.

Essas hipóteses não são tratadas como causa raiz comprovada. Elas precisam ser validadas por coleta real de dados.

## Metas propostas para o piloto

| Indicador               | Meta inicial    |
| ----------------------- | --------------- |
| Delay mediano           | até 5 segundos  |
| P95 de delay            | até 10 segundos |
| Sessões em 1080p60      | pelo menos 95%  |
| Buffering crítico       | até 1%          |
| TV/CTV dentro da meta   | pelo menos 90%  |
| Queda abaixo de 720p    | 0%              |
| Telão sem falha crítica | 100%            |

O objetivo não é reduzir a latência a qualquer custo. O foco é encontrar equilíbrio entre baixa latência, estabilidade, qualidade e escala.

## Metodologia

O estudo utiliza uma adaptação da lógica DMAIC:

| Fase    | Aplicação no projeto                                              |
| ------- | ----------------------------------------------------------------- |
| Define  | Definição do problema, escopo, público afetado e CTQs             |
| Measure | Levantamento de benchmarks, dados públicos e métricas necessárias |
| Analyze | Organização de hipóteses, causas prováveis e lacunas de dados     |
| Improve | Proposta de piloto, ações de melhoria e modelos de aplicação      |
| Control | Plano de controle, KPIs, critérios de sucesso e continuidade      |

## Modelos de aplicação

O piloto pode ser aplicado em três níveis:

| Modelo   | Descrição                             | Uso recomendado                                   |
| -------- | ------------------------------------- | ------------------------------------------------- |
| Modelo A | Piloto observacional independente     | Estudo exploratório e portfólio                   |
| Modelo B | Piloto com canal parceiro             | Melhor equilíbrio entre custo e dados reais       |
| Modelo C | Piloto com YouTube/Google e parceiros | Validação mais completa e possibilidade de escala |

A recomendação inicial é começar pelo Modelo B, com um canal parceiro e evento controlado.

## Estrutura do repositório

```text
baixa-latencia-streaming-esportivo/
│
├── README.md
├── docs/
│   ├── projeto-piloto-hibrido.pdf
│   ├── resumo-executivo.pdf
│   └── apresentacao.pdf
│
├── data-model/
│   └── modelo-planilha-coleta.md
│
├── references/
│   └── fontes.md
│
└── LICENSE
```

## Roteiro de leitura

1. [Resumo executivo](docs/resumo-executivo.pdf).
2. [Projeto piloto completo](docs/projeto-piloto-hibrido.pdf).
3. [Apresentação](docs/apresentacao.pdf).
4. [Modelo de coleta de dados](data-model/modelo-planilha-coleta.md).
5. [Fontes e referências](references/fontes.md).

Consulte também o [índice de documentos](docs/README.md) e a [licença](LICENSE).
O material é um estudo e uma proposta de piloto; não há aplicação para instalar.

## Documentos

A pasta `docs/` contém os materiais principais do projeto:

* `projeto-piloto-hibrido.pdf`: versão completa e visual do projeto piloto;
* `resumo-executivo.pdf`: resumo para apresentação rápida;
* `apresentacao.pdf`: versão em slides para leitura executiva.

## Modelo de dados

A pasta `data-model/` contém a proposta de campos para coleta de dados em um piloto real, incluindo informações sobre dispositivo, rede, ISP, resolução, delay, buffering, dropped frames e observações do ambiente de exibição.

## Fontes

A pasta `references/` reúne as fontes-base usadas no estudo, incluindo documentação do YouTube, benchmarks públicos, referências sobre CDN/cache, TV conectada e infraestrutura de internet.

## Limitações

Este projeto é um estudo técnico preliminar. Ele não possui acesso a dados internos do YouTube, de canais parceiros, CDNs, ISPs ou telemetria real por usuário.

Por isso, o projeto não afirma causa raiz comprovada. Ele propõe hipóteses, métricas e um modelo de piloto para validação.

## Status

Projeto piloto em fase de estruturação como material de portfólio e proposta técnica preliminar.

## Autor

Samuel Santos
GitHub: `samuelescoval-tech`
LinkedIn: `samuelsantos-tech`
