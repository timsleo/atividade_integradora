# Atividade Integradora — Simulação e Análise de Dados de Telemetria Espacial

## 📋 Descrição do Projeto

Este projeto implementa um sistema completo de verificação de telemetria para tomada de decisão de decolagem de uma missão espacial. Utilizando Python, pandas e numpy, o sistema simula a leitura de dados de sensores da nave, executa verificações automáticas e retorna o resultado: **PRONTO PARA DECOLAR** ou **DECOLAGEM ABORTADA**. 

Além da validação tradicional por regras, o projeto também realiza:

- geração de um dataset de telemetria;
- inserção controlada de anomalias;
- análise energética da missão;
- classificação entre cenários seguros e inseguros;
- geração de relatórios e estatísticas.

O objetivo é representar, de forma simplificada, como um centro de controle poderia identificar falhas antes do lançamento.

## 🖥️ Prints da Execução

### Geração do dataset e primeiras linhas
```
Dataset salvo em 'telemetry_data.csv'
Total de linhas: 24
Anomalias inseridas: 6
Decisões READY: 13
Decisões ABORT: 11
```

### Algoritmo de verificação — Teste com dado normal
```
==================================================
TESTE 1: Leitura normal (sem anomalias)
==================================================
Resultado: PRONTO PARA DECOLAR
Todos os parâmetros dentro das faixas seguras.
```

### Algoritmo de verificação — Teste com anomalia
```
==================================================
TESTE 2: Leitura com anomalia inserida
==================================================
Resultado: DECOLAGEM ABORTADA
[FALHA] Temperatura interna fora da faixa: 58.3 C
```

### Simulação completa (Seção 1.3)
```
============================================================
     SISTEMA DE VERIFICACAO DE TELEMETRIA - DECOLAGEM
============================================================
Timestamp         : 2026-03-30 20:09:47.364765
Temp. Interna     : 26.24 C
Temp. Externa     : 28.28 C
Bateria (SOC)     : 57.8%
Energia Disp.     : 2.485 kWh
Pressao Tanques   : 126.1 bar
Int. Estrutural   : OK
Modulos Criticos  : FALHA
Link Telemetria   : OK
Autonomia Est.    : 157.4 min
------------------------------------------------------------
ALERTAS DETECTADOS:
  [FALHA] Nível de bateria insuficiente: 57.8%
  [FALHA] Módulos críticos com falha
------------------------------------------------------------
>>> RESULTADO FINAL: DECOLAGEM ABORTADA <<<
============================================================
```

### Análise Energética (Seção 1.4)
```
=======================================================
         ANALISE ENERGETICA DO SISTEMA
=======================================================
Tensao nominal da bateria     : 48.0 V
Capacidade total              : 100.0 Ah
Estado de carga (SOC)         : 85.0%
Consumo estimado (decolagem)  : 15.0 kW
Perdas energeticas            : 5.0%
-------------------------------------------------------
Energia bruta disponivel      : 4.0800 kWh
Energia liquida (apos perdas) : 3.8760 kWh
Energia consumida na decolagem: 2.5000 kWh
Energia restante apos decol.  : 1.3760 kWh
-------------------------------------------------------
Autonomia estimada            : 0.26 h  (15.5 min)
=======================================================
STATUS ENERGETICO: SUFICIENTE PARA DECOLAGEM
```

---


## ⚙️ Como Executar o Projeto

## 1. Instalar Dependências

Execute o seguinte comando:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## 2. Abrir o Notebook

Abra o arquivo `atividade_integradora.ipynb` em uma das opções abaixo:

- Google Colab
- Jupyter Notebook
- VS Code com extensão Jupyter
- PyCharm

---

## 3. Executar as Células

Execute as células na ordem em que aparecem no notebook:

1. Importação das bibliotecas;
2. Geração do dataset;
3. Inserção de anomalias;
4. Algoritmo de decisão;
5. Testes com leituras READY e ABORT;
6. Análise energética;
7. Geração dos gráficos e estatísticas.

---
