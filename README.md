# Assistente de Regulamentos do IFPE

**[Elton Santos](https://github.com/Elton-dev01) · Análise e Desenvolvimento de Sistemas · IFPE Campus Paulista**

Projeto acadêmico desenvolvido na disciplina **Tópicos Especiais em Inteligência Artificial (TEIA)** do IFPE.

Um chat para quem precisa consultar o edital de ingresso 2027.1, calcular a renda familiar por pessoa ou preparar um pedido de esclarecimento. O candidato pode conferir as fontes, revisar o texto e salvar um rascunho. O sistema não envia o pedido à comissão.

[Ver demonstração de 34 segundos](docs/demonstracao.mp4) · [Explorar a arquitetura](GUIA-TECNICO.md#arquitetura-e-decisões) · [Executar localmente](GUIA-TECNICO.md#executar-o-agente) · [Ver os testes](tests/)

**Python · FastAPI · Ollama · RAG · Prometheus · Grafana · OpenTelemetry**

## Evidências técnicas

| Tema | Como avaliar |
| --- | --- |
| API e agente | [Código da API](app/agente.py) · [Regras do agente](src/agente.py) |
| Precisão de respostas estruturadas | [Regressão do Anexo A](tests/test_anexo_a.py) · [Caso ADS abaixo](#uma-falha-que-mudou-a-arquitetura) |
| Operação | [Diagnóstico de latência e alertas](observabilidade/ARQUITETURA.md) · [Checklist de monitoramento](observabilidade/CHECKLIST.md) |
| Qualidade | [Testes](tests/) · [Workflow de validação](.github/workflows/validar.yml) |

[![Prévia do chat TEIA: consulta ao edital e cálculo de renda](docs/portfolio/teia-demonstracao.jpg)](docs/demonstracao.mp4)

*Quadro extraído da demonstração de 34 segundos já versionada, com dados de exemplo. Clique para ver a gravação completa.*

## Minha atuação

Sou estudante de ADS com formação técnica em Telecomunicações. Neste projeto, trabalhei na evolução de um protótipo de consulta a documentos para um assistente conversacional. Minha experiência com redes me levou a investigar o tempo de resposta. **Quando o candidato espera pela resposta, quanto tempo ele passa na fila e quanto tempo o modelo leva para processar a pergunta?**

Para investigar isso, instrumentei a API, a fila e o worker. Também trabalhei na qualidade das respostas, desde a leitura das tabelas do edital até a confirmação de um requerimento.

| Área | O que implementei | Onde conferir |
|---|---|---|
| Backend e chat | Sessões de conversa, ferramentas de cálculo e revisão do requerimento antes de salvar | [Agente](src/agente.py) · [API FastAPI](app/agente.py) · [Interface](app/index.html) |
| Infraestrutura | Fila autenticada e worker que busca tarefas via HTTPX e executa o modelo localmente, sem expor a porta do Ollama | [Fila](app/fila.py) · [Worker](app/worker.py) |
| Engenharia de dados | Consultas às tabelas de cursos, vagas, prazos e documentos com referência às páginas do edital | [Ofertas](src/rag/ofertas.py) · [Calendário e isenção](src/rag/agenda.py) |
| Observabilidade | Métricas com Prometheus, painéis no Grafana, rastreamento com OpenTelemetry e contadores de rede no Zabbix | [Painel](observabilidade/dashboards/painel.json) · [Rastros](app/rastros.py) · [Zabbix](observabilidade/zabbix.py) |
| Qualidade | Testes de regressão, falhas de gravação e confirmação duplicada, além de ensaios com k6 e automação no GitHub Actions | [Testes do agente](tests/test_agente.py) · [Carga](observabilidade/carga.js) · [Pipeline](.github/workflows/validar.yml) |

## Uma falha que mudou a arquitetura

> Onde o IFPE oferece Análise e Desenvolvimento de Sistemas?

Durante os testes, a resposta mudava quando o candidato usava a sigla **ADS**. Comparei o PDF com as linhas extraídas e os resultados da busca híbrida. As cinco ofertas estavam nos dados. Com a sigla, porém, apenas duas apareciam entre os cinco primeiros trechos recuperados.

Para perguntas que exigem uma lista completa, implementei uma consulta que percorre todas as linhas do Anexo A e aplica os filtros solicitados. Os nomes e as siglas vêm do catálogo. A mesma lógica atende outros cursos, campi, turnos e grupos de vagas.

| Campus | Turno | Vagas | Anexo A |
|---|---|---:|---|
| Belo Jardim | Noite | 30 | p. 58 |
| Garanhuns | Noite | 35 | p. 58 |
| Jaboatão dos Guararapes | Noite | 36 | p. 58 |
| Palmares | Manhã | 36 | p. 59 |
| Paulista | Manhã | 40 | p. 59 |
| **5 campi** | | **177** | |

Para validar a mudança, usei o PyMuPDF como segunda leitura do PDF e comparei o resultado com a extração feita pelo pdfplumber. O [teste do Anexo A](tests/test_anexo_a.py) confere as **127 ofertas**, as 11 colunas de distribuição de vagas e os totais. O edital soma **4.585 vagas**.

[Ver a mudança no código](https://github.com/Elton-dev01/Projeto-TEIA--Assistente-de-Regulamentos-do-IFPE-/commit/5527fa0c39963c2c0e302039bdb3ffa07ff85db6) · [Ver os testes de calendário e documentação](tests/test_agenda.py)

## Como a pergunta percorre o sistema

~~~mermaid
flowchart TD
    A["Candidato no navegador"] --> B["API FastAPI · sessão"]
    B -->|Execução direta| C["Agente Python"]
    B -->|Modo com fila| D["Fila de tarefas"]
    D <-->|HTTPX| E["Worker local"]
    E --> C
    C --> F["Consultas às tabelas do edital"]
    C --> G["Busca híbrida · BM25 e ChromaDB"]
    G --> H["Ollama · BGE-M3 e Qwen3.5 9B"]
    C --> I["Cálculo de renda e prévia do pedido"]
~~~

Para perguntas sobre o texto do edital, o agente combina busca por palavras e busca vetorial. Para cálculos, usa Python. A gravação de um requerimento exige confirmação na interface. Implementei [gravação atômica e tratamento de falhas de log](https://github.com/Elton-dev01/Projeto-TEIA--Assistente-de-Regulamentos-do-IFPE-/commit/dfa9d98620590f42267fb7b86d86e9ba7565210a) para evitar que o candidato receba um erro depois de o arquivo já ter sido salvo.

## O que medi

Em um [ensaio local documentado](observabilidade/ARQUITETURA.md), simulei três usuários virtuais com k6. As 18 verificações passaram e o percentil 95 do tempo por iteração foi de **16,64 segundos**, incluindo o envio de telemetria. A amostra foi pequena e não estabelece a capacidade de atendimento em produção.

A fila permanece em memória e requer um único processo da API no modo descrito: reiniciar esse processo descarta as tarefas e sessões. A disponibilidade do worker e do Ollama também condiciona a resposta. Os rastros permitem acompanhar uma requisição entre os serviços. Os contadores do Zabbix medem o tráfego total da interface de rede, que também inclui outros processos da máquina.

## Como executar e validar

O projeto pode funcionar localmente. Usei o Render na demonstração da disciplina. O [guia técnico](GUIA-TECNICO.md) inclui os fluxogramas, a configuração do Ollama e as instruções para executar o worker.

1. Siga a [instalação](GUIA-TECNICO.md#instalação) e configure o ambiente Python.
2. Para consultar o edital, [prepare as tabelas e os índices](GUIA-TECNICO.md#preparação-do-índice). O PDF e os dados processados não estão incluídos no repositório.
3. Execute a API na raiz do projeto e abra [o chat local](http://127.0.0.1:7860).

~~~bash
python -m uvicorn app.agente:app --host 127.0.0.1 --port 7860
~~~

Para rodar os testes e identificar os que dependem de serviços ou arquivos locais, use `python -m pytest -q -rs`.

## Origem e autoria

Este é meu fork de portfólio do [projeto acadêmico desenvolvido em equipe](https://github.com/David-DEV2005/Projeto-TEIA--Assistente-de-Regulamentos-do-IFPE-). [David-DEV2005](https://github.com/David-DEV2005) implementou a base inicial de ingestão, indexação, busca híbrida, geração com citações e interface. A partir dessa base, desenvolvi o agente conversacional, a execução distribuída, a observabilidade e as consultas estruturadas descritas acima.

O assistente é um projeto acadêmico independente. Para decisões sobre inscrição e matrícula, consulte o [portal oficial do IFPE](https://portal.ifpe.edu.br/ingresso/ingresso-2027-1-1/).
