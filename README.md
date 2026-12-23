# Lux

Assistente por voz para Windows. Você fala, ela faz no computador. Só pede o seu sim no que é sério: senha, apagar, pagar, instalar, enviar mensagem ou usar o terminal.

**[Baixar a Lux 0.8.1](https://github.com/peixotodavy831-stack/lux-app/raw/main/Lux-0.8.1.msi)** (arquivo `.msi`, cerca de 41 MB, para Windows 10 e 11 de 64 bits)

![A ilha e os ajustes da Lux](lux.png)

## Como começar

1. Abra o `.msi`. Não precisa de senha de administrador. A Lux ainda não tem assinatura digital, então o Windows avisa que o fornecedor é desconhecido. Não desligue nenhuma proteção para instalar.
2. Nos Ajustes, clique em **Pegar uma chave no site**, crie uma conta grátis na Groq, copie a chave e cole com Ctrl+V. Ela reconhece a empresa e conecta sozinha; depois é só **Salvar**. Não precisa de cartão. Tem chave de outra IA? Deixe em **Todas** e cole também: ela usa as duas.
3. Ainda nos Ajustes, clique em **Ensinar minha voz** e leia o texto. Depois disso ela obedece só a você, mesmo com música tocando.
4. Diga "Ei, Lux, organiza a pasta Downloads". Ela já abre ouvindo, sem clique. Para calar o microfone, use o botão da ilha ou Ctrl+Alt+L.

Parada, ela é uma bolinha. Arraste para onde não atrapalhe e clique nela para escrever.

Ela separa ordem de conversa pelo nome: "Lux, como você está?" é papo com ela; sem o nome, é ordem ou texto para escrever.

Outras coisas que ela entende:

- "Abre o Chrome e pesquisa notícias de hoje."
- "Abre o Chrome, vai e abre o Discord." Ela volta para a aba que já está aberta ou entra direto no site.
- "Manda mensagem pro João no Discord e fala oi, tudo bem?" Ela acha a conversa, escreve e espera o seu sim para enviar. Também serve para o WhatsApp.
- "Fecha o Chrome", "minimiza tudo", "aumenta o volume", "próxima música", "clica em Entrar", "fecha essa aba".
- "Lux, quem é você?", "Lux, qual é o nome da sua memória?" Ela conhece a própria ficha, e você muda a página "Quem é a Lux" quando quiser.
- "Lê o que o Claude falou e faz." Ela lê a janela, mostra o plano e cumpre um passo por vez. Se travar, diga "Lux, continua".
- "Usa o Blender e faz uma cadeira de madeira." A cena é salva em Documentos, Lux, Blender, sem trocar os seus arquivos.
- "Abre o trabalho de história." Ela acha o arquivo pelo nome.
- "Abre a mensagem que acabou de chegar." Ela abre o WhatsApp já na conversa certa. Também serve "abre a mensagem da Bia" e "lê a mensagem que chegou", que ela lê em voz alta. Abrir a conversa pode marcar a mensagem como lida.

"Lux, para" ou Esc duas vezes param tudo.

## O que sai do seu computador

- A escuta fica ligada desde que ela abre. O som das frases faladas perto do microfone vai para a Groq, para virar texto. Se você desligar, ela lembra e abre desligada da próxima vez.
- Quando você dá uma ordem, vão também os textos da janela da frente, os nomes das suas pastas e os trechos da memória que tenham a ver com o assunto. Feche banco e conversas antes.
- Quando você manda ler uma janela, o texto dela vai para a IA. Quando a Lux precisa usar o mouse num programa sem botões legíveis, vai uma foto só dessa janela.
- Para abrir uma mensagem do WhatsApp, as conversas são lidas aqui mesmo e não vão para IA nenhuma. Se o WhatsApp não se deixar ler, ela pergunta antes de mandar uma foto da janela.
- Depois que ela aprende a sua voz, a fala de outras pessoas é descartada aqui mesmo, quase sempre.
- A gravação da sua voz não é guardada. Ficam só os números que a descrevem, neste computador, e você pode apagá-los nos Ajustes. Eles se ajustam um pouco com o uso.
- O que ela ouviu e fez fica anotado num diário neste computador. Se algo der errado, **Ajustes, Copiar relatório** copia um resumo sem chaves e sem conversas do WhatsApp ou do Discord; leia antes de mandar para alguém.
- A chave fica no cofre do Windows.

A Lux se atualiza sozinha a partir desta página. Dá para desligar nos Ajustes.

## Créditos

Python (PSF), comtypes (MIT), onnxruntime (MIT, Microsoft), Silero VAD (MIT), CAM++ do 3D-Speaker (Apache-2.0) e a letra Figtree (OFL).
