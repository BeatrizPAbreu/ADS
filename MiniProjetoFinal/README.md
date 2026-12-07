# Projeto A3 — Proposta 2: Rede de Filas com Perdas e Roteamento

Este projeto implementa uma **Simulação a Eventos Discretos (DES)** e um **modelo analítico independente** para avaliar uma rede aberta de quatro filas, com perdas e roteamento probabilístico.

O ponto de entrada do programa é `main.py`. Ele executa a validação do gerador pseudoaleatório, o cenário-base, os experimentos na região estável e a análise temporal da região crítica/instável.

---

## 1. Estrutura dos arquivos

Mantenha todos os módulos Python na mesma pasta (`atual/`):

```text
atual/
├── main.py                 # Ponto de entrada e execução dos experimentos
├── simulador.py            # Simulador da rede de quatro filas
├── analitico.py             # Modelo analítico independente
├── eventos.py               # Eventos de chegada, atendimento e amostragem
├── entidades.py             # Requisições, servidores e subsistemas de fila
├── des_core.py              # Classes-base Event e Simulator
├── rng.py                   # Gerador congruencial linear (LCG) e validação
└── README.md                # Este arquivo
```

Os arquivos `.png` e `.csv` são resultados gerados pelo programa. Eles não são necessários para iniciar uma nova execução.

**Importante:** execute `main.py` a partir desta pasta. Não execute os módulos individualmente, pois `main.py` coordena as etapas do experimento.

---

## 2. Requisitos

- Python **3.9 ou superior** (o projeto foi preparado/testado com Python 3.11).
- Biblioteca `matplotlib`.
- As demais funcionalidades utilizadas pelo simulador vêm da biblioteca padrão do Python.

O gerador LCG é implementado no próprio projeto. Não é necessário instalar `random` ou `numpy.random`; essas bibliotecas não são utilizadas para gerar os números aleatórios da simulação.

---

## 3. Instalação no Linux

Abra um terminal e entre na pasta `atual`. Por exemplo, se a pasta estiver em Downloads:

```bash
cd ~/Downloads/a3/atual
```

### 3.1. Instalar o suporte a ambientes virtuais

Em distribuições Debian/Ubuntu, se o módulo `venv` ainda não estiver instalado:

```bash
sudo apt update
sudo apt install python3-venv python3-full
```

### 3.2. Criar o ambiente virtual

Execute uma vez, dentro da pasta `atual`:

```bash
python3 -m venv .venv
```

### 3.3. Ativar o ambiente virtual

Sempre que abrir um novo terminal para trabalhar no projeto:

```bash
source .venv/bin/activate
```

Com o ambiente ativado, o terminal normalmente exibirá `(.venv)` no início da linha.

### 3.4. Instalar o Matplotlib

Com o ambiente virtual ativado:

```bash
python -m pip install matplotlib
```

> Se aparecer a mensagem `externally-managed-environment`, confira se o ambiente virtual está ativado. Não use `--break-system-packages`; a instalação deve ser feita dentro de `.venv`.

---

## 4. Instalação no Windows

Abra o PowerShell na pasta `atual` e execute:

```powershell
py -m venv .venv
```

Ative o ambiente:

```powershell
.venv\Scripts\Activate.ps1
```

Instale a dependência:

```powershell
python -m pip install matplotlib
```

Se o PowerShell bloquear a ativação do ambiente, use o Prompt de Comando (`cmd`) e execute:

```cmd
.venv\Scripts\activate.bat
```

---

## 5. Como executar

Antes de executar, confirme que o terminal está na pasta `atual` e que o ambiente virtual está ativado.

### 5.1. Teste rápido

Para verificar se os módulos executam e se os arquivos de saída são gerados:

```bash
python main.py --quick
```

O modo rápido configura automaticamente:

- 2 replicações por ponto;
- 300 segundos de horizonte;
- 60 segundos de warm-up.

**Atenção:** o modo `--quick` serve apenas para teste funcional. Seus resultados e intervalos de confiança não devem ser utilizados como resultados finais do trabalho.

### 5.2. Execução padrão dos experimentos

Para executar o experimento padrão:

```bash
python main.py
```

A configuração padrão é:

| Parâmetro | Valor |
|---|---:|
| Replicações por ponto | 15 |
| Horizonte de chegada | 4.000 s |
| Warm-up | 800 s |
| Janela de observação | 3.200 s |
| Intervalo de confiança | 95% |

A execução padrão realiza, nesta ordem:

1. Validação numérica do gerador LCG.
2. Geração do gráfico de validação do LCG.
3. Simulação e comparação analítica do cenário-base (`λ₂ = 10 req/s`).
4. Experimento da região estável, com comparação entre simulação e modelo analítico.
5. Experimento temporal da região crítica e instável.

O experimento da região estável utiliza os valores:

```text
λ₂ = 5; 10; 15; 20; 24; 26; 27,5 req/s
```

A análise temporal da região crítica/instável utiliza:

```text
λ₂ = 26; 28,8; 32; 36 req/s
```

### 5.3. Configurar os parâmetros manualmente

É possível alterar o número de replicações, o horizonte e o warm-up:

```bash
python main.py --reps 20 --tempo 6000 --warmup 1200
```

