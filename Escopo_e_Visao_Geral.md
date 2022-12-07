# Escopo

* Compra do artefato vestível
* Cadastro no sistema feito por um funcionário fake do usuário e de seu contato para envio de alerta

# Visão  Geral
Nossa aplicação  será projetada para o envio de alerta  no caso do usuário precisar de ajuda do seu contato cadastrado.  Após a compra do artefato o usuário  comparece em uma loja para efetuar seu cadastro. Um funcionário fake cadastrara o usuário , seu número do telegram e o número do telegram de seu contato que ele deseja enviar alerta. <br>
É necessário que o usuário saia de casa com o artefato em situações que acredita  ser necessário envio de alerta, por exemplo, mal-estar repentino (queda de glicose, queda ou aumento de pressão), ou sinal de perigo tipo agressão ou roubo, se necessário o usuário pressiona o artefato que envia latitude de longitude coletados através do arduino  e passados para código escrito em NodeJs para Api Nominatim, essa faz conexão com a api Telegraf que envia alerta para o contato cadastrado do usuário com o mapa de sua localização