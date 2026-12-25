# Guia para testar o ECHO

[English version](TESTING.md)

Obrigado por testar! Você não precisa entender de programação: jogue como jogaria qualquer jogo e conte o que aconteceu.

## 1. Baixe e abra

1. [Baixe a versão mais nova para Windows](https://github.com/samirgsp/echo-game-downloads/releases/latest/download/ECHO-windows.zip) (zip, 44 MB).
2. Clique no arquivo com o botão direito e escolha **Extrair tudo**.
3. Abra `ECHO.exe`. Ele não instala nada.
4. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**. O aviso surge porque o arquivo não tem assinatura digital.

Precisa de Windows 10 ou 11 de 64 bits e placa de vídeo com Vulkan.

**Já jogou uma versão anterior?** Baixe de novo e escolha **Continuar** no menu. Seu progresso é mantido.

## 2. Jogue

Dá para jogar sozinho, com um companheiro que segue suas ordens, ou em dupla no mesmo computador. Vale teclado ou controle, e o jogo mostra na tela os botões do aparelho que você está usando.

### No teclado

| | Sozinho | Em dupla: Mara | Em dupla: Jonah |
|---|---|---|---|
| Andar, subir e descer | WASD ou setas | WASD | setas |
| Pular | Espaço | Espaço | Shift |
| Proteger-se dos tiros | W, parado | W, parado | seta para cima, parado |
| Usar ou segurar | E ou Enter | E | Enter |
| Ferramenta | F | F | Ctrl |

Sozinho: **T** troca de personagem; **1** siga, **2** espere, **3** ajude. **Esc** pausa. **F4**, no menu, muda o idioma.

### No controle (novo na versão 0.1.2)

Funciona com controles de Xbox e de PlayStation (DualSense e DualShock 4), por cabo ou Bluetooth.

| | Xbox | PlayStation |
|---|---|---|
| Andar, subir e descer | analógico esquerdo ou direcional | analógico esquerdo ou direcional |
| Pular | A | ✕ |
| Usar ou segurar | X | □ |
| Ferramenta | RB | R1 |
| Pausa | Start | Options |
| Sozinho: trocar de personagem | LB | L1 |
| Sozinho: siga ou espere | B | ○ |
| Sozinho: ajude | Y | △ |
| Nos menus: confirmar, voltar, mudar o idioma | A, B, Y | ✕, ○, △ |

**Em dupla**, antes de começar, o jogo pergunta quem é quem: cada pessoa aperta um botão no seu controle, ou **E** (Mara) e **Enter** (Jonah) no teclado. Com os dois dentro, um de vocês aperta de novo para começar. Podem ser dois controles, um controle e o teclado, ou só o teclado.

**O controle ainda não foi testado com aparelhos de verdade**, só por simulação. Se você tem um, seu relato vale ouro. Diga o modelo, se estava no cabo ou no Bluetooth, e repare:

- se os botões mostrados na tela são os do seu controle (com a Steam aberta, um controle de PlayStation pode aparecer como de Xbox);
- se o jogo pausa e avisa quando o controle desliga, e volta quando você religa;
- em dupla, se cada controle move só o seu personagem.

O que mais ajuda saber:

- onde você travou, e por quanto tempo;
- o que não entendeu;
- o que quebrou, ficou feio ou lento;
- do que gostou, para não mudarmos.

## 3. Conte o que encontrou

Cada problema ou ideia vira uma "issue": uma ficha pública, com número, que dá para acompanhar até ser resolvida.

1. Entre na sua conta do GitHub, ou [crie uma, de graça](https://github.com/signup).
2. Veja na [lista](https://github.com/samirgsp/echo-game-downloads/issues) se alguém já contou o mesmo. Se sim, comente ali: "aconteceu comigo também" já ajuda.
3. Se não, [abra uma ficha nova](https://github.com/samirgsp/echo-game-downloads/issues/new/choose), escolha **Encontrei um problema** ou **Tenho uma ideia** e preencha.
4. Faça uma ficha para cada assunto.

Um bom relato diz o capítulo, o que você fez logo antes e o que esperava que acontecesse. Para mandar uma foto da tela, aperte **Windows + Shift + S** e cole na ficha com **Ctrl + V**.

**O jogo fechou sozinho?** Aperte **Windows + R**, cole `%APPDATA%\Godot\app_userdata\ECHO\logs` e arraste o arquivo `godot.log` para a ficha.

## Dois pedidos

- **Não conte o final.** As fichas são públicas, e outras pessoas ainda vão jogar.
- **Não escreva dados pessoais**, como telefone, endereço ou e-mail.
