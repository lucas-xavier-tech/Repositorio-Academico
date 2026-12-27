# 📚 Repositório Acadêmico — Integração Google Sheets

Interface web responsiva desenvolvida para organizar e disponibilizar documentos, diretrizes, modelos e videoaulas de um programa de Mestrado (incorporada originalmente via **Google Sites**).

> 🔒 **Aviso de Privacidade:** Por motivos de segurança e privacidade, o link e os dados da planilha real utilizada em produção foram **removidos** deste repositório. A demonstração ao vivo roda com dados fictícios (`USE_DEMO_DATA = true`).

## 🚀 Funcionalidades

* **Sincronização dinâmica com Google Sheets:** Lê os dados diretamente de uma planilha publicada em formato CSV usando **PapaParse**.
* **Busca em tempo real:** Filtra documentos por título ou descrição instantaneamente.
* **Navegação por categorias:** Menu lateral dinâmico com contadores automáticos (`Disciplinas`, `Diretrizes`, `Modelos e Templates`, `Documentos`, `CEP` e `Bancas`).
* **Alternância de visualização:** Modo **Grade** (cards) e modo **Lista**.
* **Modal de vídeo integrado:** Reprodução direta de tutoriais do YouTube sem sair da página.
* **Proteção contra XSS:** Sanitização de textos renderizados dinamicamente (`escapeHtml`).

## 🛠️ Tecnologias Utilizadas

* **HTML5 & JavaScript (Vanilla ES6+)**
* **Tailwind CSS** (estilização responsiva)
* **PapaParse** (leitura e conversão de CSV do Google Sheets para objetos JavaScript)
* **Font Awesome** (ícones dinâmicos por tipo de arquivo)

## ⚙️ Como funciona a integração real com o Google Sheets

Na versão de produção, a planilha deve conter as colunas:
`Titulo` | `Categoria` | `Tipo` | `Descrição` | `Link`

1. No Google Sheets, acesse **Arquivo → Compartilhar → Publicar na web**.
2. Selecione o formato **Valores separados por vírgula (.csv)**.
3. No arquivo `index.html`, altere `USE_DEMO_DATA` para `false` e cole a URL gerada em `LINK_PLANILHA_CSV`.