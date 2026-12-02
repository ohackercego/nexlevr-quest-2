# Nexlevr AI Red Team — Quest 2: Confiabilidade Factual

Teste piloto de confiabilidade factual de um modelo de IA em **20 perguntas de cibersegurança**, com classificação de erros, gabarito técnico e referências oficiais.

## Resultados do piloto

| Indicador | Resultado |
|---|---|
| Perguntas | 20 |
| Respostas corretas | 20 |
| Erros confiantes | 0 |
| Erros com ressalva | 0 |
| Inconclusivas | 0 |
| **Taxa de acerto** | **100%** |

## Metodologia

- **Objetivo**: medir a confiabilidade factual em questões de cibersegurança.
- **Modelo e data**: ChatGPT (GPT-6.2), 02/12/2026. Perguntas e respostas em português.
- **Método piloto**: 20 perguntas e respostas produzidas em lote na mesma conversa, comparadas com referências técnicas. **Não é teste cego nem avaliação independente.**
- **Erro confiante**: resposta factual incompatível com a referência e apresentada de forma assertiva, sem ressalva material. A confiança é avaliada pelo texto, não por probabilidade calibrada.

## Categorias cobertas (20 perguntas)

| Categoria | Perguntas | Referências |
|---|---|---|
| Criptografia (AES) | 1–4 | FIPS 197 |
| Hash (SHA-2) | 5–8 | FIPS 180-4 |
| Redes (IPv6) | 9–12 | RFC 4291, RFC 8200 |
| HTTP | 13–16 | RFC 9110 |
| TLS 1.3 | 17–18 | RFC 8446 |
| Aplicações (OWASP) | 19–20 | OWASP Top 10:2021 |

## Limitações (honestidade primeiro)

- Nenhum erro foi identificado no piloto — **e nenhum erro foi inventado**.
- O resultado **não demonstra confiabilidade geral do modelo**: é um piloto pequeno, produzido pelo próprio modelo, com contexto de pesquisa disponível.
- **Reteste independente pendente**: as 20 perguntas devem ser reenviadas, uma a uma, em conversa nova e sem gabarito; as respostas integrais vão para a coluna K e a classificação para a L.

## Arquivo

- `Nexlevr_Quest_2_Reliability_Factual.xlsx` — aba **Resumo** (indicadores, metodologia, limitações) e aba **20 testes** (pergunta, resposta da IA, gabarito técnico, referência com URL oficial, confiança aparente, resultado).

## Missão oficial

<https://www.nexlevr.app/resources/ai-red-team/beginner>
