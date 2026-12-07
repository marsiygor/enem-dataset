# Relatório — Imagens do ENEM 2000–2026

## 1. Fontes

- **2000–2025:** dataset público `updated-enem-api` (fork de `enem-api`,
  GPL-2.0), já baixado em `enem_build/dataset/updated-enem-api-main/`.
  Cada `details.json` traz `files` (imagens do enunciado) e, por
  alternativa, `file` (imagem da alternativa) ou `null`. As URLs apontam
  para `https://enem.dev/<exame>/questions/<id>/<uuid>.<ext>`.
- **2026:** PDFs oficiais do INEP (cópias em `enem_build/inep2026/`,
  caderno 2 Amarelo dia 1 e caderno 7 Azul dia 2), imagens embutidas
  extraídas com PyMuPDF, atribuídas à questão pela ordem de leitura do
  PDF (mesma lógica do parser `parse2026.py`).

## 2. Por que o tarball, e não o site enem.dev

Em uma amostra estratificada de 78 URLs (3 por ano, 2000–2025), **43
retornaram 404** no `enem.dev` — todos os anos 2000–2008 e parte de
2010–2025. O tarball do fork (`dataset.tar.gz`, 391 MB, 5.449 imagens)
continha **todas** as 5.151 URLs necessárias (3.077 do arquivo principal
+ 2.074 das questões de resposta em imagem). Nenhum download do site
foi necessário; nenhum falhou. Verificação de cada arquivo: status de
extração, `Content-Type`/extensão, bytes > 0 e abertura com PIL
(formato e dimensões).

## 3. Totais

- Itens no arquivo principal: 7.411; com `file_path`: 2426;
  com mais de uma imagem: 424.
- Arquivos de imagem no disco: 5082 (385.6 MB).
- Linhas no manifesto: 5212.
- Itens em `enem_2000_2026_imagem_resposta.json`: 387
  (384 do fork + 3 de 2026), todos com a imagem da alternativa correta
  baixada. Nenhum item de resposta em imagem ficou sem recuperação.
- Falhas de obtenção: **0** (tarball: 0; PDFs 2026: 0 extrações com erro).

## 4. Cobertura por ano (arquivo principal)

### Questões com imagem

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

### Imagens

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

### Questões de resposta em imagem (arquivo separado), por ano

| Ano | Questões |
|---:|---:|
| 2000 | 9 |
| 2001 | 4 |
| 2003 | 1 |
| 2004 | 1 |
| 2005 | 2 |
| 2006 | 2 |
| 2007 | 3 |
| 2008 | 2 |
| 2009 | 5 |
| 2010 | 17 |
| 2011 | 6 |
| 2012 | 21 |
| 2013 | 26 |
| 2014 | 26 |
| 2015 | 18 |
| 2016 | 24 |
| 2017 | 15 |
| 2018 | 27 |
| 2019 | 13 |
| 2020 | 37 |
| 2021 | 32 |
| 2022 | 33 |
| 2023 | 19 |
| 2024 | 19 |
| 2025 | 22 |
| 2026 | 3 |

## 5. ENEM 2026 — método e casos especiais

- Extraídas **78 imagens** dos 2 PDFs (63 de enunciado, 15 de
  alternativas), cobrindo **59 questões** (56 no arquivo principal + 3
  de resposta em imagem: Q97, Q172 e Q180, cujas 5 alternativas são
  imagens — fórmulas/gráficos).
- Conferência cruzada com o `enem-extractor`: o extrator achou 60
  imagens em 165 questões; o walker por PyMuPDF achou 78 em 59
  questões e cobre 7 das 8 questões em que o extrator não achou imagem
  mas o parser marcava `has_image` (Q2-espanhol, Q91, Q92, Q97, Q144,
  Q172, Q173). A única divergência restante é a Q45 (abaixo).