Nesse exemplo, o programa utiliza 20 replicações, horizonte de 6.000 segundos e warm-up de 1.200 segundos.

Outras opções disponíveis:

| Opção | Função | Padrão |
|---|---|---:|
| `--reps` | Número de replicações por ponto na região estável | 15 |
| `--tempo` | Horizonte de chegada/observação | 4.000 s |
| `--warmup` | Duração do período transiente descartado | 800 s |
| `--tempo-instavel` | Duração do experimento temporal crítico/instável | 200 s |
| `--skip-rng-plot` | Não gera o gráfico de validação do LCG | Desativado |
| `--skip-base` | Não executa a comparação detalhada do cenário-base | Desativado |
| `--quick` | Ativa a configuração curta de teste | Desativado |

Exemplos:

Pular somente o gráfico do LCG:

```bash
python main.py --skip-rng-plot
```

Pular a impressão detalhada do cenário-base:

```bash
python main.py --skip-base
```

Executar com horizonte maior e mais replicações:

```bash
python main.py --reps 30 --tempo 10000 --warmup 2000
```

Use essa última configuração como experimento adicional de precisão, se necessário. Aumentar o horizonte e o número de replicações não garante, por si só, que todas as estimativas estejam convergidas; confira os intervalos de confiança.

---

## 6. Arquivos gerados

Ao terminar a execução, os arquivos abaixo são criados ou atualizados na pasta `atual/`:

| Arquivo | Conteúdo |
|---|---|
| `validacao_uniforme_lcg.png` | Histograma da sequência uniforme gerada pelo LCG e dispersão dos pares consecutivos |
| `comparacao_estavel.png` | Comparação entre valores analíticos e simulados para utilização da Fila 4, tempo de resposta da Fila 4 e tempo de permanência na rede |
| `crescimento_instavel.png` | Evolução temporal do número de requisições na Fila 4 nos cenários estável, crítico e instáveis |
| `resultados_regiao_estavel.csv` | Resultados numéricos das replicações, desvios-padrão, semi-amplitudes dos ICs de 95% e valores analíticos |

O arquivo CSV pode ser aberto em planilhas como LibreOffice Calc ou Microsoft Excel.

**Atenção:** uma nova execução sobrescreve os arquivos de saída com os mesmos nomes. Copie os resultados anteriores para outra pasta se quiser preservá-los.

---

## 7. Notas metodológicas importantes

- A rede possui quatro subsistemas: Fila 1 M/M/2 e Filas 2, 3 e 4 M/M/1.
- A Fila 1 encaminha 70% das requisições à Fila 2 e descarta 30%.
- A Fila 2 encaminha 60% das requisições à Fila 3 e 40% à Fila 4.
- A Fila 4 recebe também chegadas externas à taxa `λ₂`.
- Para os parâmetros definidos no trabalho, a taxa efetiva de chegada à Fila 4 é `γ₄ = 11,2 + λ₂` requisições/s.
- A condição de estabilidade da Fila 4 é `λ₂ < 28,8 req/s`. Em `λ₂ = 28,8 req/s` o sistema está no limite crítico; acima desse valor, a Fila 4 é instável.
- Nos experimentos estáveis, o simulador encerra as chegadas externas no fim da janela e pode continuar os atendimentos já iniciados até esvaziar a coorte observada (`drain_after=True`). O tempo adicional de dreno não é incluído nas médias temporais da janela.
- O experimento crítico/instável é uma análise transiente de `N₄(t)`. Não se devem interpretar seus valores como médias estacionárias.
- O intervalo de confiança de 95% é calculado entre as replicações usando quantis da distribuição t de Student.
- Sementes diferentes geram execuções pseudoaleatórias distintas, mas não constituem, isoladamente, uma prova matemática de independência estatística.
- Sempre que o código ou os parâmetros forem alterados, execute novamente o programa e atualize as tabelas e figuras utilizadas no relatório.

---

## 8. Solução de problemas

### Erro: `externally-managed-environment`

O `pip` está tentando instalar uma biblioteca no Python do sistema. Ative o ambiente virtual:

```bash
source .venv/bin/activate
```

Depois instale o Matplotlib dentro dele:

```bash
python -m pip install matplotlib
```

### Erro: `No module named matplotlib`

Ative o ambiente virtual e instale a dependência:

```bash
source .venv/bin/activate
python -m pip install matplotlib
```

### Erro: `can't open file 'main.py'`

O terminal provavelmente não está na pasta correta. Entre em `a3/atual`:

```bash
cd ~/Downloads/a3/atual
```

Confira os arquivos:

```bash
ls
```

O arquivo `main.py` deve aparecer na listagem.

### Como sair do ambiente virtual

Quando terminar:

```bash
deactivate
```

Na próxima utilização, entre novamente na pasta do projeto e ative `.venv`.

---

## 9. Comandos essenciais — resumo

No Linux, depois de instalar os requisitos, a sequência de uso é:

```bash
cd ~/Downloads/a3/atual
source .venv/bin/activate
python main.py --quick
python main.py
```

O primeiro comando de execução é apenas um teste. O segundo realiza os experimentos com a configuração padrão.

---

**Projeto:** Avaliação de Desempenho de Sistemas — Mini-Projeto de Simulação a Eventos Discretos (DES), Proposta 2: Rede de Filas com Perdas e Roteamento.
