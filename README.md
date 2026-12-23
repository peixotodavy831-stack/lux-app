# Lux

Assistente por voz para Windows. Você fala, ela faz no computador. Só pede o seu sim no que é sério: senha, apagar, pagar, instalar, enviar mensagem ou usar o terminal.

**[Baixar a Lux 0.4.0](https://github.com/peixotodavy831-stack/lux-app/raw/main/Lux-0.4.0.msi)** (arquivo `.msi`, cerca de 50 MB, para Windows 10 e 11 de 64 bits)

![A ilha e os ajustes da Lux](lux.png)

## Como começar

1. Abra o `.msi`. Não precisa de senha de administrador. A Lux ainda não tem assinatura digital, então o Windows avisa que o fornecedor é desconhecido. Não desligue nenhuma proteção para instalar.
2. Nos Ajustes, clique em **Pegar uma chave no site**, crie uma conta grátis na Groq, cole a chave, clique em **Conectar** e em **Salvar**. Não precisa de cartão.
3. Ainda nos Ajustes, clique em **Ensinar minha voz** e leia o texto. Depois disso ela obedece só a você, mesmo com música tocando.
4. Clique em **Falar** e chame: "Lux, organiza a pasta Downloads".

"Lux, para" ou Esc duas vezes param tudo.

## O que sai do seu computador

- Com a escuta ligada, o som das frases faladas perto do microfone vai para a Groq, para virar texto.
- Quando você dá uma ordem, vão também os textos da janela da frente, os nomes das suas pastas e os trechos da memória que tenham a ver com o assunto. Feche banco e conversas antes.
- Depois que ela aprende a sua voz, a fala de outras pessoas é descartada aqui mesmo, quase sempre.
- A gravação da sua voz não é guardada. Ficam só 192 números que a descrevem, neste computador, e você pode apagá-los nos Ajustes.
- A chave fica no cofre do Windows.

A Lux se atualiza sozinha a partir desta página. Dá para desligar nos Ajustes.

## Créditos

Python (PSF), comtypes (MIT), onnxruntime (MIT, Microsoft), Silero VAD (MIT), CAM++ do 3D-Speaker (Apache-2.0) e a letra Figtree (OFL).
