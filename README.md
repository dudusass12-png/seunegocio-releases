# SeuNegócio — Instaladores

Este repositório guarda **apenas os arquivos de instalação (APK)** do aplicativo
SeuNegócio, o PDV que roda no celular do balcão.

Ele é público por um motivo específico: o aplicativo se atualiza sozinho, e para
isso o celular precisa conseguir baixar o arquivo sem fazer login. Um
repositório privado devolveria um erro de autenticação em vez do instalador.

**O código-fonte do aplicativo não está aqui e continua fechado.**

## Como instalar

1. Abra o link do instalador pelo próprio celular
2. Toque no arquivo baixado
3. Se o Android perguntar, autorize a instalação desta origem

A partir da versão 1.0, o aplicativo avisa sozinho quando há versão nova — não é
mais preciso receber o arquivo por mensagem.

## Sobre os números de versão

O nome que aparece na tela (`1.0`, `1.0.1`) é para leitura. Existe também um
número interno que o Android usa e que **só aumenta**: ele é o que impede o
sistema de instalar uma versão antiga por cima de uma mais nova.
