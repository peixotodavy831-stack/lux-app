# Lux

Assistente por voz para Windows. Você fala, ela faz no computador. Só pede o seu sim no que é sério: senha, apagar, pagar, instalar, enviar mensagem ou usar o terminal.

**[Baixar a Lux 0.7.0](https://github.com/peixotodavy831-stack/lux-app/raw/main/Lux-0.7.0.msi)** (arquivo `.msi`, cerca de 41 MB, para Windows 10 e 11 de 64 bits)

A versão 0.8.1 está pausada: o Microsoft Defender passou a barrar o instalador, que ainda não tem assinatura digital. Ela volta depois da revisão da Microsoft. Se o seu antivírus barrar qualquer versão, não a libere; avise a gente.

![A ilha e os ajustes da Lux](lux.png)

## Como começar

1. Abra o `.msi`. Não precisa de senha de administrador. A Lux ainda não tem assinatura digital, então o Windows avisa que o fornecedor é desconhecido. Não desligue nenhuma proteção para instalar.
2. Nos Ajustes, clique em **Pegar uma chave no site**, crie uma conta grátis na Groq, cole a chave, clique em **Conectar** e em **Salvar**. Não precisa de cartão.
3. Ainda nos Ajustes, clique em **Ensinar minha voz** e leia o texto. Depois disso ela obedece só a você, mesmo com música tocando.
4. Clique em **Falar** e chame: "Lux, organiza a pasta Downloads".

Outras coisas que ela entende:

- "Abre o Chrome e pesquisa notícias de hoje."
- "Lê o que o Claude falou e faz." Ela lê a janela, mostra o plano e cumpre um passo por vez. Se travar, diga "Lux, continua".
- "Usa o Blender e faz uma cadeira de madeira." A cena é salva em Documentos, Lux, Blender, sem trocar os seus arquivos.
- "Abre o trabalho de história." Ela acha o arquivo pelo nome.
- "Abre a mensagem que acabou de chegar." Ela abre o WhatsApp já na conversa certa. Também serve "abre a mensagem da Bia" e "lê a mensagem que chegou", que ela lê em voz alta. Abrir a conversa pode marcar a mensagem como lida.

"Lux, para" ou Esc duas vezes param tudo.

## O que sai do seu computador

- Com a escuta ligada, o som das frases faladas perto do microfone vai para a Groq, para virar texto.
- Quando você dá uma ordem, vão também os textos da janela da frente, os nomes das suas pastas e os trechos da memória que tenham a ver com o assunto. Feche banco e conversas antes.
- Quando você manda ler uma janela, o texto dela vai para a IA. Quando a Lux precisa usar o mouse num programa sem botões legíveis, vai uma foto só dessa janela.
- Para abrir uma mensagem do WhatsApp, as conversas são lidas aqui mesmo e não vão para IA nenhuma. Se o WhatsApp não se deixar ler, ela pergunta antes de mandar uma foto da janela.
- Depois que ela aprende a sua voz, a fala de outras pessoas é descartada aqui mesmo, quase sempre.
- A gravação da sua voz não é guardada. Ficam só 192 números que a descrevem, neste computador, e você pode apagá-los nos Ajustes.
- A chave fica no cofre do Windows.

A Lux se atualiza sozinha a partir desta página. Dá para desligar nos Ajustes.

## Créditos

Python (PSF), comtypes (MIT), onnxruntime (MIT, Microsoft), Silero VAD (MIT), CAM++ do 3D-Speaker (Apache-2.0) e a letra Figtree (OFL).
