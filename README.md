# Loja Primeiros Passos — site

Recriação versionável do site da **Primeiros Passos** (enxoval de bebê em Cuiabá/MT),
hoje no ar em https://www.lojaprimeirospassosbebe.com.br/

## Baseline v1 — página atual (2026-12-22)

Esta é a **v1 (baseline)**: uma recriação estática e fiel da página como ela está
no ar em 22/12/2026 — mesmo conteúdo, mesma ordem de seções, mesmos textos:

- Hero com H1, nota 5,0 e 1.194 avaliações no Google, endereço e horários
- Horário especial de Natal (21 a 26/12)
- 6 categorias com CTA de WhatsApp por categoria (mensagem pronta)
- "Comprar é simples" em 3 passos (sem entrega própria; retirada ou Uber)
- História da loja (família no mesmo local desde 1975)
- Avaliações, Como chegar (endereço e tabela de horários) e FAQ (5 perguntas)
- CTA final de WhatsApp

As otimizações de SEO, o redesign e os apelos comerciais **ainda não** foram
aplicados — eles entram nas próximas etapas, cada uma no seu commit, para que
qualquer mudança possa ser revertida.

> Dados da loja usados nesta baseline (não inventar além disto):
> Rua 13 de Junho, 22 — Centro, Cuiabá (MT), em frente à Praça da República ·
> WhatsApp (65) 98157-3895 · seg–sex 8h–18h, sáb 8h–17h · desde 1975 ·
> nota 5,0 no Google (~1.194 avaliações) · sem entrega própria.

## Estrutura de pastas

```
primeiros-passos-bebe/
├── index.html            # página única (HTML semântico)
├── assets/
│   └── css/
│       └── style.css     # visual simples, mobile-first, sem frameworks
└── README.md
```

## Como rodar localmente

Opção 1 — abrir o arquivo direto no navegador:

```
open index.html        # ou dê dois cliques no arquivo
```

Opção 2 — servidor estático simples (recomendado, igual ao comportamento no ar):

```
cd primeiros-passos-bebe
python3 -m http.server 8000
# acesse http://localhost:8000
```

## Convenção de versionamento

O trabalho anda em **etapas**, uma por commit, para poder reverter qualquer
passo sem perder os anteriores:

| Etapa | Conteúdo | Tag |
|---|---|---|
| 1. Baseline | Página atual, fiel, como está no ar | `v1` |
| 2. SEO | Title/meta otimizados, hierarquia de títulos, Schema.org (LocalBusiness + FAQPage), Open Graph, alt texts, canonical | `v2` |
| 3. Design | Redesign visual sobre a mesma estrutura/conteúdo | `v3` |
| 4. Apelos comerciais | Ajustes de conversão e apelos comerciais (CTAs, provas sociais, campanhas) | `v4` |

Regras:

- Um commit por etapa (ou por ajuste isolado dentro da etapa), com mensagem
  dizendo a etapa e o que mudou. Ex.: `seo: adiciona Schema.org LocalBusiness e FAQPage`.
- Ao fechar uma etapa, criar a tag correspondente (`v1`, `v2`, ...).
- Para reverter uma etapa inteira: `git revert` do(s) commit(s) dela ou
  `git checkout v<n>` para voltar ao estado da tag.
- Nunca misturar duas etapas no mesmo commit (ex.: SEO + design juntos) —
  é isso que permite desfazer uma sem desfazer a outra.
