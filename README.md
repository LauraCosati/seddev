# Projeto Final de PCP — Simulação de Processos Administrativos no SEDDEV

> **Disciplina:** Planejamento e Controle da Produção — Universidade de Brasília (UnB/FT)  
> **Repositório:** [LauraCosati/seddev](https://github.com/LauraCosati/seddev)  
> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LauraCosati/seddev/blob/master/projeto_pcp_seddev.ipynb)

---

## Descrição

Este projeto aplica **simulação de eventos discretos (SimPy)** para analisar o fluxo de processos administrativos do **SEDDEV** (Serviço de Direitos e Deveres Funcionais do Senado Federal). A partir de dados reais extraídos do sistema APEX (`dart-assuntos.csv`), o modelo simula o atendimento de quatro tipos de processo por uma equipe de 7 servidores, avaliando lead time, cumprimento de SLA e identificação de gargalos.

O eixo teórico central é a **Lei de Little** (WIP = Throughput × Lead Time), integrada a conceitos de Factory Physics, sequenciamento e regras de prioridade.

---

## Tipos de Processo Modelados

| Tipo | Volume mensal real | Lead time médio real | % > SLA (5 dias) |
|---|---|---|---|
| Acervo | 16,9 proc/mês | 9,72 dias úteis | 33,7% |
| Capacitação | 69,5 proc/mês | 3,56 dias úteis | 17,6% |
| Férias | 101,8 proc/mês | 6,91 dias úteis | 26,3% |
| Missão Oficial | 129,8 proc/mês | 3,90 dias úteis | 25,9% |

> Dados: janela de 12 meses completos (jun/2025 – mai/2026).

---

## Estrutura do Notebook

```
1. Geração/carregamento dos dados          ← calibração com dados reais do APEX
2. Análise exploratória                    ← volumes, médias móveis, distribuições
3. Modelo de simulação                     ← 7 servidores rastreados individualmente
   3.1 Cenários de dimensionamento         ← +1 servidor, +2 estagiários
4. Comparação de cenários de alocação      ← atual vs especializado vs flexível
5. Verificação da Lei de Little            ← WIP, throughput, lead time
6. Análise de sensibilidade
   6.5 Ausências simultâneas (julho)       ← 2 servidores ausentes + pico de Férias
   6.6 Pior caso (P90, P95, máximo)        ← cauda da distribuição durante ausências
   6.7 Qual especialista é mais crítico?   ← impacto por tipo de ausência
7. Síntese para apoio à decisão
```

---

## Modelo de Simulação

### Equipe
- **4 especialistas** — um fixo por tipo de processo (Acervo, Capacitação, Férias, Missão Oficial)
- **3 flutuantes** — atendem qualquer tipo, com tempo de processamento mais alto
- **2 estagiários** (cenários específicos) — atuam apenas na etapa de instrução, com fator de lentidão estimado em 3× a 4× o tempo do especialista

Cada servidor é um `simpy.Resource(capacity=1)` rastreado individualmente. O processo disputa pelo primeiro servidor elegível disponível (`env.any_of`), e o tempo de atendimento depende de **qual servidor especificamente atendeu** — não do nome do cenário.

### Fluxo de cada processo
```
Chegada → [instrução] → [revisão] → Conclusão
```
O lead time é calculado em dias úteis (jornada de 8 horas/dia).

### Cenários implementados

| Cenário | Configuração |
|---|---|
| `atual` | Especialista + 3 flutuantes elegíveis |
| `especializado` | Somente o especialista do próprio tipo |
| `flexivel` | Todos os 7 servidores elegíveis |
| `+1_servidor` | Atual + 1 flutuante extra (pleito em andamento) |
| `+2_estagiarios` | Atual + 2 estagiários de Direito (só na instrução) |
| `+1_servidor+2_estagiarios` | Combinação dos dois acima |
| Julho (ausências) | Especialista de Acervo + 1 flutuante ausentes; demanda de Férias +30% |

---

## Calibração com Dados Reais

Os tempos de processamento foram **calibrados por busca iterativa** para que a simulação reproduza o lead time médio real de cada tipo, mantendo a proporção especialista/flutuante informada pelo setor (~70% de atendimento pelo especialista). Os fatores de calibração resultantes foram:

| Tipo | Fator de calibração |
|---|---|
| Acervo | 4,18× |
| Capacitação | 1,04× |
| Férias | 1,53× |
| Missão Oficial | 0,46× |

> **Limitação:** os fatores absorvem fricções não modeladas explicitamente (interrupções, complexidade variável, backlog). A distribuição real de lead time tem cauda muito mais pesada (máximos de 48 a 123 dias) do que a Normal truncada usada no modelo — o modelo tende a subestimar a frequência de casos extremos.

---

## Principais Achados

- O **SLA de 5 dias úteis já está sendo descumprido com frequência relevante** no cenário atual — entre 17,6% e 33,7% dos processos, dependendo do tipo, mesmo fora de períodos de ausência.
- Os volumes reais são substancialmente maiores do que as estimativas iniciais, especialmente **Missão Oficial** (129,8/mês real vs. 80 estimado) e **Férias** (101,8 vs. 89).
- Durante as ausências simultâneas de julho, o impacto é avaliado não apenas pela média, mas por **P90, P95 e percentual de rupturas de SLA**, que revelam acúmulos críticos pontuais.
- A seção 6.7 compara qual especialista, se ausente, causa maior degradação sistêmica — base para planejamento de substituição formal.

---

## Como Executar

### Google Colab (recomendado)

Clique no badge no topo ou acesse diretamente:
```
https://colab.research.google.com/github/LauraCosati/seddev/blob/master/projeto_pcp_seddev.ipynb
```

### Localmente

```bash
pip install simpy numpy pandas matplotlib
jupyter notebook projeto_pcp_seddev.ipynb
```

### Substituindo pelos dados reais do APEX

Quando o arquivo real estiver disponível, substitua **apenas a Seção 1** (geração de dados) pela leitura do `dart-assuntos.csv`. O restante do notebook opera sobre o DataFrame `df_processos` e não requer alterações.

---

## Dependências

| Biblioteca | Uso |
|---|---|
| `simpy` | Motor de simulação de eventos discretos |
| `numpy` | Geração de números aleatórios, cálculos |
| `pandas` | Manipulação e análise dos resultados |
| `matplotlib` | Visualizações e gráficos |

---

## Histórico de Versões

| Versão | Mudança principal |
|---|---|
| v1 | Modelo inicial com agrupamento de servidores por cenário |
| v2 | Servidores rastreados individualmente; tempo depende de qual servidor atendeu |
| v3 | Cenários de dimensionamento (+1 servidor, +2 estagiários) |
| v4 | Correção de reprodutibilidade: seed fixa também os tempos de processamento |
| v5 | Calibração com dados reais do APEX (volumes e lead times recalibrados) |

---

## Contexto Institucional

O SEDDEV (Serviço de Direitos e Deveres Funcionais) é o setor responsável pela tramitação dos processos de Acervo, Capacitação, Férias e Missão Oficial dos servidores do Senado Federal. O setor conta atualmente com 4 especialistas temáticos e 3 servidores flutuantes, e está em processo de pleito para contratação de mais 1 servidor, além de ter recebido 2 estagiários de Direito. Este projeto fornece subsídios quantitativos para as decisões de dimensionamento e planejamento de escala.
