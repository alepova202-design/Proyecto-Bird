# ¿Quién canta?

**Un buscador transparente de cantos de aves de México.** Subes el audio de un ave y la página te dice qué especie es, te muestra fotos de ella y te deja escuchar las grabaciones en las que se basó para decidirlo. Si el sonido no es de un ave, te avisa y te dice a qué se parece (un perro, la lluvia, un coche…).

Proyecto final de **Recuperación de la Información**, Benemérita Universidad Autónoma de Puebla (BUAP), diciembre de 2026.
**Autores:** Alejandro Poblano y Erick Méndez.

## ¿Por qué?

En el campo se oye mucho más de lo que se ve. Ya existen apps que identifican aves por su canto (Merlin, BirdNET, Picture Bird), pero casi no explican su respuesta. Nosotros tratamos la identificación como un problema de **recuperación de información**: la consulta es tu audio, la colección son cantos de referencia, y la respuesta viene con su **evidencia**, que puedes escuchar y corregir.

## Cómo funciona

1. **Ventanas de 3 s.** El audio se corta en pedazos de 3 segundos y se quitan los silencios midiendo su energía (RMS): se queda una ventana si está a 15 dB o menos de la más fuerte de su grabación.
2. **Un vector por ventana.** Cada ventana se convierte en un vector de 1024 números con **BirdNET 2.4**, normalizado a norma 1. Lo comparamos contra **MFCC**, el método de la práctica de sonidos.
3. **Búsqueda kNN.** Para cada ventana se buscan los **5 vecinos** más parecidos en la colección con **similitud coseno**, y los vecinos votan por su especie.
4. **Clasificador.** Una red pequeña de Keras sobre los vectores de BirdNET (`Dense(128) + LeakyReLU + Dropout + Dense(12, softmax)`, 20 épocas) da una segunda opinión: una probabilidad por especie.
5. **Fusión.** `puntuación = 0.3 · votos kNN + 0.7 · clasificador`. El peso se eligió con validación.
6. **"No es un ave".** Los ruidos de **ESC-50** también están en el buscador. Si menos de la mitad de los vecinos son aves, la página rechaza el audio y dice a qué ruido se parece.
7. **Retroalimentación de relevancia (Rocchio).** Marcas qué grabaciones de la evidencia "se parecen" o "no se parecen" y la consulta se mueve hacia las primeras (a = 1, b = 0.75, g = 0.5).
8. **Fotos.** La galería reparte las fotos según la puntuación de cada especie.

Todo se junta en una página hecha con **Gradio**.

![Mapa 2D de los vectores: con BirdNET las especies quedan mucho más separadas que con MFCC](docs/reporte/graficas/mapa.png)

*Cada punto es una ventana de 3 s. Con BirdNET los cantos de la misma especie quedan juntos; con MFCC se mezclan.*

## Las 12 especies

carpintero cheje · chachalaca oriental · colibrí pico ancho · gorrión doméstico · luis bienteveo · momoto cejiazul · mosquero cardenal · paloma huilota · pinzón mexicano · tórtola coquita · urraca hermosa cara blanca · zanate mayor

## Resultados

Separamos las grabaciones en colección (60 %), validación (20 %) y prueba (20 %). Todo se ajustó con validación, y el conjunto de prueba (96 grabaciones) se usó una sola vez al final.

| Experimento | Pregunta | Resultado |
|---|---|---|
| E1 | ¿BirdNET recupera mejor que MFCC? | Sí. P@5 0.781 contra 0.340; mAP 0.585 contra 0.234; exactitud 88.5 % contra 42.7 % |
| E2 | ¿Qué identifica mejor? | kNN 88.5 %, clasificador 93.8 %, fusión 92.7 %, BirdNET directo 92.7 % |
| E3 | ¿Las fotos que mostramos son de la especie correcta? | P@5 de las fotos: 0.929 |
| E4 | ¿Sabe decir "no es un ave"? | Acepta 94.8 % de las aves y rechaza 98.6 % de los ruidos (97.8 % de ruidos que nunca vio) |
| E5 | ¿Rocchio ayuda? | P@5 sube de 0.685 a 0.850 con una ronda |
| E6 | ¿Funciona con un celular? | 16 audios grabados con un Samsung S24 FE: acertó 8 de 12 aves y rechazó los 4 ruidos |

![Rechazo: un umbral de similitud mezcla aves y ruidos; meter ESC-50 al buscador los separa](docs/reporte/graficas/rechazo.png)

