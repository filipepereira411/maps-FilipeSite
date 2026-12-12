# Rota EV (Sem APIs de Mapas) + Consulta Matrícula & VIN (MatriculAZ API)

Página web estática (`rota-matriculaz.html`) que combina **mapas gratuitos sem chaves de API** (OpenStreetMap + Leaflet + OSRM) com a **API REST do MatriculAZ.pt** para consultar veículos tanto pela **Matrícula** como pelo **VIN (número de chassi)** antes da viagem entre o Hotel Atismar (Quarteira) e o MAR Shopping Algarve (Loulé/Almancil).

## Funcionalidades Principais

1. **Identificação de Veículo Dual (Matrícula + VIN):**
   - **Deteção Automática:** O campo de pesquisa reconhece automaticamente se o utilizador introduziu uma matrícula portuguesa (ex: `AA-00-AA`) ou um VIN de 17 caracteres (ex: `5YJ3E1EA1NF000000`), permitindo também alternar manualmente no seletor.
   - **Endpoints MatriculAZ:**
     - Consulta por Matrícula: `POST https://api.matriculaz.pt/api/vehicles/data/license-plate`
     - Consulta por VIN: `POST https://api.matriculaz.pt/api/vehicles/data/vin`
   - **Cartão Técnico:** Apresenta Marca, Modelo, Versão, Matrícula, VIN associado, Tipo de Energia/Combustível e Potência.
2. **Mapa e Roteamento Sem Chaves API:**
   - **Leaflet.js + OpenStreetMap:** Visualização interativa sem necessidade de conta Google Cloud ou faturação.
   - **OSRM (Open Source Routing Machine):** Cálculo automático da distância real e do tempo de viagem.

## Pontos do Percurso

- **Origem:** Hotel Atismar — Av. Francisco Sá Carneiro, Quarteira (`37.0663, -8.0988`).
- **Carregamento:** Tesla Supercharger Loulé — Parque exterior do MAR Shopping Algarve, Av. Algarve 3 (`37.0984, -7.9972`, 16 postos até 250 kW).
- **Destino Final (a pé):** Loja Celeiro — MAR Shopping Algarve, Piso 0, Loja 0.47 (`37.0998, -7.9961`, aberto diariamente das 10h00 às 23h00).

## Como Utilizar

1. Guarde o código num ficheiro `rota-matriculaz.html` e abra-o no navegador.
2. O mapa e o traçado da rota funcionam imediatamente sem configuração.
3. Para consultar por Matrícula ou VIN:
   - Obtenha a sua chave Bearer em MatriculAZ.pt.
   - Cole a chave no campo indicado na página (ou guarde-a permanentemente no atributo `value="SUA_CHAVE"` do `<input id="matriculazKey">` no HTML).
   - Escreva a **Matrícula** ou o **VIN** e clique em **Consultar**.
