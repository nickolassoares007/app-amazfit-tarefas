# App Amazfit Tarefas

Lista de tarefas para o **Amazfit Bip 6** que avisa sozinha. A tarefa aparece na tela na hora dela, com um botão para marcar como feita.

![Telas do app](tarefas-telas.png)

*As tarefas da imagem são de exemplo.*

## O que aparece sozinho

- **Na hora da tarefa**: a tela acende na cor da tarefa e o relógio vibra uma vez. Toque em **Feito** ou **Adiar 1 h**. Sem resposta, avisa mais uma vez depois de 10 minutos.
- **Ao acordar**: resumo do dia. Se o relógio não perceber que você acordou, o resumo vem às 9:01.
- **Às 22:01**: o que não foi feito, com o botão **Já fiz**. O resto passa para o dia seguinte.

## Como usar

- **+** cria uma tarefa. Fale ou digite a frase inteira, com dia e hora.
- **Bolinha** marca como feita.
- **Tocar no resto da tarefa** abre a edição: título, dia, hora, repetição e lixeira.

A lista tem três partes, nesta ordem: **Uma vez só**, **Sem horário** e **Repetem**. A tarefa de uma vez some depois de feita. A que repete fica marcada e volta no próximo dia dela. Feita ou apagada por engano, o **Desfazer** fica 5 segundos no lugar da linha.

### Frases que ele entende

| Você fala | Ele cria |
|---|---|
| Buscar pacote hoje às quatro da tarde | Buscar pacote, hoje, 16:00 |
| Pagar a luz toda segunda às nove | Pagar a luz, toda segunda, 09:00 |
| Levar o lixo toda terça e quinta às sete da noite | Levar o lixo, toda terça e quinta, 19:00 |
| Ler 20 páginas todo dia às 21h | Ler 20 páginas, todo dia, 21:00 |
| Trocar o filtro dia 10 de janeiro | Trocar o filtro, 10 de janeiro, sem hora |
| Comprar pilha | Comprar pilha, sem dia nem hora |

## Como instalar

1. Salve a imagem `qrcode-app-amazfit-tarefas.png` na galeria do celular.
2. No app Zepp, abra **Perfil > Configurações > Sobre** e toque 7 vezes no ícone da Zepp. Se você já fez isso para outro app, pule.
3. Volte ao **Perfil**, abra o **Bip 6** e desça até **Modo desenvolvedor**.
4. Abra o leitor de QR code, toque no botão da galeria e escolha a imagem.
5. Confirme a instalação. Se o relógio pedir permissão, aceite.
6. Abra o app uma vez e crie uma tarefa. É aí que os avisos começam a valer.

![QR code de instalação](qrcode-app-amazfit-tarefas.png)

### Colocar o cartão de atalho

No app Zepp, abra o **Bip 6 > Cartões de atalho** e adicione **Tarefas**. No relógio, dá para fazer o mesmo em **Configurações**, no fim da tela de cartões.

O cartão mostra as duas próximas tarefas de hoje. Dá para marcar como feita ali mesmo.

### Colocar a tela de deslize

No relógio, abra **Configurações > Preferências** e procure os apps de atalho, que abrem ao deslizar o mostrador para os lados. Adicione **Tarefas**. O nome desse menu pode mudar conforme a versão do sistema.

## Limites

- Com o **Não perturbe** ou o **modo sono** ligado, o relógio pode segurar o aviso e a vibração.
- Cabem 40 tarefas, com títulos de até 40 letras.
- A lista fica só no relógio e não conversa com a lista de tarefas da Amazfit.

## Antes de instalar uma versão nova

Atualizar pode apagar a lista. No fim da lista, toque em **Fazer cópia** e leia os códigos com a câmera do celular. As tarefas viram texto. Para recriar, fale ou digite cada linha no **+**.

## O que é cada arquivo

| Arquivo | Para que serve |
|---|---|
| `tarefas-1.zip` | O app pronto. É ele que o QR code baixa. Não mude o nome nem apague. |
| `qrcode-app-amazfit-tarefas.png` | QR code de instalação |
| `tarefas-telas.png` | Imagem das telas |
| `tarefas-codigo.zip` | Código-fonte |

## Versões

- **0.1.0**: primeira versão, de teste.
