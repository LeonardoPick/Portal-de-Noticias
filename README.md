# Tech News — Portal de Notícias

Página inicial de um portal de notícias voltado para tecnologia, estruturada com CSS Grid para organizar destaques, reportagens mais lidas, notícias sobre inteligência artificial e espaço publicitário.

## Captura de Tela

![Página inicial do portal Tech News](docs/preview.png)

## Funcionalidades

- **Cabeçalho e Navegação por Categorias**: Barra superior com menu, logotipo, busca e menu secundário de categorias tecnológicas (Inteligência Artificial, Blockchain, Hologramas, Internet, Vestíveis, Realidade Aumentada, Realidade Virtual).
- **Grade de Destaques**: Seção principal com matéria em destaque e quatro notícias secundárias organizadas em grade assimétrica.
- **Mais Lidas da Semana**: Grade de quatro colunas com cartões de notícias e etiquetas de categoria.
- **Destaques de Inteligência Artificial e Barra Lateral**: Coluna principal dedicada a artigos de IA combinada com barra lateral contendo espaço publicitário e lista de novidades rápidas.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Marcação HTML das seções do portal (`header`, `featured`, `weekly`, `ai` e `aside`). |
| `styles/index.css` | Ponto de entrada CSS que centraliza a importação das folhas de estilo. |
| `styles/global.css` | Variáveis de cor, fontes, reset de estilos e regras base de tipografia e imagens. |
| `styles/header.css` | Estilização da barra superior primária e da barra secundária de categorias. |
| `styles/sections.css` | Definição das grades, sobreposições de gradiente e cartões de notícias das seções principais. |
| `styles/utility.css` | Classes utilitárias de layout (`grid`, `grid-flow-col`, `grid-cols-2`, espaçamentos e tipografia). |
| `assets/` | Logotipo (`Logo.svg`), ícones vetoriais em `assets/icons/` e imagens das matérias e anúncio em `assets/imagens/`. |

## Tecnologias Utilizadas

- HTML5
- CSS3 (CSS Grid e variáveis CSS)

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/Portal-de-Noticias.git
```

2. Abra o arquivo `index.html` no navegador ou utilize um servidor local:

```bash
python -m http.server 8080
```
