# +Imersion

Site institucional e loja da **+Imersion** (*Beyond the Virtual*), feito com HTML e CSS separados e um pouco de JavaScript.

## Produtos

| Produto | Descrição | Preço |
|---|---|---|
| **BVR** (Blind Virtual Reality) | Realidade virtual para pessoas cegas ou com deficiência visual | R$ 11.000,00 |
| **SENSE** (Sensory Physical Interface) | Interface sensorial adaptativa para pessoas com limitações motoras | R$ 19.000,00 |
| **URE** (Ultra Reality Experience) | Câmara de imersão ambiental | R$ 100.000,00 |

## Recursos

- Anúncio principal no topo
- Carrinho de compras com quantidade e total
- Pesquisa de produtos em tempo real
- Fale conosco e suporte no rodapé
- Linhas neon nas laterais
- Layout responsivo

## Estrutura

```
imersion/
├── index.html
├── style.css
├── img/
│   ├── logo.png
│   ├── banner.png
│   ├── bvr.png
│   ├── sense.png
│   └── ure.webp
├── .nojekyll
├── .gitignore
└── README.md
```

## Como rodar

Abra o `index.html` no navegador. Não precisa instalar nada.

## Publicar no GitHub Pages

1. Envie os arquivos para um repositório no GitHub.
2. Vá em **Settings > Pages**.
3. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`.
4. Salve. O site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Observações

O carrinho, o formulário de contato e a finalização de compra são demonstrações e não processam pagamentos nem enviam mensagens.
