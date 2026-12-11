# Guia Técnico de Arquitetura — Kleiton Bortoli & Podcast ERA

Este documento serve como referência de arquitetura, padrões e convenções adotadas no projeto para agentes de IA e desenvolvedores em sessões futuras.

## 1. Visão Geral da Arquitetura

O projeto foi concebido como uma Single-Page Application (SPA) estática de alto desempenho, orientada a conteúdo e sem etapas de compilação intermediárias desnecessárias.

- **Ponto de Entrada**: `index.html` na raiz do repositório.
- **Deploy**: Publicação direta via Netlify CDN conforme configurado no `netlify.toml` (`publish = "."`).
- **Assets Gráficos**: Todos os grafismos principais (medalhões, emblemas, silhuetas e carimbos) utilizam SVGs inline e CSS puro para garantir carregamento instantâneo, independência de arquivos binários pesados e fidelidade em qualquer densidade de pixels.

## 2. Paleta de Cores e Identidade Visual

O design segue uma estética documental em preto e branco com acentos metálicos e chumbo inspirada na documentação da FEB:

- `--era-bg-black`: `#080808` (Fundo primário)
- `--era-bg-charcoal`: `#111110` (Superfície secundária)
- `--era-bg-surface`: `#161616` (Superfície de cartões)
- `--era-silver-light`: `#f4f4f2` (Texto principal e destaque claro)
- `--era-silver-mid`: `#b5b5b0` (Metadados e textos secundários)
- `--era-border-metal`: `#2f2f2d` (Bordas metálicas)
- `--era-steel-bright`: `#dcdcd6` (Destaque de aço)
- `--era-bronze-accent`: `#c5b37a` (Acento discreto bronze/ouro envelhecido)

## 3. Módulos e Componentes do `index.html`

1. **Header & Navegação (`.kb-header`)**:
   - Barra sticky com backdrop-blur.
   - Navegação por âncoras (`#manifesto`, `#servicos`, `#conteudo`, `#era`, `#loja`, `#mapa-tatico`, `#comunidade`, `#contato`).
   - Gaveta mobile (`#mobile-menu-drawer`) controlada via JavaScript vanilla.

2. **Hero (`.kb-hero`)**:
   - Título principal com gradiente metálico escovado.
   - Quadro documental FEB/ERA com SVG detalhado do pracinha e insígnia da Força Expedicionária Brasileira.
   - Faixa ticker contínua animada via CSS (`@keyframes kbMarch`).

3. **Seções de Conteúdo**:
   - `#manifesto`: Apresentação doutrinária e as 3 fases (Observar, Decodificar, Transformar).
   - `#servicos`: Apresentação dos modelos de Consultoria, Assessoria e Comunidade.
   - `#conteudo`: Integração e links para os canais oficiais (YouTube e Instagram).
   - `#era`: Apresentação do Podcast ERA com medalhão circular e lema *Excelência • Rebeldia • Arte*.
   - `#loja`: Conceitos visuais de vestuário e produtos da marca em CSS puro.
   - `#mapa-tatico`: Cartografia tática com Leaflet.
   - `#comunidade`: Bloco de terminal interativo com tipografia mono militar.
   - `#contato`: Links diretos e utilitário para cópia de domínio com feedback instantâneo.

4. **Cartografia Tática (`initTacticalMap`)**:
   - Inicializado no evento `load`.
   - Utiliza Leaflet 1.9.4 com tiles do OpenStreetMap estilizados em escala de cinza/alto contraste via filtros CSS.
   - Rota geodésica em traços conectando a base da Serra Gaúcha a São Paulo e à região histórica de Monte Castelo / Montese na Itália.
   - Dossiês sincronizados bidirecionalmente: clicar no marcador foca a ficha lateral e vice-versa.
   - HUD dinâmico de coordenadas que atualiza a latitude e longitude com base no cursor.

## 4. Convenções e Boas Práticas

- Mantenha quaisquer novos textos dentro do tom sóbrio, estratégico e afiado que caracteriza a marca.
- Evite adicionar dependências pesadas de Node ou bundlers que aumentem o tempo de build sem necessidade.
- Para novas rotas ou páginas, crie subdiretórios com seus respectivos arquivos `index.html` ou integre seções âncora adicionais.
