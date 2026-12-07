# ENEM 2000–2026 — Dataset Multimodal

Questões objetivas do ENEM (2000 a 2026) em pares `input`/`output`, com as
imagens do enunciado e das alternativas baixadas e organizadas por ano e
aplicação. Pronto para treinar / avaliar um modelo multimodal: cada registro
que tem imagem aponta para o arquivo local com `file_path` (caminho relativo
à raiz deste repositório).

Fonte das questões: provas oficiais do INEP, via dataset público
`updated-enem-api` (fork de `enem-api`, GPL-2.0) e, para 2026, os PDFs
oficiais do INEP. As questões do ENEM são de domínio público (INEP).

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `enem_2000_2026_multimodal.json` | **Principal.** `{"data": [...]}` com os 7.411 itens do dataset texto, na mesma ordem, com `file_path`/`file_paths` quando há imagem. |
| `enem_2000_2026_imagem_resposta.json` | 387 questões cuja resposta correta é só imagem (descartadas do dataset texto). `output` é `"[resposta em imagem]"` e `file_path` aponta para a imagem da alternativa correta. |
| `image_manifest.csv` | Uma linha por uso de imagem: `file_path, source_url, year, exam, question_number, language, role, sha256, bytes, width, height`. |
| `images/<ano>-<exame>/` | As imagens. Ex.: `images/2023-regular/q100_1.jpg`. |
| `RELATORIO_IMAGENS.md` | Como as imagens foram obtidas, cobertura, falhas e limitações. |

## Esquema

```json
{
  "data": [
    {
      "input": "Um professor lança uma esfera [...] [imagem: images/2023-regular/q100_1.jpg] [...] A) ...",
      "output": "C) v = 0 e a ≠ 0 para baixo.",
      "file_path": "images/2023-regular/q100_1.jpg"
    },
    {
      "input": "Questão sem imagem [...]",
      "output": "A) ..."
    }
  ]
}
```

- `file_path` é **opcional** e omitido quando a questão não tem imagem
  (nunca `null`, nunca string vazia). É um caminho **relativo** à raiz do
  repositório, sem barra inicial.
- Quando a questão tem várias imagens, `file_path` é a primeira (a do
  enunciado, na ordem de aparição) e `file_paths` lista **todas**, na ordem
  de aparição. `file_paths` é uma extensão nossa — a ferramenta de edição
  lê `file_path`.
- No `input`, cada marcador `[imagem/gráfico na questão original]` foi
  substituído por `[imagem: <file_path>]` quando a imagem foi baixada.
  Uma única questão (ENEM 2026, Q45) manteve os marcadores: as 3 imagens
  dela pertencem à proposta de redação, não à questão (ver relatório).
- `role` no manifesto: `context` (imagem do enunciado),
  `alternative_correct` (imagem da alternativa correta) ou
  `alternative_other` (imagem de outra alternativa).

## Números

- Itens no arquivo principal: **7.411** (2000–2026, aplicação regular +
  reaplicação/digital/2ª/3ª aplicação/Belém 2025).
- Itens com `file_path`: **2426** (32.7%).
  Itens com mais de uma imagem: **424**.
- Arquivos de imagem: **5082** (385.6 MB no total;
  maior arquivo individual: 2,95 MB — abaixo do limite de 100 MB do GitHub).
- Linhas no manifesto: **5212** (uma por uso de imagem).
- Itens em `imagem_resposta`: **387**.

### Questões com imagem por ano (arquivo principal)

| Ano | Questões com imagem |
|---:|---:|
| 2000 | 30 |
| 2001 | 28 |
| 2002 | 22 |
| 2003 | 17 |
| 2004 | 34 |
| 2005 | 21 |
| 2006 | 32 |
| 2007 | 35 |
| 2008 | 29 |
| 2009 | 63 |
| 2010 | 113 |
| 2011 | 122 |
| 2012 | 133 |
| 2013 | 143 |
| 2014 | 187 |
| 2015 | 112 |
| 2016 | 193 |
| 2017 | 98 |
| 2018 | 80 |
| 2019 | 97 |
| 2020 | 152 |
| 2021 | 184 |
| 2022 | 127 |
| 2023 | 70 |
| 2024 | 96 |
| 2025 | 152 |
| 2026 | 56 |

