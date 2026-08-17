# Leitura estratégica — ghostworks-atlas

**Data:** 17 de agosto de 2026  |  **Repositório:** [ghostworks-atlas](https://github.com/viniburilux/ghostworks-atlas)  |  **Autor:** Manus AI

> Este documento é uma auditoria de inventário e potencial. Ele não altera o código existente e não afirma que funcionalidades foram executadas ou validadas quando isso não aparece na evidência observada.

## Síntese executiva

Repositório 'ghostworks-atlas' é um pacote de dados de pesquisa (v1) que contém 887 trajetórias de embeddings de satélite (2018–2024) organizadas como sequências de 6 cenas de 128 dimensões, metadados CSV, matrizes auxiliares (PCA, deltas, matrizes de Markov) e ao menos um notebook de 'quickstart'. É um artefato de pesquisa pequeno e autocontido, orientado a experimentos comparativos entre representações de movimento (trajectories) e posições finais (snapshots). Não há código de produção, nem infraestrutura de deploy, nem testes automáticos observáveis no dossiê.

## Domínio e propósito aparente

Propósito aparente: fornecer um dataset e exemplos mínimos para investigar se 'movimento' (trajetória de embeddings) contém mais sinal do que 'posição' ao comparar mudanças em lugares. Domínios: sensoriamento remoto / Earth Observation, análise de representações (embeddings), aprendizado de dinâmicas/manifolds, estatística espacial e tarefas de recuperação por similaridade temporal.

## Indicadores do snapshot

| Indicador | Valor |
|---|---:|
| Arquivos contabilizados | 17 |
| Tamanho no snapshot | 21132577 bytes |
| Último commit observado | 75c056c68d0687086acf8c106fe40c9b9376f148	2026-06-20T06:10:36+00:00	Initial commit: GhostWorks Atlas v1 |
| Prioridade sugerida | alta |

## Evidências observadas

- README.md presente com descrição do conteúdo, árvore de arquivos e 'one-sentence pitch' sobre trajetórias de 6 lugares distintos e pergunta de pesquisa.
- DATASET_CARD.md e DATA_DICTIONARY.md listados no README (existência de documentação de dataset e dicionário de campos).
- notebooks/01_quickstart.ipynb contém código que importa numpy, pandas, matplotlib, scikit-learn e carrega '../data/trajectories_scenes.npy' e '../data/trajectories_metadata.csv'; define função trajectory_similarity que usa cosine_similarity e calcula similaridade média por cena.
- Lista de arquivos em data/ com tipos e formas reportadas no README: trajectories_scenes.npy (887, 6, 128); X_traj.npy (887, 768); X_delta.npy (4435, 128); X_pca_res_global.npy (5322, 128); X_pca_curvas.npy (120, 6); etc. (essas formas são explicitamente mostradas no README/dossiê).
- Metadados do GitHub no dossiê: criado em 2026-06-20, branch main, descrição: '887 satellite embedding trajectories across 6 unrelated land-transformation phenomena.'; último commit 'Initial commit: GhostWorks Atlas v1'.
- Arquivos de dados binários (.npy) e CSVs presentes no repositório (lista de caminhos e tamanhos no dossiê).
- Notebook quickstart afirma 'no internet, no GEE, no GPU' e lista dependências mínimas, sugerindo reprodutibilidade local sem serviços externos.

## Ativos e capacidades

- Dataset compacto com 887 trajetórias representadas como sequências (trajectories_scenes.npy) prontas para carregar localmente.
- Metadados tabulares (trajectories_metadata.csv) e dicionário de dados que permitem entendimento de colunas/fields (DATA_DICTIONARY.md).
- Artefatos derivados e auxiliares: X_traj.npy (flattened/concatenated trajs), X_delta.npy (passos/deltas), representações PCA (X_pca_res_global.npy, X_pca_curvas.npy), pares de estado transição (pares_stt.npy), matriz de transição Markov e tabela (matriz_markov.npy, markov_transition_table.csv), precursor_features.csv, vector labels (estado_t / estado_tp1).
- Notebook demonstrativo (01_quickstart.ipynb) que exemplifica como carregar os dados, executar uma tarefa de similaridade por movimento e visualizar resultados — útil como exemplo didático e ponto de entrada para experimentos.
- Documentação de alto nível: README, DATASET_CARD.md (prováveis notas de validade/limitações) e DATA_DICTIONARY.md fornecem contexto e especificações do dataset.

## Maturidade observável

Baixa a moderada (research-grade). Evidência: o repositório contém o conjunto de dados completo e um notebook de exemplo, com documentação de dataset e dicionário de dados, o que o torna utilizável para experimentos reproduzíveis localmente. Limitações de maturidade observáveis: ausência de pipeline de ingestão/transformação versionado, ausência de scripts reutilizáveis (só há notebooks e arquivos de dados), ausência de licença visível, sem testes automatizados, sem CI/CD nem containers, sem metadados formatados (por ex. metadata.json), e sem mecanismo de publicação (DOI, release). O status declarado no README indica 'v1' e 'research byproduct' — ou seja, não pronto para produção. Inferência justificada: por não haver código para servir/treinar/avaliar em produção nem infraestrutura declarada, não é apropriado para uso em produto direto sem trabalho adicional.

## Potencial de aproveitamento

- Incluir o dataset na família LuxVerso/GhostWorks como ativo de benchmark para tarefas de 'movie retrieval' (recuperação por padrão de movimento) e comparação de representações temporais vs snapshot; serve como base para pesquisas e tutoriais.
- Usar como conjunto de validação/benchmark para modelos que aprendem representações temporais (Siamese para sequências, modelos contrastivos para trajetórias) ou para testar estimadores de dimensão intrínseca e detecção de atratores.
- Criar componentes reutilizáveis: (a) um pequeno pacote Python para carregar os dados, expor APIs para similaridade de trajetórias; (b) scripts de pré-processamento e visualização para integração em pipelines GhostWorks; (c) notebooks adicionais demonstrando tarefas de avaliação/treino.
- Converter o quickstart em pipelines automatizados (tests + GitHub Actions) e publicá-lo com DOI (Zenodo) para facilitar citação em artigos e rastreabilidade.
- Construir uma demo web/serviço interno (API) que permita consultas por 'movimento similar' para explorar uso em produtos analíticos, com controles de privacidade e agregação.

## Riscos e lacunas

- Licença ausente no dossiê: não é possível saber condições de uso, redistribuição ou integração comercial. (evidência: nenhum arquivo LICENSE listado).
- Governança de dados e proveniência incompletas: embora exista DATASET_CARD.md, não há metadados machine-readable (p.ex. schema JSON, README de provenance, checksums) para verificar origem, versions ou integridade dos binários. (evidência: presença de DATASET_CARD.md, mas falta de metadata formal ou checksums).
- Possível sensibilidade geográfica/ética: datasets de mudanças terrestres e menção a locais como 'Yanomami_Mining' podem implicar riscos de exposição de comunidades vulneráveis ou atividades ilegais; não há documentação pública de avaliação de riscos/privacidade no dossiê. (inferência baseada em nomes de ecossistemas presentes no notebook/README).
- Reprodutibilidade parcial: notebook indica que não precisa de internet e as dependências são listadas em texto, mas não há requirements.txt / environment.yml / container, nem notebook executado (células sem outputs), então o fluxo não foi validado automaticamente. (evidência: notebook código e falta de requirements/environment).
- Ausência de testes/CI e validação automatizada: não há sinais de GitHub Actions, testes unitários ou notebooks executados automaticamente — aumenta o risco de regressões e impede garantias de integridade dos exemplos. (evidência: nenhum arquivo .github/workflows ou pasta de testes listada).
- Falta de API/packaging: não existe um módulo Python instalável ou funções reutilizáveis fora do notebook; isso dificulta integração direta com pipelines maiores. (evidência: apenas notebooks e arquivos de dados presentes).
- Integridade dos dados: ausência de checksums/assinaturas para os arquivos .npy grandes — risco de corrupção/transferência incorreta. (evidência: nenhum arquivo de soma de verificação listado).
- Governança de contribuição/contato: não há arquivo CONTRIBUTING.md ou mantenedor claramente indicado no dossiê; limita escalabilidade da colaboração. (evidência: não listado).

## Próximos passos recomendados

- Adicionar um arquivo LICENSE apropriado imediatamente (escolher licença compatível com uso acadêmico/comercial desejado) e documentar termos de uso no DATASET_CARD.md.
- Executar avaliação de risco/privacidade: documentar quaisquer coordenadas/identificadores sensíveis, adicionar seção clara sobre riscos éticos e práticas aceitáveis de uso; aplicar redaction/agrupamento se necessário antes de publicação ampla.
- Publicar metadados machine-readable: criar um metadata.json (schema conforme Data Package ou DCAT) contendo origem, versão, data de extração, responsável, checksum (SHA256) de cada arquivo de dados e DOI quando publicado externamente (Zenodo).
- Adicionar um requirements.txt e/ou environment.yml; criar um Dockerfile mínimo para garantir reprodutibilidade do ambiente e facilitar execução do notebook em CI/serviço.
- Converter o notebook quickstart em um script de smoke test (python -m ghostworks_atlas.tests.smoke ou ./run_quickstart.py) que: carrega dados, executa as funções de similaridade e produz uma saída conhecida. Integrar esse smoke test a um workflow de GitHub Actions para rodar em cada commit/PR.
- Empacotar um módulo leve (ex.: ghostworks_atlas.loader, .utils) contendo funções para carregar arrays, validar shapes e calcular similaridade de trajetórias (com testes unitários). Isso facilita integração em pipelines GhostWorks/LuxVerso.
- Adicionar verificação de integridade (checksums) e script verify_data.py para validar os arquivos .npy/.csv após download/clone.
- Melhorar a documentação: incluir exemplos de uso programático além do notebook, adicionar um CITATION.cff e instruções de como citar o dataset; preencher o DATASET_CARD.md com seções claras sobre limitações, avaliações já realizadas e métricas de referência.
- Publicar release versionado (v1.0.0) no GitHub e considerar arquivamento em Zenodo para DOI e preservação, facilitando citação e rastreabilidade.
- Criar CONTRIBUTING.md e código de conduta para facilitar contribuições externas e estabelecer um mantenedor/contato.
- Se intenção for uso industrial/produtivo: criar uma avaliação de qualidade dos dados (coverage, missingness, estatísticas por ecosistema), tests de integridade e um plano de governança (data steward, periodicidade de atualização).
- Adicionar controles de segurança operacional simples: nenhum segredo nos arquivos, validação de permissões e revisão de dados sensíveis; se for disponibilizar API de consulta, incluir rate limiting e logs de auditoria.

## Método e limites

A leitura foi feita sobre um snapshot de profundidade 1 e sobre arquivos textuais selecionados por relevância estrutural, incluindo README, manifests e amostras de código. Dependências, notebooks, binários, dados grandes e integrações externas podem exigir uma rodada posterior de execução controlada. Nenhum código do repositório foi executado durante a auditoria.

**Fonte primária:** [ghostworks-atlas](https://github.com/viniburilux/ghostworks-atlas)
