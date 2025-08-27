##Avaliação de Qualidade de Leituras: FastQC e MultiQC

**Objetivo**

Avaliar a qualidade das leituras de sequenciamento utilizando FastQC, consolidar os resultados com MultiQC e documentar como acessar tanto os relatórios em formato interativo (HTML) quanto os arquivos tabulares (multiqc_data/) que podem ser usados em análises estatísticas posteriores.

1. Instalação

**Criação de ambiente Conda:**
```bash
conda create -n qc_reads -c bioconda -c conda-forge fastqc multiqc
```
```bash
conda activate qc_reads
```

**2. Execução do FastQC**
---
*2.1 Arquivo único*

```bash
fastqc sample_R1.fastq.gz -o fastqc_results/
```

*2.2 Múltiplos arquivos*
```bash
mkdir fastqc_results
```
```bash
fastqc *.fastq.gz -o fastqc_results/
```
Exemplo pratico 

```bash
cd raw_data/
```

```bash
(base) [tiagobelintani@access2 raw_data]$ ls
SRR1024075_1.fastq.gz  SRR8944267_1.fastq.gz  SRR8944278_1.fastq.gz  SRR8944283_1.fastq.gz
SRR1024075_2.fastq.gz  SRR8944267_2.fastq.gz  SRR8944278_2.fastq.gz  SRR8944283_2.fastq.gz
SRR1514881_1.fastq.gz  SRR8944270_1.fastq.gz  SRR8944279_1.fastq.gz  SRR8944285_1.fastq.gz
SRR1514881_2.fastq.gz  SRR8944270_2.fastq.gz  SRR8944279_2.fastq.gz  SRR8944285_2.fastq.gz
SRR8944263_1.fastq.gz  SRR8944275_1.fastq.gz  SRR8944282_1.fastq.gz  SRR8944287_1.fastq.gz
SRR8944263_2.fastq.gz  SRR8944275_2.fastq.gz  SRR8944282_2.fastq.gz  SRR8944287_2.fastq.gz
```
```bash
mkdir fastqc_results
```
Isso devera captura cada arquivo da pasta analiza-lo e salvar o relatorio na pasta fastq_results.

```bash
fastqc *.fastq.gz -o fastqc_results/
```
Depois vc deve acessar o diretório para executr o segundo relatorio com multiqc 

```bash
cd fastqc_results
```
*3. Consolidação com MultiQC*
Depois vc deve acessar o diretório para executr o segundo relatorio com multiqc 

```bash
cd fastqc_results
```

execute:
```bash
multiqc fastqc_results/ -o multiqc_report/
```
---
Isso produzirá:

## Arquivos gerados pelo MultiQC
```bash
| Arquivo / Diretório                           | Conteúdo                                                                 | Uso principal                                                                 |
|-----------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| `multiqc_report.html`                         | Relatório interativo com gráficos consolidados.                          | Visualização exploratória e análise rápida da qualidade das amostras.         |
| `multiqc_data/`                               | Diretório contendo arquivos tabulares detalhados.                        | Integração em análises estatísticas ou pipelines downstream.                  |
| `multiqc_data/multiqc_general_stats.txt`     | Estatísticas resumidas por amostra (número de leituras, %GC, %duplicação). | Comparação quantitativa entre amostras; pode ser importado em R, Python ou planilhas. |
| `multiqc_data/multiqc_fastqc.txt`            | Resultados detalhados do FastQC em formato tabular.                      | Verificação detalhada de métricas individuais: qualidade por base, adaptadores, conteúdo GC, etc. |
| `multiqc_data/multiqc.log`                   | Registro da execução do MultiQC.                                         | Auditoria e rastreabilidade das análises.                                     |
```

---
*5. Interpretação dos resultados*

```bash

multiqc_report.html → análise visual interativa para diagnóstico rápido.

multiqc_general_stats.txt → visão comparativa resumida entre amostras.

multiqc_fastqc.txt → resultados completos, organizados para integração em análises downstream (estatísticas, gráficos personalizados, etc.).

```
---

#Podem usar o multiqc_fastqc.txt traduzi-lo e adiciona-lo no documentos em uma tabela bem organizada.
---

Autor: [Tiago Belintani 2025](https://tiagobelintani.github.io/)
*BravetheSun*
