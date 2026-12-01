UNI.VERSALISA — CATÁLOGO ESTÁTICO
=================================
# Uni.versalisa — Catálogo Digital

Catálogo digital desenvolvido para apresentar os produtos artesanais da **Uni.versalisa**, reunindo mandalas pintadas e tecidas, chaveiros, brincos, Acessórios e outras peças autorais.

O projeto foi desenvolvido com foco em uma navegação simples, visual intuitivo e identidade visual alinhada à proposta artesanal da marca.

## 🌐 Acesse o catálogo

**[Visualizar Uni.versalisa](https://fabianemuniz.github.io/uni-versalisa/)**

## ✨ Funcionalidades

- Apresentação dos produtos organizados por categorias.
- Galeria de imagens com navegação entre fotos.
- Visualização de detalhes, descrições e preços dos produtos.
- Modal com informações completas de cada peça.
- Botão para consultar disponibilidade diretamente pelo WhatsApp.
- Integração com Instagram.
- Banner rotativo na página inicial.
- Layout responsivo, adaptado para computadores, tablets e celulares.
- Página institucional com apresentação da marca.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estruturação das páginas.
- **CSS3:** estilização, identidade visual e responsividade.
- **JavaScript:** funcionalidades, navegação, carrosséis e exibição dinâmica dos produtos.
- **Git e GitHub:** versionamento e gerenciamento do código.
- **GitHub Pages:** hospedagem gratuita do catálogo estático.

## 📂 Estrutura do projeto

```text
uni-versalisa/
│
├── index.html
├── style.css
├── script.js
│
└── img/
    ├── acessorios/
    ├── banner/
    ├── brincos/
    ├── chaveiros/
    ├── mandala-pintada/
    ├── mandala-tecida/
```

## 💻 Como executar localmente

1. Clone este repositório:

   ```bash
   git clone https://github.com/FabianeMuniz/uni-versalisa.git
   ```

2. Abra a pasta do projeto no Visual Studio Code.
3. Instale a extensão **Live Server**.
4. Clique com o botão direito no arquivo `index.html`.
5. Selecione **Open with Live Server**.

## ⚙️ Personalização

Para atualizar o catálogo:

- **Produtos e preços:** edite os dados no array `products`, localizado em `script.js`.
- **WhatsApp:** atualize a constante `WHATSAPP_NUMBER` em `script.js`, utilizando código do país, DDD e número, sem espaços ou caracteres especiais.
- **Instagram:** atualize o endereço do perfil no arquivo `index.html`.
- **Imagens:** adicione ou substitua as fotografias dos produtos e atualize seus respectivos caminhos no código.
- **Identidade visual:** personalize cores, fontes e elementos no arquivo `style.css`.

## 🚀 Publicação

O projeto utiliza o GitHub Pages para disponibilizar o catálogo online, sem necessidade de servidor ou banco de dados.

Para atualizar a versão publicada, envie as alterações para a branch `main` do repositório.

---

**Projeto desenvolvido por Fabiane Muniz.**

Catálogo digital para divulgação e apresentação dos produtos artesanais Uni.versalisa.