### Imagens por ano (arquivo principal)

| Ano | Imagens |
|---:|---:|
| 2000 | 45 |
| 2001 | 36 |
| 2002 | 26 |
| 2003 | 21 |
| 2004 | 46 |
| 2005 | 37 |
| 2006 | 65 |
| 2007 | 49 |
| 2008 | 48 |
| 2009 | 69 |
| 2010 | 124 |
| 2011 | 140 |
| 2012 | 170 |
| 2013 | 190 |
| 2014 | 246 |
| 2015 | 151 |
| 2016 | 255 |
| 2017 | 108 |
| 2018 | 105 |
| 2019 | 128 |
| 2020 | 177 |
| 2021 | 243 |
| 2022 | 185 |
| 2023 | 130 |
| 2024 | 107 |
| 2025 | 170 |
| 2026 | 60 |

## Como subir ao GitHub

São dois envios: os arquivos pequenos vão por `git push` normal, e as
imagens vão como anexo de uma Release (o GitHub bloqueia `push` de
arquivos acima de 100 MB e desaconselha repositórios perto de 1 GB —
aqui são 385,6 MB só de imagens; via Release o clone fica leve e quem
precisar das imagens baixa o zip).

```bash
cd enem_multimodal
git init
git add enem_2000_2026_multimodal.json enem_2000_2026_imagem_resposta.json \
  image_manifest.csv README.md RELATORIO_IMAGENS.md
git commit -m "ENEM 2000-2026 multimodal: 7411 itens, 5082 imagens"
git branch -M main
git remote add origin https://github.com/<usuario>/<repo>.git
git push -u origin main
```

Depois, no GitHub, em **Releases → Draft a new release** (ex.: tag
`v1.0`), anexe o arquivo `enem_multimodal.zip` (379 MB, com o pacote
completo: JSONs + `images/`). Quem clonar o repositório baixa o zip da
Release, extrai na raiz do clone e os `file_path`s relativos passam a
resolver. Na descrição da Release, cole o SHA-256 do zip para quem
baixar conferir a integridade (o SHA-256 está na mensagem de entrega
do pacote; ele não está dentro deste README, porque o hash do zip
muda se o README dentro dele mudar).

As imagens **não** vão para o repositório por `git push` — ficam só
no zip da Release. Por isso não existe URL `raw.githubusercontent.com`
para uma imagem individual: quem precisar de uma imagem baixa o zip
da Release e extrai na raiz do clone. Para uso local, portanto, não
basta clonar o repositório: é preciso clonar **e** extrair o zip da
Release na raiz do clone; só então os `file_path`s relativos resolvem.

## Limitações (resumo — detalhes em `RELATORIO_IMAGENS.md`)

- **2026: só a aplicação regular.** A reaplicação (15–16 dez 2026) ainda
  não ocorreu quando o dataset foi montado.
- **ENEM 2026, Q45:** manteve 3 marcadores de imagem sem arquivo — as
  imagens pertencem à proposta de redação, não à questão.
- **2 arquivos `.latex` (ENEM 2018, Q136)** eram na verdade GIFs
  (fórmulas renderizadas) com a extensão errada no dataset de origem;
  foram salvos como `.gif`. **1 arquivo `.bmp` (ENEM 2014, Q165,
  alternativa correta)** foi convertido para `.png` sem perda.
- **130 imagens reutilizadas:** o mesmo arquivo (mesmo SHA-256) aparece
  em mais de uma questão; o manifesto registra cada uso com o mesmo
  `file_path`.
- **Imagens de 2000–2025 vieram do tarball do fork**, não do site
  `enem.dev`: em uma amostra estratificada, ~55% das URLs do site
  retornavam 404. Todas as 5.151 URLs necessárias estavam no tarball.
- As questões das imagens de resposta (`imagem_resposta`) **não têm
  `output` em texto** — o correto é a imagem apontada por `file_path`.
