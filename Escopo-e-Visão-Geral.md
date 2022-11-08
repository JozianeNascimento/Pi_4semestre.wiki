# Escopo
* Realização de cadastro do usuário por um funcionário em loja física através de formulário;
* Através do  cadastro inserir  contato de confiança do usuário  para  quando ele  solicitar ajuda;
* O usuário e seu contato precisam baixar o telegram e informar seu numero;
* O usuário precisara ir até a loja atualizar seu número e o número  de seu contato de confiança se necessário;
* O contato de confiança recebera uma mensagem de confirmação para finalizar o cadastro;

# Visão Geral
Nosso sistema será projetado  para facilitar o pedido de ajuda por pessoas  que necessitam de auxilio adicional, seja por deficiência (ocasional ou definitiva), idade avançada, alguma alterção na saúde (hipertensos, que correm risco de mal súbito) e pessoas que se sintam ameaçadas por terceiro em situações específicas (assalto, agressão física ou sexual). O pedido de ajuda é feito através de toque em botão, ou pulseira  o sistema  pegara coordenadas latitude / longitude através do arduino e enviara para Api Nominatim através de código escrito em Node.js a api enviara os dado para a Api Telegraf que enviara mensagem template para o contato de confiança informando que o usuário precisa de ajuda e o mapa da localização gerado através  da Latitude/longitude enviada para  Api Nominatim


