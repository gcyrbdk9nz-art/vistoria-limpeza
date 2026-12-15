# Limpeza em dia (nome provisório)

Vistoria de limpeza (banheiros e salas): foto com data, hora, local, nome, GPS e endereço gravados na imagem.
Funciona sem internet; envia planilha + fotos (.zip) pelo WhatsApp.

- Lista de locais: `locais-base.json` (atualmente FICTÍCIA). Nova `versao` = o app troca a lista.
- Tudo fica no aparelho (IndexedDB). Única chamada externa: OpenStreetMap/Nominatim (só coordenadas).
