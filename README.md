# Lista Oficial de Contemplados — 2ª Corrida do Legislativo

Página estática com a lista oficial dos 300 contemplados da 2ª Corrida do Legislativo
(Câmara Municipal de Goianésia · Sistema OCB/GO). Formato A4 retrato, pronta para
leitura em celular, impressão e exportação em PDF (Ctrl/Cmd + P → Salvar como PDF).

## Estrutura

```
site/
├── index.html        # documento (capa + 10 páginas de tabela)
├── support.js        # runtime de renderização
├── doc-page.js       # componente de paginação A4 / impressão
├── contemplados.js   # dados dos 300 contemplados (Posição, Nome, Modalidade)
├── vercel.json       # cache dos assets
└── assets/           # logos (Câmara, 2ª Corrida, Sistema OCB/GO)
```

## Publicar no GitHub

```bash
git init
git add .
git commit -m "Lista oficial de contemplados - 2a Corrida do Legislativo"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

## Deploy na Vercel

1. Acesse vercel.com → **Add New… → Project** e importe o repositório.
2. Em **Framework Preset** selecione **Other**.
3. Em **Root Directory** selecione a pasta `site`.
4. Deixe *Build Command* e *Install Command* vazios e *Output Directory* em branco.
5. **Deploy**.

Alternativa por linha de comando:

```bash
npm i -g vercel
cd site
vercel --prod
```

## Atualizar a lista

Edite `site/contemplados.js` — um objeto por participante:
`{"p": posição, "n": "Nome", "m": "5 KM"}`. A paginação (30 nomes por página)
e a numeração das páginas são recalculadas automaticamente.