Los detalles están en el reporte final: [`docs/reporte/Reporte_Final_Quien_canta.docx`](docs/reporte/Reporte_Final_Quien_canta.docx).

## Cómo correrlo

Se probó con **Python 3.12** en Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python app.py
```

Luego abre http://127.0.0.1:7860.

**Ojo con los datos.** Los audios, los ruidos de ESC-50, las fotos y los vectores (`datos/audio/`, `datos/esc50/`, `datos/fotos/`, `*.npy`) pesan unos 1.5 GB y no están en GitHub. Sí están las tablas (`datos/metadatos.csv`, `ventanas.csv`, `fotos.csv`, `esc50.csv`) y el clasificador entrenado (`modelos/`). Para generar lo que falta, corre los scripts en este orden:

| Paso | Script | Qué hace |
|---|---|---|
| 1 | `scripts/fase1_bajar_cantos.py` | Baja 40 cantos por especie de xeno-canto e iNaturalist. Necesita tu llave de xeno-canto en un archivo `.env` (`XC_KEY=...`) |
| 2 | `scripts/fase1_bajar_esc50.py` | Baja ESC-50, sin sus clases de aves |
| 3 | `scripts/fase1_bajar_fotos.py` | Baja 30 fotos por especie de iNaturalist |
| 4 | `scripts/fase1_ventanas.py` | Corta los cantos en ventanas de 3 s y mide su energía |
| 5 | `scripts/fase1_juez_birdnet.py` | Anota qué tan seguro está BirdNET en cada ventana (se usó para elegir el umbral, en `notebooks/02_preprocesamiento.ipynb`) |
| 6 | `scripts/fase1_particion.py` | Separa colección, validación y prueba |
| 7 | `scripts/fase1_embeddings.py` | Saca los vectores de BirdNET y MFCC |
| 8 | `scripts/fase2_embeddings_esc50.py` | Saca los vectores de los ruidos de ESC-50 |
| 9 | `scripts/fase2_entrenar_clasificador.py` | Entrena el clasificador |

Cada script se corre con `.\.venv\Scripts\python scripts\<nombre>.py`. En Windows, los scripts que usan BirdNET no deben mandar su salida por un pipe (`|`): si quieres guardarla, redirígela a un archivo (`> salida.log`).

Las evaluaciones están en `scripts/fase3_evaluar_a.py` (E1, E4, E5), `scripts/fase3_evaluar_b.py` (E2, E3) y `scripts/fase3_e6_celular.py` (E6).

**Pruebas:**

```powershell
.\.venv\Scripts\python -m unittest discover tests
```

## Qué hay en el repo

| Carpeta | Qué tiene |
|---|---|
| `app.py` | La página de Gradio: solo une las funciones de `src/` |
| `src/` | El código, un archivo por módulo: `particion`, `preproceso`, `embeddings`, `knn`, `clasificador`, `rechazo`, `fusion`, `rocchio`, `fotos` y `vista` |
| `notebooks/` | Explicación paso a paso de cada módulo (01 datos, 02 preprocesamiento, 03 vectores, 04 kNN, 06 rechazo, 07 Rocchio) |
| `scripts/` | Se corren una vez, por fases: 0 explorar, 1 datos, 2 entrenar, 3 evaluar |
| `tests/` | 64 pruebas de los módulos y de la página |
| `modelos/` | El clasificador entrenado y sus curvas |
| `resultados/` | Tablas y gráficas de E1 a E6 |
| `docs/arquitectura/` | El diseño de cada módulo: qué hace, decisiones y limitaciones |
| `docs/reporte/` | El reporte final, la teoría y el código explicado |
| `LEEME.md` | La propuesta original del proyecto |

## Créditos

- **Cantos:** [xeno-canto](https://xeno-canto.org) e [iNaturalist](https://www.inaturalist.org), con licencias Creative Commons. El autor y la licencia de cada grabación están en `datos/metadatos.csv`.
- **Fotos:** iNaturalist, con licencias Creative Commons (`datos/fotos.csv`).
- **Ruidos:** [ESC-50](https://github.com/karolpiczak/ESC-50), de Karol J. Piczak.
- **Vectores:** [BirdNET](https://github.com/birdnet-team/birdnet), del K. Lisa Yang Center for Conservation Bioacoustics (Cornell Lab of Ornithology) y la Universidad Tecnológica de Chemnitz.