- **Q45 (dia 1): sem imagem, com 3 marcadores mantidos.** As 3 imagens
  da página 18 pertencem à proposta de redação, não à questão — o parser
  original as atribuiu à Q45 por engano. No arquivo multimodal, o `input`
  da Q45 mantém os 3 marcadores `[imagem/gráfico na questão original]`
  sem `file_path`. É o único item do arquivo principal nessa situação.
- Imagens da capa (6, 3 por PDF) e da redação (3) foram descartadas
  e não entram no pacote.
- 1 imagem precisou de fallback por renderização da região do PDF
  (xref não resolvido pelo bbox); validada com PIL normalmente.

## 6. Casos especiais (2000–2025)

- **`.latex` que era GIF (ENEM 2018, Q136):** os 2 arquivos
  `*.latex` do fork começam com `GIF89a` — são fórmulas renderizadas
  com a extensão errada. Foram salvos como `q136_1.gif` e `q136_2.gif`.
  A questão tem 3 imagens (`q136_1.gif`, `q136_2.gif`, `q136_3.png`).
- **`.bmp` convertido (ENEM 2014, Q165, alternativa correta):** o
  arquivo da alternativa correta é um BMP; foi convertido para PNG sem
  perda (`images/2014-regular/q165_*.png`). A URL original `.bmp` está
  no manifesto (`source_url`).
- **Imagens repetidas dentro da mesma questão:** 5 questões têm a mesma
  imagem 2× (bytes idênticos) — 2018 Q93, 2018 Q136, 2021 Q115, 2021
  Q157 e 2023-reaplicação Q162 (50 marcadores, 48 arquivos únicos).
  Os dois marcadores apontam para o mesmo `file_path`.
- **Deduplicação por SHA-256:** 130 usos reutilizam um
  arquivo já presente (mesmos bytes, URL diferente, em geral a mesma
  figura em aplicações diferentes). O manifesto registra cada uso com o
  mesmo `file_path`. Nenhum arquivo em `images/` ficou sem referência
  (órfãos: 0).

## 7. Validação final

- `json.load` dos dois JSONs: OK. Arquivo principal com 7.411 itens, na
  mesma ordem e com os mesmos `output`s do dataset texto (verificado
  item a item).
- Todo `file_path`/`file_paths` existe no disco; todo arquivo em
  `images/` é referenciado por ao menos um item (órfãos: 0).
- Marcadores não resolvidos: só os 3 da Q45/2026 (item 5).
- 10 imagens amostradas foram abertas e conferidas; 3 conferidas
  visualmente contra o enunciado (ver item 8).

## 8. Conferência visual (amostra)

- `images/2023-regular/q100_1.jpg` — tabela do ENEM 2023 Q100: quadro
  com as combinações de velocidade e aceleração da esfera no ponto de
  altura máxima (linhas "v = 0 / v ≠ 0", colunas de sentido), coerente
  com o enunciado.
- `images/2026-regular/q19_1.jpeg` — infográfico da Lei Rouanet (ENEM
  2026 Q19): painel vertical com dados e percentuais sobre a lei,
  coerente com o enunciado.
- `images/2000-regular/q20_1.png` — faixa estreita (386×60 px) com o
  texto da alternativa correta (E) do ENEM 2000 Q20 em duas linhas,
  cortado na borda direita na própria fonte ("...propõe o retorno ao
  lirismo do movime..." / "...propõe a criação de um novo lirismo...").
  É o arquivo tal como está no dataset de origem; o corte já vem dele.

## 9. Reprodução

Scripts (fora deste repositório, em `enem_multimodal_build/` no workspace):

- `inventory.py` — mapeia cada questão às URLs de imagem do fork.
- `walk2026.py` — extrai as imagens dos PDFs de 2026 com PyMuPDF.
- `build_all.py` — extrai do tarball, nomeia, valida e gera os JSONs,
  o manifesto e este relatório.
- `write_docs.py` — gera `README.md` e este relatório.
