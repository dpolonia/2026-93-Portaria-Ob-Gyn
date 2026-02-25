# 05 — Integração Google Maps API

## Objetivo

Visualizar num mapa interativo todos os hospitais do SNS com UOG, coloridos segundo o nível de contingência atual, com clusters por região e drill-down para informação detalhada.

## 1. Obtenção da API Key

### Via Google Cloud Console

1. Ir a https://console.cloud.google.com/apis/credentials
2. Clicar "Create Credentials" → "API Key"
3. Restringir a key:
   - **Application restrictions:** HTTP referrers
     - `http://localhost:3000/*` (desenvolvimento)
     - `https://uog-dashboard.web.app/*` (produção)
     - `https://claude.ai/*` (se usado como artifact)
   - **API restrictions:** Restringir a:
     - Maps JavaScript API
     - Geocoding API
     - Places API (New)

### Via gcloud CLI

```bash
# A API key para Maps é gerada no Console (não via CLI)
# Mas pode-se verificar:
gcloud services api-keys list --project=uog-dashboard-prod
```

## 2. Integração no Frontend React

### Instalação

Para projetos React standalone:
```bash
npm install @vis.gl/react-google-maps
```

Para artifacts no Claude.ai, usar o script diretamente:
```html
<script src="https://maps.googleapis.com/maps/api/js?key=API_KEY&libraries=marker,places"></script>
```

### Componente Base (Modo Artifact)

