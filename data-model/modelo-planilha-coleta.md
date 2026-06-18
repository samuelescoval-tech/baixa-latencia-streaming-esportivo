# Modelo de Planilha de Coleta

Este arquivo descreve a estrutura sugerida para coleta de dados em um piloto de baixa latência em transmissões esportivas ao vivo por streaming.

O objetivo da planilha é registrar medições de delay, qualidade, estabilidade, rede, dispositivo e contexto de exibição, permitindo comparar a experiência entre TV conectada, desktop, mobile e telões.

## Objetivo da coleta

A coleta busca transformar uma percepção subjetiva — “a live está atrasada” — em dados minimamente comparáveis.

A planilha deve permitir responder perguntas como:

* qual foi o delay mediano da transmissão?
* o delay variou por dispositivo?
* TV conectada teve comportamento diferente de desktop ou mobile?
* houve buffering crítico?
* a transmissão manteve 1080p60?
* alguma rede, ISP ou região apresentou pior desempenho?
* telões adicionaram atraso local?
* a baixa latência reduziu delay sem comprometer estabilidade?

## Estrutura recomendada da planilha

| Campo              | Tipo         | Descrição                                      | Exemplo                               |
| ------------------ | ------------ | ---------------------------------------------- | ------------------------------------- |
| ID_Medicao         | Texto/Número | Código único da medição                        | 001                                   |
| Data               | Data         | Data da coleta                                 | 2026-06-18                            |
| Hora               | Hora         | Horário da medição                             | 20:35                                 |
| Evento             | Texto        | Nome do evento transmitido                     | Brasil x Argentina                    |
| Canal              | Texto        | Canal ou conta responsável pela transmissão    | Canal parceiro                        |
| Link_Live          | URL          | Link da transmissão                            | https://youtube.com/...               |
| Tipo_Evento        | Texto        | Categoria do evento                            | Futebol, final, amistoso              |
| Momento_Referencia | Texto        | Evento usado para medir o delay                | Gol, apito, replay, mudança de placar |
| Tempo_Referencia   | Hora/Segundo | Momento em que o evento apareceu na referência | 20:35:12                              |
| Tempo_YouTube      | Hora/Segundo | Momento em que o evento apareceu no YouTube    | 20:35:25                              |
| Delay_Segundos     | Número       | Diferença entre YouTube e referência           | 13                                    |
| Dispositivo        | Texto        | Tipo de aparelho usado                         | CTV, desktop, mobile, telão           |
| Modelo_Dispositivo | Texto        | Modelo do aparelho                             | Samsung TV, Android TV, notebook      |
| Sistema_App        | Texto        | Sistema, app ou navegador usado                | Tizen, Android TV, Chrome             |
| Resolucao          | Texto        | Resolução observada                            | 1080p, 720p                           |
| FPS                | Número       | Quadros por segundo                            | 60                                    |
| Codec              | Texto        | Codec informado no player, quando disponível   | H.264, VP9, AV1                       |
| Buffer_Health      | Número       | Buffer informado em segundos                   | 8.5                                   |
| Dropped_Frames     | Número       | Quadros perdidos                               | 25                                    |
| Connection_Speed   | Número       | Velocidade informada pelo player               | 45000 Kbps                            |
| Travamento         | Sim/Não      | Se houve travamento perceptível                | Sim                                   |
| Duracao_Travamento | Número       | Duração do travamento em segundos              | 3                                     |
| Queda_Resolucao    | Sim/Não      | Se houve queda relevante de qualidade          | Não                                   |
| Resolucao_Minima   | Texto        | Menor resolução observada                      | 720p                                  |
| Cidade_UF          | Texto        | Local da medição                               | Barueri/SP                            |
| ISP                | Texto        | Provedor de internet                           | Vivo, Claro, TIM, regional            |
| Tipo_Rede          | Texto        | Tipo de conexão                                | Fibra, cabo, 4G, 5G, rádio            |
| WiFi_Cabo          | Texto        | Meio local de conexão                          | Wi-Fi, cabo                           |
| Download_Mbps      | Número       | Velocidade de download medida                  | 300                                   |
| Upload_Mbps        | Número       | Velocidade de upload medida                    | 150                                   |
| Ping_Ocioso_ms     | Número       | Ping sem carga                                 | 12                                    |
| Ping_Carregado_ms  | Número       | Ping com rede sob carga                        | 80                                    |
| Jitter_ms          | Número       | Variação de latência                           | 8                                     |
| Perda_Pacotes      | Número/%     | Perda de pacotes, se medida                    | 0%                                    |
| Ambiente           | Texto        | Contexto de uso                                | Casa, bar, telão, evento              |
| Cadeia_Exibicao    | Texto        | Equipamentos entre player e tela               | Notebook + HDMI + projetor            |
| Status_CTQ         | Texto        | Resultado da medição                           | Aprovado, Atenção, Reprovado          |
| Observacoes        | Texto        | Comentários adicionais                         | Wi-Fi distante do roteador            |

