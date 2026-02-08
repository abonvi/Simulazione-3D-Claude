# Simulazione Motore 4 Cilindri in Linea

Simulazione 3D interattiva di un motore a 4 cilindri in linea ispirato al Fiat FIRE 1.2, realizzata interamente nel browser con Three.js.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)

## Panoramica

L'applicazione visualizza in tempo reale il funzionamento di un motore a combustione interna a 4 cilindri, con cinematica fisicamente accurata, animazioni dei componenti e un'interfaccia interattiva per controllare i parametri del motore.

## Funzionalita

- **Simulazione cinematica realistica** — posizione dei pistoni calcolata con le equazioni del meccanismo biella-manovella
- **Ciclo a 4 tempi completo** (720°) con ordine di accensione 1-3-4-2
- **Componenti animati**: albero motore, pistoni, bielle, valvole di aspirazione/scarico, candele
- **Controlli interattivi**: avvio/arresto motore e regolazione RPM (0–6000)
- **HUD in tempo reale** con angolo albero motore e fase di ogni cilindro
- **Controllo camera orbitale** con zoom e rotazione libera
- **Rendering avanzato**: ombre PCF, tone mapping ACES Filmic, antialiasing

## Parametri del motore

| Parametro | Valore |
|---|---|
| Configurazione | 4 cilindri in linea |
| Alesaggio | 1.0 unita |
| Corsa | 1.4 unita |
| Raggio manovella | 0.7 unita |
| Lunghezza biella | 2.2 unita |
| Ordine di accensione | 1-3-4-2 |

## Come eseguire

Non sono necessari strumenti di build o dipendenze locali. Basta aprire il file HTML in un browser moderno:

```bash
# Clona il repository
git clone https://github.com/abonvi/Simulazione-3D-Claude.git

# Apri il file nel browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

In alternativa, puoi servire il file con un server locale:

```bash
python3 -m http.server 8000
# Poi apri http://localhost:8000 nel browser
```

## Requisiti

- Browser moderno con supporto WebGL (Chrome, Firefox, Safari, Edge)
- JavaScript abilitato
- Connessione internet (per caricare Three.js da CDN)

## Dipendenze esterne

Le librerie vengono caricate automaticamente da CDN, senza installazione:

- [Three.js](https://threejs.org/) v0.160.0 — motore di rendering 3D
- [OrbitControls](https://threejs.org/docs/#examples/en/controls/OrbitControls) — controllo camera interattivo

## Struttura del progetto

```
Simulazione-3D-Claude/
├── index.html    # Applicazione completa (HTML + CSS + JavaScript)
└── README.md
```

L'intera applicazione e contenuta in un singolo file `index.html` (~27 KB).

## Controlli

| Azione | Controllo |
|---|---|
| Ruota la vista | Click sinistro + trascinamento |
| Zoom | Rotella del mouse |
| Pan | Click destro + trascinamento |
| Avvia/Ferma motore | Pulsante START/STOP |
| Regola velocita | Slider RPM (0–6000) |

## Tecnologie

- **HTML5** — struttura e markup
- **CSS3** — design glassmorphism con backdrop-filter e gradienti
- **JavaScript ES6** — logica di simulazione e animazione
- **Three.js** — rendering 3D con WebGL
- **WebGL** — accelerazione grafica hardware

## Licenza

Questo progetto e distribuito come open source.
