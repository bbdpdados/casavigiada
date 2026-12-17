# Casa Vigiada — Simulador de Reality 3D

Jogo/simulador de reality show em 3D, em português, executado diretamente no navegador.

## Como jogar

1. Abra o arquivo `index.html` em um navegador atualizado.
2. Use os controles da tela para explorar a casa e interagir com o jogo.
3. Alterne entre as opções de câmera disponíveis (visão geral, terceira pessoa e primeira pessoa).
4. Acompanhe o elenco, as redes sociais, a popularidade, o queridômetro e o diário pelos botões da interface.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub, por exemplo `casa-vigiada`.
2. Envie `index.html` e `README.md` para a raiz do repositório.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/(root)`, depois clique em **Save**.
6. Aguarde a publicação. O endereço normalmente será:

   `https://SEU-USUARIO.github.io/casa-vigiada/`

   Troque `SEU-USUARIO` pelo seu nome de usuário do GitHub e `casa-vigiada` pelo nome do repositório.

## Sobre o projeto

- O projeto está organizado em um único arquivo HTML, com estilos CSS e JavaScript incorporados.
- A renderização 3D utiliza a biblioteca Three.js, incluída no próprio arquivo.
- O progresso do jogo é armazenado localmente no navegador (`localStorage`). Isso significa que o salvamento não é automaticamente sincronizado entre dispositivos ou navegadores.
- O desempenho pode variar conforme o aparelho e o navegador; a experiência 3D pode exigir mais do celular.

## Estrutura

```text
casa-vigiada/
├── index.html
└── README.md
```

## Observação

Este README descreve a versão do jogo enviada junto com este pacote. Faça uma cópia de segurança do `index.html` antes de substituir versões publicadas.
