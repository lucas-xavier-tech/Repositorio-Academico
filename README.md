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
Titulo | Categoria | Tipo | Descrição | Link (sem acento em Titulo)

Preencha os dados a partir da Linha 2:

Titulo: Nome do documento ou vídeo.

Categoria: disciplinas, diretrizes, templates, documentos, cep, bancas ou qualquer nome novo.

Tipo: Exemplo: pdf, docx, xlsx, pptx, jpg, png, youtube ou mp4.

Descrição: Resumo breve do arquivo.

Link: URL do arquivo ou vídeo.

Vá em Arquivo → Compartilhar → Publicar na web.

Escolha Valores separados por vírgula (.csv), clique em Publicar e copie o link.

No arquivo index.html, cole a URL gerada em:

const LINK_PLANILHA_CSV = 'SUA_URL_CSV_AQUI';


Salve e abra o index.html no navegador.
