> **Referência histórica de 11/11/2026.** Os testes e os comandos em vigor estão no README e em `docs/PLANO_TESTES.md` da `main`. Não confundir planejamento com evidência de execução.

# Controle documental — Atividade2-EdN

## Runtime das ações do CI · 20/12/2026

Checkout 7.0.1 e setup-python 6.3.0 usam Node.js 24. O workflow roda a suíte dos exercícios e a verificação documental com Python 3.12.

Na revisão do [commit integrado](https://github.com/DanieldeAlmeida2024/Atividade2-EdN/commit/513a7ebb0dff1e5bfc42f122eaaeacf5448d8072), os 15 testes e os seis exemplos de terminal passaram localmente. O [CI da main](https://github.com/DanieldeAlmeida2024/Atividade2-EdN/actions/runs/50685421981) confirmou a suíte com Python 3.12.

Versão **1.0.0**, 11/11/2026. Código analisado: `ecde9d5c162a66cb80e4581856d7d353c2bb4a34`. Histórico: criação dos documentos de projeto, dois UML e casos de teste rastreados por script.

| ID | Artefato | Versão |
|---|---|---|
| Atividade2-EdN-PROJ | [Especificação](../projeto/ESPECIFICACAO.md) | 1.0.0 |
| Atividade2-EdN-UML | [Diagramas](../uml/README.md) | 1.0.0 |
| Atividade2-EdN-TEST | [Plano de testes](../testes/PLANO_DE_TESTES.md) | 1.0.0 |

**MAJOR** quando mudar entrada/saída de programa; **MINOR** para exercícios/funcionalidades novos; **PATCH** para correção editorial. Atualize IDs de testes quando alterar regras.

## Reconciliação documental de 14/11/2026

Recuperada modelagem específica de cada script e UML, com indicação explícita de que a revisão anterior é histórica. Preservados código, fixtures e testes já aprovados da main. O CI vigente, e não a matriz histórica, comprova execução.

## Revisão 1.0.1 do plano vigente · 27/11/2026

CT-04 passou a cobrir falhas de entrada na soma e no salário. Python 3.11.9 executou 15 testes em `cc5640d23a45282189dbfb0b7e12a7a4cb1763f8`. Os seis scripts também foram executados com os valores de exemplo.
