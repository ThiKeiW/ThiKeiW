<!-- ============================================================
     LAYOUT (según boceto):
       1. Encabezado: texto "Hola, soy sThiKeiW" + GIF
       2. Línea divisoria
       3. Redes sociales (badges)
       4. Fila: Lenguajes más usados | Spotify
       5. Proyectos destacados: 3 tarjetas en fila
     Sin tablas ni floats: imágenes en línea con ancho fijo en px;
     en escritorio van lado a lado y en móvil GitHub las apila (max-width:100%).
     ============================================================ -->

<!-- BLOQUE 1: ENCABEZADO (texto + GIF, misma altura para que queden alineados) -->
<div align="center">
<img src="./assets/header-text.svg" alt="Hola, soy sThiKeiW" height="120" align="middle" />
<img src="https://media1.tenor.com/m/fwWf8AMonfUAAAAC/happy-poro.gif" alt="Happy Poro" height="120" align="middle" />
</div>

<!-- BLOQUE 2: LÍNEA DIVISORIA -->
<img src="./assets/rule.svg" alt="" width="100%" align="top" />

<!-- BLOQUE 3: REDES SOCIALES (anclas en una sola línea: sin espacios internos que se subrayen como un guion) -->
<div align="center"><a href="mailto:kevinarian23@gmail.com"><img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="45" alt="Gmail" /></a> <a href="https://wa.me/51990820991"><img src="https://img.shields.io/static/v1?message=Whatsapp&logo=whatsapp&label=&color=25D366&logoColor=white&labelColor=&style=for-the-badge" height="45" alt="WhatsApp" /></a> <a href="https://discord.com/users/748723300850598020"><img src="https://img.shields.io/static/v1?message=Discord&logo=discord&label=&color=7289DA&logoColor=white&labelColor=&style=for-the-badge" height="45" alt="Discord" /></a></div>

<br />

<!-- BLOQUE 4: FILA — Lenguajes más usados | Spotify
     Misma altura: 400px de ancho (top-langs) y 395px (Spotify) dan ~166.7px de alto.
     En escritorio van lado a lado; en móvil GitHub las apila (max-width:100%).
     Para forzar que GitHub regenere la imagen de lenguajes, cambia v= -->
<div align="center">
<img src="https://github-stats-extended.vercel.app/api/top-langs?username=ThiKeiW&layout=compact&langs_count=3&theme=transparent&border_color=2a313c&border_radius=10&custom_title=Lenguajes+m%C3%A1s+usados&card_width=336&v=3" alt="Lenguajes más usados" width="400" /> <a href="https://open.spotify.com/user/31ju5dccfmfnvbjimqhdr3f57ii4"><img src="https://spotify-recently-played.jeffreyca.workers.dev/svg?user=31ju5dccfmfnvbjimqhdr3f57ii4&amp;count=2&amp;width=410&amp;radius=6&amp;explicit=0&amp;album=1&amp;profile=off&amp;username=off&amp;bg_color=0d1117" alt="Spotify recently played" width="395" /></a>
</div>

<br />

<!-- BLOQUE 5: PROYECTOS DESTACADOS (3 tarjetas en fila, ~32% cada una) -->
<img src="./assets/proyectos-titulo.svg" alt="Proyectos destacados" width="100%" align="top" />

<div align="center">
<a href="https://github.com/ThiKeiW/lol-info-movil"><img src="https://github-stats-extended.vercel.app/api/pin?username=ThiKeiW&repo=ThiKeiW%2Flol-info-movil&description_lines_count=3&theme=transparent&border_color=2a313c&border_radius=10" alt="lol-info-movil" width="32.2%" align="top" /></a>&nbsp;<a href="https://github.com/ThiKeiW/Portal-Tramites-Centralizados"><img src="https://github-stats-extended.vercel.app/api/pin?username=ThiKeiW&repo=ThiKeiW%2FPortal-Tramites-Centralizados&description_lines_count=3&theme=transparent&border_color=2a313c&border_radius=10" alt="Portal-Tramites-Centralizados" width="32.2%" align="top" /></a>&nbsp;<a href="https://github.com/ThiKeiW/merch_shop_E-sports"><img src="https://github-stats-extended.vercel.app/api/pin?username=ThiKeiW&repo=ThiKeiW%2Fmerch_shop_E-sports&description_lines_count=3&theme=transparent&border_color=2a313c&border_radius=10" alt="merch_shop_E-sports" width="32.2%" align="top" /></a>
</div>
