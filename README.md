# RF Acabamentos – Site institucional

Site institucional responsivo desenvolvido para a **RF Acabamentos em Gesso**, empresa de Campinas/SP especializada em acabamentos em gesso e drywall. O objetivo é apresentar os serviços, mostrar projetos reais em fotos e facilitar o pedido de orçamento direto pelo WhatsApp.

**Site no ar:** https://rf-acabamentos.onrender.com

<!-- Adicione uma captura de tela do site na pasta img e remova os comentários da linha abaixo -->
<!-- ![Prévia do site](img/captura.png) -->

## Seções do site

- **Início:** apresentação da empresa, foto de destaque e formulário de orçamento.
- **Serviços:** drywall, gesso liso, gesso drywall, forro PVC, parede Eucatex, forro removível, molduras de gesso e perfil de LED.
- **Projetos em fotos:** galeria com obras realizadas.
- **Sobre a empresa:** história e números da empresa, como anos de experiência e obras entregues.
- **Contato:** telefone, WhatsApp, endereço e horário de atendimento.

## Funcionalidades

- Layout responsivo, adaptado para celular, tablet e computador
- Menu de navegação com rolagem suave entre as seções
- Formulário de orçamento que monta a mensagem e abre o WhatsApp da empresa
- Galeria de fotos com recorte proporcional, sem distorção
- Acessibilidade básica: texto alternativo nas imagens, foco visível e rótulos nos campos

## Tecnologias

- HTML5
- CSS3 (Grid, Flexbox e variáveis CSS)
- JavaScript puro, sem frameworks
- Hospedagem estática no [Render](https://render.com) com deploy automático a cada push

## Estrutura do projeto

```
rf-acabamentos/
├── index.html
├── img/
│   ├── capa.jpeg
│   └── projeto1.jpeg ...
├── LICENSE
└── README.md
```

## Como rodar localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/luizamotamc-cell/rf-acabamentos.git
   ```

2. Abra a pasta no VS Code.
3. Instale a extensão **Live Server**, clique com o botão direito no `index.html` e escolha **Open with Live Server**.

Também é possível abrir o `index.html` direto no navegador.

## Deploy

O site é publicado como **Static Site** no Render, conectado a este repositório. A configuração usada:

| Campo | Valor |
|---|---|
| Build Command | (vazio) |
| Publish Directory | `.` |

Qualquer `git push` na branch `main` atualiza o site automaticamente.

## Personalização

- **Serviços e textos:** edite diretamente no `index.html`.
- **Cores:** altere as variáveis no início do CSS (`--brand`, `--gold`, `--ink` etc.).
- **WhatsApp:** troque o número `5519982430100` no link de contato e no script do formulário.

## Licença

Consulte o arquivo [LICENSE](LICENSE).

As fotos, o nome e a marca pertencem à RF Acabamentos e são usados neste projeto com autorização da empresa.

## Autoria

Desenvolvido por **Luiza**.