## Cálculo básico do delay

O delay percebido pode ser calculado assim:

```text
Delay_Segundos = Tempo_YouTube - Tempo_Referencia
```

Exemplo:

```text
Tempo_Referencia = 20:35:12
Tempo_YouTube = 20:35:25

Delay_Segundos = 13 segundos
```

## Classificação sugerida do delay

| Faixa de delay       | Classificação | Interpretação                                        |
| -------------------- | ------------- | ---------------------------------------------------- |
| 1 a 3 segundos       | Excelente     | Próximo da experiência de TV aberta                  |
| 4 a 5 segundos       | Bom           | Dentro da meta técnica do piloto                     |
| 6 a 10 segundos      | Aceitável     | Dentro da meta operacional                           |
| 11 a 20 segundos     | Atenção       | Atraso perceptível para esporte ao vivo              |
| Acima de 20 segundos | Crítico       | Alta chance de spoiler e perda de valor do “ao vivo” |

## Critérios CTQ sugeridos

| CTQ                     | Meta            | Status                                         |
| ----------------------- | --------------- | ---------------------------------------------- |
| Delay mediano           | até 5 segundos  | Aprovado se menor ou igual a 5                 |
| P95 de delay            | até 10 segundos | Aprovado se 95% das medições ficarem até 10    |
| Sessões em 1080p60      | pelo menos 95%  | Aprovado se mantiver qualidade alvo            |
| Buffering crítico       | até 1%          | Aprovado se travamentos forem raros            |
| Queda abaixo de 720p    | 0%              | Reprovado se houver queda crítica              |
| TV/CTV dentro da meta   | pelo menos 90%  | Aprovado se CTV não ficar pior que os demais   |
| Telão sem falha crítica | 100%            | Aprovado se não houver falha grave de exibição |

## Exemplo de linha preenchida

| ID_Medicao | Evento     | Momento_Referencia | Delay_Segundos | Dispositivo | Resolucao | FPS | Travamento | ISP  | Tipo_Rede | Status_CTQ |
| ---------- | ---------- | ------------------ | -------------: | ----------- | --------- | --: | ---------- | ---- | --------- | ---------- |
| 001        | Jogo teste | Gol                |             13 | Smart TV    | 1080p     |  60 | Não        | Vivo | Fibra     | Atenção    |

## Gráficos recomendados a partir da planilha

A partir da planilha, o relatório do piloto pode gerar:

* histograma de delay;
* gráfico de tendência do delay durante a live;
* Pareto de falhas;
* comparação de delay por dispositivo;
* comparação de delay por tipo de rede;
* comparação CTV vs desktop;
* comparação por ISP ou região;
* taxa de sessões em 1080p60;
* taxa de buffering crítico;
* matriz verde/amarelo/vermelho dos CTQs.

## Observação metodológica

Esta planilha não prova causa raiz sozinha.

Ela serve para organizar medições, comparar cenários e indicar onde investigar com mais profundidade.

Para confirmar causa raiz, seria necessário combinar esses dados com informações internas da plataforma, do canal, de CDN/cache, ISP, YouTube Studio, Analytics ou telemetria real por usuário.
