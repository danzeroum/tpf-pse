# Entrega v10 — Projeto Técnico (TPF) · PSE Suite

Versão revisada da entrega do TPF: apresentação, roteiro e documento escrito.

## Arquivos

| Arquivo | O que é |
|---|---|
| `TPF_PSE_Suite_Apresentacao_v10.pptx` | Apresentação editável (54 slides). O roteiro está nas notas de cada slide |
| `TPF_PSE_Suite_Apresentacao_v10.pdf` | A mesma apresentação em PDF (54 páginas) |
| `roteiro_expandido_v10.md` | Fala de cada slide, com página e tempo (total 24:49 em voz sintética) |
| `TPF_PSE_Suite_Documento_Projeto_Tecnico_v10.md` | Documento escrito: Intervenção (P0–P5, DMN-1 a DMN-4), Monitoramento e Avaliação, Riscos, Referências e Anexos |
| `TPF_PSE_Suite_Documento_Projeto_Tecnico_v10.pdf` | O mesmo documento em PDF |
| `anexos/mapeamento_sugerido_58_checks_v10.xlsx` | 58 checks → controle comum, ISO/IEC 27001, ISO/IEC 27701, NIST PF, NIST CSF, LGPD e OWASP |
| `anexos/diagramas/`, `anexos/diagramas_v10/` | Diagramas BPMN usados pelo documento: renderizações dos SVGs originais de `pse-suite/docs/processos`, sem redesenho (o P3 é a versão do commit `b5ed2a6`) |
| `legendas_v10.srt`, `capa_v10.png`, `tabela_tempos_v10.md` | Legendas, capa e tempos por slide do vídeo de referência |

## O que fica fora deste repositório

- **O DOCX do documento escrito**: o repositório é público, e o DOCX de submissão fica fora dele (ver `docs/12-proposta-inicial-tpf.md`). O `.md` e o `.pdf` têm o mesmo conteúdo.
- **O vídeo de referência (65 MB)**: é gerado por computador (voz e imagens sintéticas), serve só de referência para a gravação e não é a entrega.

## Leitura

- A PSE Suite emite fatos técnicos que podem ser ligados a controles por um mapeamento externo e versionado, a validar pelo auditor; o check prova só a parte técnica. É uma prática, não um selo.
- **Códigos ISO/NIST da planilha e do slide "Do apito ao controle do auditor"**: mapeamento sugerido pelo catálogo do common-controls; validar com o auditor.
- **Normas citadas no caso da exceção**: vêm do material do curso.
  - ISO/IEC 27002:2022, controle 5.3.
  - ABNT NBR ISO/IEC 27701:2025, cláusula 6.1.3. É projeto em consulta nacional e não tem valor normativo.

## Base factual

- `pse-suite`: ramo principal no commit `b5ed2a6`, versão v0.24.0, sem release publicada (as tags públicas param na v0.3.0).
- `common-controls`: catálogo de controles comuns e perfis, como sugestão de analista a revisar.
