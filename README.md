# FLIXIO | Catálogo de filmes e séries

Projeto de interface inspirado em catálogos de streaming. Usa HTML, CSS e módulos JavaScript, sem framework de front-end. O catálogo é local; não há conta de streaming, reprodução de filmes completos, nem integração com um provedor de IA nesta versão.

## O que você pode explorar

- Selecione ou crie um perfil de demonstração. Perfis e favoritos são salvos no navegador, não sincronizados em um servidor.
- Navegue por carrosséis, filtre por tipo de conteúdo ou procure pelo título.
- Abra os detalhes de um item, adicione-o à lista do perfil e assista ao trailer incorporado do YouTube quando disponível.
- A página registra um service worker para cache de recursos. Trailers e imagens hospedados fora do projeto ainda podem precisar de internet.

**Demonstração:** [FLIXIO na Vercel](https://project-netflix-com-ia.vercel.app).

## Como executar

Sirva o diretório em HTTP para carregar os módulos. Por exemplo, com Python instalado:

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000`. Não há etapa de build. Para testar as funções utilitárias com Node.js, rode `npm test`; a suíte cobre extração de ID do YouTube, formatação e cálculos determinísticos, não a reprodução no navegador.

[app.js](app.js) inicia a interface; [js/components/](js/components/) agrupa as telas e os cartões; [js/data.js](js/data.js) contém os dados de exemplo; [js/state.js](js/state.js) persiste o estado local.

**Autor:** [Diego Vieira](https://github.com/diegovieiradv). **Licença:** [MIT](LICENSE).