```jsx
// src/components/HospitalMap.jsx
import { useState, useEffect, useRef } from 'react';

const GOOGLE_MAPS_API_KEY = 'YOUR_API_KEY_HERE'; // Em produção: env var

// Coordenadas dos hospitais com UOG (dados estáticos)
const HOSPITALS = [
  { id: 'hsmarta', name: 'Hospital de Santa Marta (CHLC)', lat: 38.7206, lng: -9.1364, nivel: 'III' },
  { id: 'maternidade_alfredo_costa', name: 'MAC - Maternidade Alfredo da Costa', lat: 38.7368, lng: -9.1417, nivel: 'III' },
  { id: 'hbraga', name: 'Hospital de Braga', lat: 41.5541, lng: -8.4032, nivel: 'II' },
  { id: 'hsjoao', name: 'Hospital de São João', lat: 41.1826, lng: -8.6017, nivel: 'III' },
  { id: 'hcoimbra', name: 'CHUC - Maternidade Bissaya Barreto', lat: 40.2112, lng: -8.4265, nivel: 'III' },
  // ... completar com todos os hospitais com UOG
];

// Cores por nível de contingência
const CONTINGENCY_COLORS = {
  'NORMAL': '#22C55E',  // green
  '1A': '#F59E0B',      // amber
  '1B': '#F97316',      // orange
  '1C': '#EF4444',      // red
  '2': '#991B1B',       // dark red
  '3': '#000000',       // black
};

export default function HospitalMap({ contingencyData }) {
  const mapRef = useRef(null);
  const [map, setMap] = useState(null);

  useEffect(() => {
    // Carregar Google Maps script dinamicamente
    if (!window.google) {
      const script = document.createElement('script');
      script.src = `https://maps.googleapis.com/maps/api/js?key=${GOOGLE_MAPS_API_KEY}&libraries=marker`;
      script.async = true;
      script.onload = () => initMap();
      document.head.appendChild(script);
    } else {
      initMap();
    }
  }, []);

  function initMap() {
    const mapInstance = new window.google.maps.Map(mapRef.current, {
      center: { lat: 39.5, lng: -8.0 }, // Centro de Portugal
      zoom: 7,
      mapId: 'UOG_DASHBOARD_MAP', // Para Advanced Markers
    });
    setMap(mapInstance);
    addMarkers(mapInstance);
  }

  function addMarkers(mapInstance) {
    HOSPITALS.forEach(hospital => {
      const contingency = contingencyData?.[hospital.id] || 'NORMAL';
      const color = CONTINGENCY_COLORS[contingency];
      
      const marker = new window.google.maps.marker.AdvancedMarkerElement({
        map: mapInstance,
        position: { lat: hospital.lat, lng: hospital.lng },
        title: hospital.name,
        content: createMarkerContent(color, hospital.nivel),
      });

      // InfoWindow com detalhes
      const infoWindow = new window.google.maps.InfoWindow({
        content: `
          <div style="padding:8px;max-width:250px;">
            <strong>${hospital.name}</strong><br/>
            Nível: ${hospital.nivel}<br/>
            Contingência: <span style="color:${color};font-weight:bold;">${contingency}</span>
          </div>
        `,
      });
      
      marker.addListener('click', () => {
        infoWindow.open({ anchor: marker, map: mapInstance });
      });
    });
  }

  function createMarkerContent(color, nivel) {
    const el = document.createElement('div');
    el.style.cssText = `
      width: 30px; height: 30px; border-radius: 50%;
      background: ${color}; border: 2px solid white;
      display: flex; align-items: center; justify-content: center;
      color: white; font-weight: bold; font-size: 11px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.3);
    `;
    el.textContent = nivel;
    return el;
  }

  return (
    <div ref={mapRef} style={{ width: '100%', height: '500px', borderRadius: '8px' }} />
  );
}
```

## 3. Geocodificação de Hospitais

Para obter coordenadas de hospitais não mapeados:

```javascript
async function geocodeHospital(address) {
  const response = await fetch(
    `https://maps.googleapis.com/maps/api/geocode/json?` +
    `address=${encodeURIComponent(address)}&` +
    `region=pt&` +
    `key=${GOOGLE_MAPS_API_KEY}`
  );
  const data = await response.json();
  if (data.results.length > 0) {
    return data.results[0].geometry.location; // { lat, lng }
  }
  return null;
}
```

## 4. Tabela Estática de Hospitais com UOG

Esta tabela deve ser mantida em `src/data/hospitals.js` e incluir todos os hospitais de Portugal continental com urgência de obstetrícia e ginecologia. Fonte: Portal do SNS + dataset `caracterizacao-das-valencias-de-urgencia`.

```javascript
export const UOG_HOSPITALS = [
  // Região Norte
  { id: 'ulsam', name: 'ULS do Alto Minho - Hospital de Viana do Castelo', lat: 41.6918, lng: -8.8344, nivel: 'I', uls: 'Alto Minho', nuts_ii: 'Norte' },
  { id: 'ulsaad', name: 'ULS do Alto Ave - Hospital de Guimarães', lat: 41.4412, lng: -8.2911, nivel: 'I', uls: 'Alto Ave', nuts_ii: 'Norte' },
  { id: 'hbraga', name: 'Hospital de Braga', lat: 41.5541, lng: -8.4032, nivel: 'II', uls: 'Braga', nuts_ii: 'Norte' },
  { id: 'chsj', name: 'Centro Hospitalar Universitário de São João', lat: 41.1826, lng: -8.6017, nivel: 'III', uls: 'São João', nuts_ii: 'Norte' },
  { id: 'chup', name: 'Centro Hospitalar Universitário do Porto - MJD', lat: 41.1475, lng: -8.6094, nivel: 'III', uls: 'Santo António', nuts_ii: 'Norte' },
  // ... COMPLETAR com todos os hospitais
  // Região Centro
  // Região LVT
  // Alentejo
  // Algarve
];
```

**Nota para Claude Code:** Consultar a lista completa de hospitais com UOG em:
- `https://transparencia.sns.gov.pt/explore/dataset/caracterizacao-das-valencias-de-urgencia/`
- Portal SNS: https://www.sns.gov.pt (motor de busca de urgências obstétricas)

## 5. Restrições de API e Quotas

| API | Free Tier Mensal | Custo após Free Tier |
|-----|-----------------|---------------------|
| Maps JavaScript API | $200 crédito (~28K loads) | $7/1K loads |
| Geocoding API | $200 crédito (~40K requests) | $5/1K requests |
| Places API | $200 crédito | Varia |

**Otimização:** Todas as coordenadas de hospitais devem ser pré-geocodificadas e armazenadas estaticamente, minimizando chamadas à Geocoding API. Em produção, apenas o Maps JavaScript API será chamado recorrentemente.

## 6. Funcionalidades do Mapa

- **Visualização base:** Markers coloridos por contingência com badge de nível hospitalar
- **Clustering:** Agrupar markers por ULS quando zoom < 9
- **Popup/InfoWindow:** ATD atual, equipa base, equipa disponível, nível de contingência
- **Heatmap layer (opcional):** Intensidade de atendimentos por região
- **Filtros:** Por nível hospitalar (I/II/III), por NUTS II, por nível de contingência
- **Rota (opcional):** Mostrar hospitais alternativos quando um está em contingência 2/3
