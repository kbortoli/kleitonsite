# Kleiton Bortoli | Consultoria Estratégica & Podcast ERA

Website oficial e portal institucional de **Kleiton Bortoli** e do **Podcast ERA** (*Excelência • Rebeldia • Arte*).

O projeto apresenta uma identidade visual documental monocromática de alto impacto inspirada na história da Força Expedicionária Brasileira (FEB - *"A Cobra Está Fumando"*), combinando consultoria estratégica, transmissões de conteúdo, manifesto independente, loja conceito e um mapa tático interativo georreferenciado.

## Tecnologias Utilizadas

- **HTML5 & CSS3**: Estrutura semântica com layout responsivo e microinterações.
- **Tailwind CSS**: Estilização utilitária rápida via CDN.
- **Leaflet.js & OpenStreetMap**: Cartografia tática interativa com marcadores customizados, rotas aéreas e sincronização de dossiês.
- **Tipografia Google Fonts**: Fontes Oswald, Anton, Inter e JetBrains Mono.
- **SVG In-line de Alta Precisão**: Brasões, medalhão metálico do Podcast ERA e insígnias temáticas.

## Estrutura do Projeto

```
.
├── index.html          # Página principal e ponto de entrada da aplicação
├── netlify.toml        # Configuração de deploy estático e cabeçalhos de segurança no Netlify
├── README.md           # Documentação geral do projeto
└── AGENTS.md           # Guia de arquitetura e convenções técnicas para agentes de IA
```

## Execução Local

Como o site é 100% estático e não requer etapas de compilação ou build pesado, você pode executá-lo com qualquer servidor HTTP estático ou pelo Netlify CLI:

### Usando o Netlify CLI:

```bash
netlify dev --port 8889
```

### Usando Python:

```bash
python3 -m http.server 8080
```

### Usando Node (npx serve):

```bash
npx serve .
```

Acesse o navegador no endereço indicado pelo servidor (por exemplo, `http://localhost:8889` ou `http://localhost:8080`).
