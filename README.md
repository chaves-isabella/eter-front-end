<p align="center">
  <img src="src/assets/images/logo.svg" alt="Logo do ÉTER" width="80">
</p>

# ÉTER | O sabor de uma lenda

Landing page de um restaurante fictício de culinária regional brasileira, inspirada nas lendas do folclore. Cada região do Brasil é uma jornada completa, da entrada à sobremesa, baseada apenas nas lendas daquela região.

Projeto desenvolvido para a disciplina de **Linguagem de Marcação** do **SENAI**, com planejamento no Figma e implementação em HTML e CSS.

> **Aviso:** o ÉTER é um restaurante fictício. Endereço, telefone, e-mail, redes sociais e preços são ilustrativos. O formulário de reserva é apenas visual e não envia dados.

## Autora

Isabella Nascimento Chaves

## Sumário

- [Objetivo](#objetivo)
- [Tecnologias](#tecnologias)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Seções da página](#seções-da-página)
- [Identidade visual](#identidade-visual)
- [Acessibilidade](#acessibilidade)
- [Como executar](#como-executar)
- [Créditos e licenças](#créditos-e-licenças)
- [Projeto fictício](#projeto-fictício)

## Objetivo

Apresentar o conceito do restaurante, destacar os pratos de cada região e facilitar o acesso às informações do estabelecimento, com foco em identidade visual, estrutura semântica, responsividade e experiência do usuário.

## Tecnologias

- **HTML5**: estrutura semântica (`header`, `nav`, `main`, `section`, `footer`).
- **CSS3**: variáveis CSS (`:root`), Flexbox e pseudoclasses (`:hover`, `:focus-visible`).
- **Google Fonts**: Cinzel Decorative (títulos) e Lato (texto).
- **Figma**: planejamento, Style Guide, wireframe e protótipo de alta fidelidade.
- **Git e GitHub**: controle de versão.

## Estrutura de pastas

```
Eter/
├── index.html
├── README.md
└── src/
    ├── assets/
    │   └── images/      # imagens, símbolos e logo (JPG e SVG)
    └── styles/
        ├── global.css   # reset e variáveis (:root)
        └── style.css    # estilos das seções
```

## Seções da página

1. **Cabeçalho**: logo, menu de navegação e botão "Reservar Mesa".
2. **Hero**: título, subtítulo e botão "Desvendar Sabores", sobre foto com sombra em gradiente.
3. **Sobre (De onde nasce a experiência)**: foto da mesa posta, texto de apresentação e botão "Conhecer os pratos".
4. **Cardápio**: três colunas, uma por região (Norte, Nordeste e Sudeste), com três pratos cada, cada um ligado a uma lenda.
5. **Reserva (Uma mesa à sua espera)**: formulário com nome, telefone, e-mail, data, horário e número de pessoas.
6. **Rodapé**: faixa de imagem, navegação, localização com link para o mapa, horário e contato.

## Identidade visual

O projeto segue um Style Guide definido no Figma, com as cores e fontes transformadas em variáveis CSS no arquivo `global.css`.

### Cores

| Uso | Cor | Variável |
|---|---|---|
| Fundo | `#0F0F14` | `--cor-fundo` |
| Texto | `#F5F0E6` | `--cor-texto` |
| Texto sobre dourado | `#0F0F14` | `--cor-texto-sobre-dourado` |
| Destaque (dourado) | `#D4A017` | `--cor-detalhes` |
| Hover do dourado | `#BA8C14` | `--cor-dourado-hover` |
| Superfície | `#1A1D26` | `--cor-superficie` |
| Foco | `#F5F0E6` | `--cor-foco` |
| Região Norte | `#153B17` | `--cor-regiao-norte` |
| Região Nordeste | `#4D1F1A` | `--cor-regiao-nordeste` |
| Região Sudeste | `#163966` | `--cor-regiao-sudeste` |

**Tipografia:**
- Títulos: Cinzel Decorative (`--fonte-titulo`)
- Texto: Lato (`--fonte-texto`)
## Acessibilidade

- Tags semânticas e hierarquia de títulos (`h1` a `h4`).
- `alt` descritivo nas imagens relevantes e `alt=""` nas decorativas.
- Rótulos (`label`) ligados aos campos do formulário.
- Contorno de foco visível na navegação por teclado (`:focus-visible`).
- Contraste de texto sobre os fundos escuros acima de 4,5:1.

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/eter.git
   ```
2. Abra a pasta `Eter`.
3. Abra o arquivo `index.html` no navegador (duplo clique ou arrastando para a janela).

Não há dependências nem instalação. A conexão com a internet é necessária apenas para carregar as fontes do Google Fonts.

## Créditos e licenças

- **Fontes:** Cinzel Decorative e Lato, Google Fonts (licença SIL Open Font License).
- **Ícones:** instagram.svg e demais ícones, [inserir a fonte e a licença usadas].
- **Imagens dos pratos, da mesa, da reserva e da mata:** geradas com IA para fins didáticos.
- **Emblema (rosa dos ventos) e logo:** criados com auxílio de IA e desenhados para este projeto.

## Projeto fictício

Todas as informações do restaurante (nome, pratos, preços, endereço, telefone, e-mail e redes sociais) são fictícias e foram criadas apenas para fins de estudo e portfólio.

---

Desenvolvido por Isabella Nascimento Chaves, 2026.