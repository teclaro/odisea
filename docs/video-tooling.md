# Herramientas y reglas para video con agentes

Selección hecha el 29 de noviembre de 2026 a partir de varias listas de repositorios que circulan en X. Queda solo lo que suma. Las licencias se anotan como referencia y hay que confirmarlas antes de un uso comercial.

## Repositorios que vale la pena usar

### Base (sin hardware especial)

1. FFmpeg (github.com/FFmpeg/FFmpeg): corte, codificación, exportación y hojas de contacto para revisión.
2. Remotion (github.com/remotion-dev/remotion) y Remotion Skills (github.com/remotion-dev/skills): video programado en React con salida MP4. Pide licencia paga a empresas sobre cierto tamaño.
3. GSAP (github.com/greensock/GSAP): tiempos y curvas de animación. Gratuito, con licencia propia.
4. HyperFrames (github.com/heygen-com/hyperframes): animación en HTML renderizada a video.
5. Three.js (github.com/mrdoob/three.js): 3D en navegador. Ya se usa en este repositorio.
6. WhisperX (github.com/m-bain/whisperX): subtítulos con alineación por palabra más precisa que Whisper, al que reemplaza.
7. Manim (github.com/ManimCommunity/manim): fórmulas, curvas y gráficos animados. El más útil para explicar conceptos de mercado.
8. librosa (github.com/librosa/librosa): detecta los tiempos de la música para sincronizar cortes.

### Análisis de referencias y estilos

1. Rea-Video (github.com/JuneYaooo/rea-video): desglosa un video plano por plano e indica si fue filmado, generado o programado. Rinde mejor en videos de presentador y entrevista. No renderiza.
2. Lemo-Opuscar (github.com/lemomo-ai/lemo-opuscar): catálogo de estilos de película hechos en código. Licencia mixta, con la documentación bajo uso no comercial.
3. reanimate (github.com/NiazMorshed2007/reanimate): recrea una animación de referencia (URL, MP4, GIF o Lottie) y la compara cuadro a cuadro en 2 a 5 rondas. Licencia MIT, requiere Bun.

### Criterio de animación

1. motion-design-skill (github.com/LottieFiles/motion-design-skill): el agente decide tiempos, curvas y coreografía antes de escribir código. Licencia MIT. Para renderizar a MP4 o Lottie necesita el MCP de LottieFiles.
2. motionmaxxing (github.com/Tejashmakwana/motionmaxxing): protocolo de diez pasos, de la idea a la revisión, con controles de calidad automáticos. Licencia Apache 2.0, versión temprana. Requiere Node 22, Python 3, FFmpeg y Chrome.

### 3D y sonido

1. MCP for Blender (github.com/ahujasid/mcp-for-blender, antes blender-mcp): el agente controla Blender. Integración de terceros, licencia MIT. Los resultados requieren retoque manual.
2. blender-skills (github.com/EL4CTEO/blender-skills): 22 skills de técnica de Blender (modelado, materiales, iluminación, QA). Complementa al MCP. Licencia MIT, requiere Blender 5.2 o superior.
3. earshot (github.com/Leonxlnx/earshot): el agente escucha, revisa y genera sonido en CPU.

## Descartados o en espera

1. ComfyUI, Wan, Hunyuan3D, TRELLIS y FramePack: exigen GPU NVIDIA dedicada.
2. EffectCraft: aplicación tipo After Effects en Rust, todavía inmadura.
3. PixelFX: efectos de pixel art, nicho de videojuegos.
4. yt-dlp: útil para referencias, con riesgo de términos de uso si se publica material ajeno.
5. Colecciones de prompts (Awesome Opus 5.5 Videos): solo como inspiración.
6. three.quarks, react-postprocessing y Tweakpane: útiles solo para 3D web y ajuste fino.
7. cinetic: tráileres de lanzamiento, mismo autor de earshot.
8. mg-styles-15, huashu-art-motion y anidoodle: sin revisar el código ni la licencia. Leer antes de instalar.
9. Openverse: API de audio e imágenes Creative Commons. Revisar la licencia de cada pista, algunas exigen atribución o prohíben el uso comercial.

## Reglas de trabajo

Tomadas del artículo "How to build a 2.5D motion studio with Opus 5.5" de @Y0urDumble, que es lo más útil de todo lo revisado.

1. Reglas fijas del formato en CLAUDE.md, para que cada pieza parta de lo mismo.
2. Guion primero, y un archivo sources.md con la fuente de cada afirmación.
3. Lista de planos: un plano por idea, con escenarios reutilizables.
4. Tiempos en cuadros, no en segundos. Una corrección expresada en números no se malinterpreta.
5. Revisión con hojas, no viendo el video completo:

```sh
# Un cuadro por segundo, todo el video en una imagen
ffmpeg -i out/video.mp4 -vf "fps=1,scale=240:-1,tile=8x9" -frames:v 1 review/contact.png
# Prueba de lectura a tamaño teléfono
ffmpeg -i out/video.mp4 -vf "fps=1/3,scale=360:-1,tile=6x4" -frames:v 1 review/phone.png
```

6. El modelo revisa como crítico, no como autor: lista de problemas con marca de tiempo y arreglo de los tres peores.
7. Cada corrección lleva cuatro campos: dónde, qué falla, qué cambia y qué se mantiene.
8. Se vuelve a renderizar solo el tramo corregido, nunca la pieza completa.
9. Voz propia grabada. Es la mayor señal de confianza y evita dudas sobre clonación de voz.
10. Verificar la exportación con ffprobe (tamaño, cuadros por segundo, duración) antes de publicar.

## Advertencias

1. "Gratis" se refiere al software. El cómputo, los tokens y algunas licencias comerciales tienen costo.
2. Un skill es código que se ejecuta en la máquina. Leer cada repositorio antes de instalarlo, sobre todo los de cuentas pequeñas.
3. Las cifras de vistas e ingresos de los hilos de origen no están verificadas.
