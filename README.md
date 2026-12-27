📚 Repositório Acadêmico — Integração Google Sheets

Interface web responsiva para organizar e disponibilizar documentos, diretrizes, modelos e videoaulas diretamente de uma planilha do Google Sheets.

🚀 Funcionalidades

Sincronização dinâmica: Lê dados automaticamente de uma planilha CSV via PapaParse.

Busca e filtros: Pesquisa em tempo real e menu lateral de categorias dinâmico (atualizado pela própria planilha).

Visualização: Alternância entre modo Grade e Lista.

Vídeo integrado: Modal para assistir vídeos do YouTube sem sair da página.

Segurança: Sanitização de textos contra XSS (escapeHtml).

🛠️ Tecnologias

HTML5 & JavaScript (Vanilla ES6+)

Tailwind CSS

PapaParse

Font Awesome

⚙️ Como conectar sua planilha

Crie uma planilha no Google Sheets com os cabeçalhos na Linha 1:
Titulo | Categoria | Tipo | Descrição | Link

Vá em Arquivo → Compartilhar → Publicar na web.

Escolha o formato Valores separados por vírgula (.csv), clique em Publicar e copie o link.

No arquivo index.html, cole a URL gerada em:

const LINK_PLANILHA_CSV = 'SUA_URL_CSV_AQUI';


Salve e abra o index.html no navegador.
