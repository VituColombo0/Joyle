# Joyle Deep Tech — Site institucional

> Site institucional da Joyle Deep Tech, empresa de pesquisa aplicada e desenvolvimento de polímeros avançados para a indústria.

![HTML/CSS/JS](https://img.shields.io/badge/stack-HTML%20·%20CSS%20·%20JS-orange) ![Servidor](https://img.shields.io/badge/servidor-Apache%20%2F%20estático-red) ![Licença MIT](https://img.shields.io/badge/licença-MIT-green)

![Página inicial](public/assets/img/image.png)

## Sobre

A Joyle Deep Tech trabalha entre a ciência de materiais e a aplicação industrial em escala: design
molecular de novos polímeros, compósitos e consultoria científica. Este repositório é o site da
empresa, feito em HTML, CSS e JavaScript puros, sem framework e sem etapa de build.

**Áreas de atuação apresentadas no site**

- Engenharia molecular de polímeros: síntese e funcionalização de cadeias sob medida.
- Materiais compósitos para os setores automotivo, aeroespacial e biomédico.
- Consultoria científica em modelagem físico-química e caracterização.

## Funcionalidades

- Apresenta as seções Início, Serviços, Sobre, Relacionamento e Contato.
- Anima o fundo com partículas e revela elementos ao rolar a página.
- Envia o formulário de contato pelo Formspree.
- Adapta o layout a desktop, tablet e celular.
- Configura tipos MIME e cache longo de imagens e fontes pelo `.htaccess` (Apache).

## Requisitos

- Navegador moderno.
- Para servir localmente: Python 3 **ou** Node.js (`npx`).
- Para produção: qualquer servidor estático (Apache aproveita o `.htaccess`).

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/VituColombo0/Joyle.git
   ```

2. Entre na pasta:

   ```bash
   cd Joyle
   ```

## Uso

Sirva a pasta e abra `http://localhost:3000`:

```bash
python3 -m http.server 3000
```

Ou com Node.js:

```bash
npx serve .
```

**Publicação**

- **Apache (hospedagem compartilhada/VPS):** envie os arquivos; o `.htaccess` já define MIME e cache.
- **Nginx, Vercel, GitHub Pages:** funciona direto; no Nginx, reproduza as regras de cache com `expires`.

## Estrutura do projeto

```text
Joyle/
├── index.html      # página única com todas as seções
├── .htaccess       # MIME e cache (Apache)
├── public/         # imagens, estruturas moleculares (SVG) e favicons
├── src/
│   ├── css/        # estilos por seção (hero, navbar, services, contact…)
│   └── js/         # animações, partículas, navbar e formulário
└── scripts/        # utilitários Python antigos de manutenção (.py.txt)
```

## Equipe

Desenvolvido por Victor Colombo para a Joyle Deep Tech.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
