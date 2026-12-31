# Evoluir Sem Feed

Landing page estática da comunidade **Evoluir Sem Feed**: um conteúdo curto por dia, às 6h30, em um dos seis pilares do desenvolvimento, sem feed e sem scroll infinito.

## Produção

https://evoluir-sem-feed.vercel.app

## Estrutura

- `index.html` — página completa, com HTML, CSS e JavaScript no mesmo arquivo.
- Não há etapa de build nem dependências de pacote.
- A única dependência externa é a fonte carregada do Google Fonts.
- Os botões de entrada apontam para o convite da comunidade no WhatsApp.

## Desenvolvimento local

Abra `index.html` no navegador ou sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Deploy

O projeto da Vercel se chama `evoluir-sem-feed`. A primeira publicação foi feita por upload direto do `index.html`; depois de conectar este repositório ao projeto, novos pushes na branch de produção devem gerar deploy automaticamente.
