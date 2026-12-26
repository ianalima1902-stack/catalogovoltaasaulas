# Iana Michele Ateliê — Catálogo interativo

## Publicação no GitHub e Vercel
1. Extraia este ZIP.
2. Envie o arquivo `index.html` e a pasta `assets` à raiz do repositório no GitHub.
3. Importe o repositório na Vercel como site estático, sem comando de build.
4. Publique. Não é necessário instalar dependências nem configurar banco de dados.

## Atualizações futuras
Todos os produtos e preços estão no array `PRODUCTS` dentro do script de `index.html`.
Os valores estão em centavos (ex.: 2490 = R$ 24,90).
As fotos ficam em `assets/`. Para inserir um vídeo, coloque o arquivo em `assets/videos/`
e acrescente à lista `media` do produto uma entrada como:
`{type:'video', src:'assets/videos/meu-produto.mp4', poster:'assets/caderno-capa.webp', alt:'Vídeo do produto'}`.

O pedido é montado localmente e encaminhado ao WhatsApp; pagamento, prazo e frete são confirmados por atendimento.
O catálogo não processa pagamentos ou recebe pedidos diretamente em um servidor.
As animações respeitam a configuração de redução de movimento do aparelho.
