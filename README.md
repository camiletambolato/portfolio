# Portfólio Scrapbook — Camile Tambolato

**Projeto Integrador Final | Técnico em Desenvolvimento de Sistemas**  
**Unidade Curricular:** CSS – Estilização e Interfaces Web

---

## 1. Identificação do Projeto e Estudante

* **Projeto:** Portfólio Web Pessoal (Capa Interativa, Arquivo de Projetos e Sobre Mim)
* **Estudante:** Camile Tambolato
* **Curso:** Técnico em Desenvolvimento de Sistemas
* **Unidade Curricular:** CSS – Estilização e Interfaces Web

---

## 2. Objetivo e Público-Alvo

* **Objetivo do portfólio:** Apresentar de forma organizada e visualmente marcante minha trajetória inicial no desenvolvimento web, projetos práticos, habilidades técnicas, cursos complementares e currículo, unindo identidade estética própria com navegação funcional e exportação em PDF.
* **Público-alvo:** Docentes e avaliadores do curso técnico, recrutadores, colegas da área de tecnologia, clientes ou visitantes interessados em conhecer meus projetos front-end e de sistemas, bem como meu repertório criativo.

---

## 3. Tecnologias Utilizadas

* **HTML:** Estruturação semântica das páginas (`index.html`, `projetos/projetos.html` e `sobreMim/sobreMim.html`), navegação, formulários/botões interativos e acessibilidade básica (`aria-label`, `aria-expanded`).
* **CSS:** Estilização visual, layouts, efeitos de papelaria/scrapbook, responsividade e regras de impressão (`@media print`).
* **JavaScript (Vanilla):** Interatividade do fichário de pastas (`projetos.html`) e montagem dinâmica do portfólio completo para impressão/exportação em PDF (`exportarPortfolioCompleto`).

---

## 4. Recursos CSS Aplicados e Onde Foram Utilizados

* **Gradiente (`linear-gradient` / `radial-gradient`):** Aplicado na composição de fundos, sombras e nuances de papel/textura ao longo das folhas, superfícies e elementos decorativos em `style.css` e `projetos.css`.
* **Columns (`columns` / `column-count` / `column-gap`):** Utilizado para organizar blocos textuais ou listagens em múltiplas colunas em seções de leitura do portfólio *(ajuste aqui caso tenha aplicado em uma seção específica do `style.css` ou `sobreMim.css`)*.
* **Animation (`@keyframes` e `animation`):** Empregado em movimentos sutis e destaques visuais de elementos da interface/capa em `style.css`.
* **Transition (`transition`):** Aplicado nos estados de hover e foco (`:hover`, `:focus`) em botões, abas do fichário, cards e links de navegação para suavizar deslocamentos, cores e elevações.
* **Border Image (`border-image`):** Utilizado para compor bordas estilizadas/decorativas em molduras ou painéis temáticos do layout.
* **Font Face (`@font-face` e tipografia web):** Configuração de fontes personalizadas/locais via `@font-face` (quando houver arquivos em `fonts/`) combinada às fontes tipográficas (`Alex Brush`, `Courier Prime` e `Montserrat`) para contrastar títulos cursivos, estética de máquina de escrever e leitura limpa.
* **Paged Media (`@page` e `@media print`):** Configurado para controlar margens, quebras de página, preservação de cores/fundos (`print-color-adjust: exact`) e ocultação de elementos de interface (`no-print`) durante a exportação/impressão do portfólio em PDF.

---

## 5. Estrutura de Arquivos do Projeto

```text
├── index.html                  # Página principal (capa de caderno, apresentação e exportação)
├── style.css                   # Estilos principais da capa, navegação e impressão
├── imagens/                    # Imagens, ilustrações PNG, prévias de projetos e ícones
├── arquivos/                   # Arquivos para download (ex.: currículo em PDF)
├── favicon_io/                 # Ícones de favorito (favicon)
├── projetos/
│   ├── projetos.html           # Fichário interativo de projetos, janela de habilidades e cursos
│   └── projetos.css            # Estilos da página de projetos, abas, janela e cursos
└── sobreMim/
    ├── sobreMim.html           # Página "Sobre Mim" └── projetos.css            # Estilos da página sobreMim.