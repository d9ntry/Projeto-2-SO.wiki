# Projeto 2 — Sistemas Operacionais: Thrashing em Servidor de Tempo Real

Bem-vindo à Wiki do repositório do **Grupo Lucases Oliveiras** (Turma 4P). Este projeto investiga a degradação de desempenho por *thrashing* em um servidor de processos de 30 ticks/s quando o controle de admissão considera apenas a CPU ociosa, comparando-o com uma política preventiva baseada em memória disponível.

---

## 1. Integrantes e Frentes de Investigação

| Integrante | RA | Frente de Investigação | Métrica Principal |
| :--- | :--- | :--- | :--- |
| **Paulo Meneghini de Oliveira Gomes** | 10437402 | Carga e concorrência de processos | Processos simultâneos (unid.) |
| **Kauã Reis** | 10738693 | Subsistema de memória virtual e paginação | Falhas de página maiores (`pgmajfault`/s) |
| **Lucas Oliveira** | 10736078 | Latência de aplicação em tempo real | Tempo de processamento por tick (ms) |
| **Pedro Henrique da Silva Lima** | 10744246 | Escalonamento e ociosidade de CPU | Utilização útil de CPU (%) vs. `iowait` (%) |
| **Pedro Henrique Sanchez de Souza** | 10737795 | Paginação em *swap* e pressão de memória | Volume de *swap* usado (MB) e índice PSI |

---

## 2. Ambiente e Método Experimental

* **Infraestrutura:** Máquina virtual Ubuntu Server (VirtualBox) com 1 GB de RAM nominal (961 MB visíveis, ~624 MB livres após o boot), 2 vCPUs, 2 GB de *swap* e disco virtual de 15 GB, restaurada a um *snapshot* limpo antes de cada rodada.
* **Carga sintética:** Chegada de pedidos a `0,5 pedido/s` durante `240 s`. Cada partida aloca `50 MB` de RAM (~52 MB totais por processo) e executa um laço de `30 ticks/s` por `60 s` (orçamento de ~33 ms por tick), acessando 100 posições aleatórias de memória por tick.
* **Condições comparadas (3 repetições cada):**
  * **Política Ingênua (`naive_1..3.csv`):** Admite até 3 novas partidas por segundo sempre que a utilização de CPU estiver abaixo de `70%`.
  * **Política Corrigida (`corrigida_1..3.csv`):** Admite no máximo 1 partida por segundo apenas se houver menos de `13` processos ativos, mais de `200 MB` de RAM disponível (50 MB da partida + 150 MB de reserva) e índice de pressão de memória (`PSI`) abaixo de `5`.

---

## 3. Síntese dos Resultados

| Métrica | Política Ingênua (CPU < 70%) | Política Corrigida (RAM > 200 MB) |
| :--- | :--- | :--- |
| **Processos simultâneos (média; pico)** | 45 (pico: 45–81) | 8,4 (pico: 9) |
| **Falhas de página maiores (falhas/s)** | 182 (85–311) | 0,05 (0–0,14) |
| **Tempo de tick (mediana; pior caso)** | 1,18 s (pior: 37–109 s) | 0,10 ms (pior: 1,1–12,5 ms) |
| **Utilização de CPU útil (%)** | 11,6% | 3,9% |
| **CPU esperando disco — `iowait` (%)** | 88,4% | 0,5% |
| **Uso de *swap* (média; pico)** | 517 MB (pico: 490–946 MB) | 0 MB |
| **Partidas concluídas em 240 s** | 1, 1 e 7 partidas | 27, 26 e 25 partidas |

---

## 4. Conclusão Principal

Na política ingênua, ao atingir **12 processos simultâneos** (~624 MB livres esgotados), o servidor entra em *thrashing*: os processos ficam bloqueados em espera de E/S (`iowait` de 88,4%), fazendo a CPU útil parecer livre (< 70%) e enganando o controlador, que continua admitindo carga até o colapso. A política corrigida evita o *swap* por completo (0 MB) e preserva a latência de `0,10 ms` por tick, multiplicando a vazão de partidas concluídas em quase 9x ao custo de acumular pedidos na fila de espera (até 86 pedidos).