# Ἐγχειρίδιον — Manual de Epicteto (Edição em Rolo)

Site estático em página única inspirado no modelo de **rolo** da [Pedra Angular](https://pedraangular.app.br/rolo/epicteto-encheiridion-grc-heinrich-schenkl-1916.html), reunindo os **53 capítulos** do *Enchiridion* de Epicteto para leitura contínua, estudo e publicação direta no **GitHub Pages**.

---

## Sobre a Obra e Fonte

- **Título:** Ἐγχειρίδιον (*Enchiridion* / Manual de Epicteto)
- **Autor:** Epictetus (Epicteto)
- **Edição de referência:** Heinrich Schenkl (Leipzig: Teubner, 1916), via Perseus Digital Library, Tufts University
- **Idioma original:** Grego antigo (`grc`)
- **Identificador (Pedra Angular):** `epicteto-encheiridion-grc-heinrich-schenkl-1916`
- **URN:** `urn:cts:greekLit:tlg0557.tlg002.perseus-grc2`
- **DOI (Pedra Angular, v1.0.0):** `10.5281/zenodo.23068915`
- **Licença da fonte:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

## Funcionalidades do Site

O site é um arquivo HTML único e autônomo (sem necessidade de build, banco de dados ou servidor backend), com:

- **Leitura em rolo:** os 53 capítulos do *Enchiridion* com sumário lateral interativo e opção de expandir ou recolher capítulos.
- **Temas de leitura:** alternância entre **Pergaminho**, **Noite** e **Petróleo**.
- **Controle tipográfico:** ajuste dinâmico do tamanho da fonte (`A−` / `A+`).
- **Leitura em voz alta:** reprodução de áudio via síntese de fala do navegador (`▶ Ouvir o rolo` / `■ Parar`). *(Nota: em ambientes de pré-visualização embutida/iframe, o navegador pode restringir a síntese de voz; após publicar no GitHub Pages ou abrir o `index.html` diretamente no navegador, o recurso funciona normalmente com as vozes instaladas no sistema.)*
- **Busca e filtros:** pesquisa por termos e filtragem por eixo estoico.
- **Preferências de estudo:** alternância de exibição de termos/excertos em grego antigo, notas de estudo estoico e redefinição de progresso e favoritos locais.
- **Ficha catalográfica:** metadados completos da edição e formato de citação (incluindo BibTeX).

---

## Estrutura Sugerida do Repositório

```text
.
├── index.html   # Arquivo HTML do site (renomeie o arquivo exportado para index.html)
└── README.md    # Documentação do repositório
```

---

## Como Publicar no GitHub Pages

1. **Crie um repositório** no GitHub (por exemplo, `manual-de-epicteto`).
2. **Adicione os arquivos:** baixe o arquivo HTML do site, renomeie-o para `index.html` e coloque-o na raiz do repositório junto com este `README.md`.
3. **Envie para o GitHub** (substitua `<seu-usuario>` pelo seu nome de usuário no GitHub):

```bash
git init
git add index.html README.md
git commit -m "Publica edição em rolo do Manual de Epicteto"
git branch -M main
git remote add origin https://github.com/<seu-usuario>/manual-de-epicteto.git
git push -u origin main
```

4. **Ative o GitHub Pages:**
   - Acesse **Settings → Pages** no repositório.
   - Em **Build and deployment**, selecione **Deploy from a branch**.
   - Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
   - Em poucos minutos, o site estará acessível em `https://<seu-usuario>.github.io/manual-de-epicteto/`.

---

## Como Citar a Edição de Referência

```bibtex
@misc{pa-epicteto-encheiridion-grc-heinrich-schenkl-1916,
  author       = {Epictetus},
  title        = {Ἐγχειρίδιον},
  note         = {URN urn:cts:greekLit:tlg0557.tlg002.perseus-grc2},
  howpublished = {Pedra Angular (org. Διαφορεύς), versão 1.0.0},
  doi          = {10.5281/zenodo.23068915},
  url          = {https://pedraangular.app.br/rolo/epicteto-encheiridion-grc-heinrich-schenkl-1916.html}
}
```
