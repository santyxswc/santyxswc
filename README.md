<p align="center">
  <a href="https://github.com/santyxswc">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"/>
      <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg"/>
      <img src="assets/banner-dark.svg" width="100%" alt="Mi retrato hecho de puntos que se transforma en los logos de Linux y Arch Linux, junto a mi perfil.yml"/>
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/DenverCoder1/readme-typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=7AA2F7&center=true&vCenter=true&width=620&lines=Santiago+Caicedo+%E2%80%94+Ciberseguridad+y+DevSecOps;SAST+%C2%B7+eBPF+%C2%B7+Fuzzing+%C2%B7+Emulaci%C3%B3n+x86-64;Pentesting+%C2%B7+Bug+bounty+%C2%B7+Linux;Pipelines+seguros%3A+SAST%2C+SCA%2C+DAST+y+SBOM;Siempre+aprendiendo+algo+nuevo" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/santiago-caicedo-orozco-5695942bb/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://streaming-sntx.vercel.app"><img src="https://img.shields.io/badge/Demo-streaming--Sntx-7aa2f7?style=for-the-badge&logo=vercel&logoColor=white" alt="Demo de streaming-Sntx"/></a>
  <img src="https://komarev.com/ghpvc/?username=santyxswc&label=Visitas&color=7aa2f7&style=for-the-badge" alt="Visitas al perfil"/>
</p>

## `$ whoami`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/whoami-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/whoami-light.svg"/>
    <img src="assets/whoami-dark.svg" width="100%" alt="Santiago Caicedo — Desarrollador y DevSecOps, pentesting y bug bounty desde Colombia. Lenguajes más usados: TypeScript, Go, Kotlin, Java, Python y JavaScript"/>
  </picture>
</p>

## `$ cat sobre-mi.md`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sobre-mi-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/sobre-mi-light.svg"/>
    <img src="assets/sobre-mi-dark.svg" width="100%" alt="Estudiante de Ingeniería de Sistemas en la Universidad del Cauca. Arquitectura de software, apps de escritorio y web, Linux a diario, pipelines de seguridad (SAST, SCA, DAST y SBOM), pentesting, bug bounty y proyectos con pruebas y CI"/>
  </picture>
</p>

## `$ ls ~/proyectos`

<table>
  <thead>
    <tr>
      <th colspan="2" align="left"><code>santyxswc:~$ ls -la ~/proyectos</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 🧩 </code><a href="https://github.com/santyxswc/tailjump"><code>tailjump/</code></a> · <a href="https://github.com/santyxswc/tailjump/blob/main/docs/writeup/finding-the-oep-of-upx.es.md">artículo técnico ↗</a><br/><br/>
        <b>Emulador de x86-64 y desempaquetador genérico de ELF</b>: el binario empaquetado se desempaqueta solo dentro del emulador,
        sin correr en la máquina real. Recuperó los <b>576 programas de prueba empaquetados con UPX</b> de su repositorio, muchos con cabeceras
        o stubs modificados (<code>upx -d</code> recuperó 339); no se ha medido con malware real. Compilación reproducible, SBOM y procedencia firmada.<br/><br/>
        <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
        <img src="https://img.shields.io/badge/x86--64_·_ELF-555?style=flat-square" alt="x86-64 y ELF"/>
        <img src="https://img.shields.io/badge/Landlock_·_seccomp-555?style=flat-square" alt="Landlock y seccomp"/>
        <a href="https://github.com/santyxswc/tailjump/releases/latest"><img src="https://img.shields.io/github/v/release/santyxswc/tailjump?style=flat-square&label=versi%C3%B3n" alt="Última versión de tailjump"/></a>
        <a href="https://crates.io/crates/tailjump-cli"><img src="https://img.shields.io/crates/v/tailjump-cli?style=flat-square" alt="tailjump-cli en crates.io"/></a>
        <a href="https://www.bestpractices.dev/projects/18891"><img src="https://www.bestpractices.dev/projects/18891/badge" alt="OpenSSF Best Practices"/></a>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 🔎 </code><a href="https://github.com/santyxswc/sink-php"><code>sink-php/</code></a> · <a href="https://github.com/santyxswc/sink-php/blob/main/docs/writeup.es.md">artículo técnico ↗</a><br/><br/>
        <b>Análisis estático (SAST) para PHP y Laravel</b>: sigue los datos no confiables entre funciones, métodos y archivos hasta el punto peligroso,
        y reporta siete tipos de falla con su traza completa. En DVWA, la aplicación con la que se afinó, tiene <b>84,9 % de precisión y 95,4 % de recall</b>;
        en proyectos grandes la precisión aún es baja, y está documentado. Se integra a CI con SARIF y una GitHub Action.<br/><br/>
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>
        <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"/>
        <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel"/>
        <img src="https://img.shields.io/badge/SARIF-555?style=flat-square" alt="SARIF"/>
        <a href="https://github.com/santyxswc/sink-php/releases/latest"><img src="https://img.shields.io/github/v/release/santyxswc/sink-php?style=flat-square&label=versi%C3%B3n" alt="Última versión de sink-php"/></a>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 🐝 </code><a href="https://github.com/santyxswc/shellwatch"><code>shellwatch/</code></a> · <a href="https://github.com/santyxswc/shellwatch/blob/main/docs/comparison.md">comparación con Falco, Tracee y Tetragon ↗</a><br/><br/>
        <b>Sensor de seguridad con eBPF para Linux</b>: detecta reverse shells y escaladas de privilegios comprobando el estado del kernel,
        no secuencias de llamadas al sistema. Alerta en <b>53 de las 58 formas de obtener una shell por red</b> de su propio corpus, y documenta las que se le escapan.
        Se prueba en seis series de kernel, de la 5.15 a la 7.3. En etapa inicial: aún no es para proteger máquinas en producción.<br/><br/>
        <img src="https://img.shields.io/badge/eBPF-FFCC00?style=flat-square&logo=ebpf&logoColor=black" alt="eBPF"/>
        <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C"/>
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>
        <img src="https://img.shields.io/badge/MITRE_ATT%26CK-555?style=flat-square" alt="MITRE ATT&amp;CK"/>
        <a href="https://github.com/santyxswc/shellwatch/releases/latest"><img src="https://img.shields.io/github/v/release/santyxswc/shellwatch?style=flat-square&label=versi%C3%B3n" alt="Última versión de shellwatch"/></a>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 💥 </code><a href="https://github.com/santyxswc/splicefuzz"><code>splicefuzz/</code></a> · <a href="https://github.com/santyxswc/splicefuzz/blob/main/docs/performance.md">mediciones ↗</a><br/><br/>
        <b>Fuzzer guiado por cobertura para C y C++</b> en Linux, con el motor escrito desde cero en Rust. Puede repetir una campaña desde su semilla,
        agrupa los fallos que probablemente son el mismo error y escribe informes en Markdown, JSON y SARIF. Publica cuánto le falta frente a AFL++.
        <b>En desarrollo</b>, antes de la 1.0. Compilación reproducible, SBOM y procedencia firmada.<br/><br/>
        <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
        <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C"/>
        <img src="https://img.shields.io/badge/clang-262D3A?style=flat-square&logo=llvm&logoColor=white" alt="clang"/>
        <img src="https://img.shields.io/badge/AddressSanitizer-555?style=flat-square" alt="AddressSanitizer"/>
        <a href="https://github.com/santyxswc/splicefuzz/releases/latest"><img src="https://img.shields.io/github/v/release/santyxswc/splicefuzz?style=flat-square&label=versi%C3%B3n" alt="Última versión de splicefuzz"/></a>
        <a href="https://www.bestpractices.dev/projects/18888"><img src="https://www.bestpractices.dev/projects/18888/badge" alt="OpenSSF Best Practices"/></a>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 🛡️ </code><a href="https://github.com/santyxswc/secure-pipeline-template"><code>secure-pipeline-template/</code></a><br/><br/>
        Plantilla de <b>pipeline DevSecOps</b> para GitHub Actions: secretos en todo el historial, SAST, análisis de dependencias,
        escaneo de contenedores, <b>SBOM</b> y <b>DAST contra el contrato OpenAPI</b>. Acciones fijadas por SHA, imágenes por digest
        y permisos mínimos. Sale del pipeline que uso en mis proyectos privados, sin su código.<br/><br/>
        <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
        <img src="https://img.shields.io/badge/Semgrep-1B2A3A?style=flat-square&logo=semgrep&logoColor=white" alt="Semgrep"/>
        <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white" alt="Trivy"/>
        <img src="https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=owasp&logoColor=white" alt="OWASP ZAP"/>
        <img src="https://img.shields.io/badge/Dependency--Check-000000?style=flat-square&logo=owasp&logoColor=white" alt="OWASP Dependency-Check"/>
        <img src="https://img.shields.io/badge/CycloneDX_SBOM-555?style=flat-square" alt="CycloneDX SBOM"/>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <code>├─ 🎬 </code><a href="https://github.com/santyxswc/streaming-Sntx"><code>streaming-Sntx/</code></a> · <a href="https://streaming-sntx.vercel.app">ver en vivo ↗</a><br/><br/>
        Catálogo de <b>más de 100.000 películas y series</b> para descubrir títulos por sus tráilers oficiales,
        con <b>búsqueda en lenguaje natural asistida por IA</b>, listas personales y chat por título.
        Tiene app web y cliente de escritorio que consumen la misma API.<br/><br/>
        <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
        <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
        <img src="https://img.shields.io/badge/Tailwind_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
        <img src="https://img.shields.io/badge/PostgreSQL_(Neon)-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
        <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase"/>
        <img src="https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri"/>
        <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <code>├─ 💊 </code><a href="https://github.com/santyxswc/FarmaciaApp"><code>FarmaciaApp/</code></a><br/><br/>
        <a href="https://github.com/santyxswc/FarmaciaApp"><img src="https://raw.githubusercontent.com/santyxswc/FarmaciaApp/master/docs/capturas/02-inicio-administrador.png" alt="FarmaciaApp"/></a>
        <p>Gestión de una farmacia: ventas con facturación, inventario, clientes, proveedores, promociones y turnos de empleados. Multiplataforma.</p>
        <img src="https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET"/>
        <img src="https://img.shields.io/badge/Avalonia-8B44AC?style=flat-square" alt="Avalonia"/>
        <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle"/>
        <img src="https://img.shields.io/badge/Dapper-555?style=flat-square" alt="Dapper"/>
      </td>
      <td width="50%" valign="top">
        <code>├─ 🃏 </code><a href="https://github.com/santyxswc/BlackJack-CS"><code>BlackJack-CS/</code></a><br/><br/>
        <a href="https://github.com/santyxswc/BlackJack-CS"><img src="https://raw.githubusercontent.com/santyxswc/BlackJack-CS/master/docs/capturas/02-mano.png" alt="BlackJack"/></a>
        <p>Blackjack de escritorio contra la banca, con cuentas de jugador que guardan saldo y estadísticas entre partidas. Windows, Linux y macOS.</p>
        <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#"/>
        <img src="https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET"/>
        <img src="https://img.shields.io/badge/Avalonia-8B44AC?style=flat-square" alt="Avalonia"/>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <code>├─ 🏥 </code><a href="https://github.com/santyxswc/CuadroDeTurnos"><code>TurnoCare/</code></a><br/><br/>
        <p>Aplicación de escritorio para que un equipo de enfermería maneje su cuadro de turnos, marcaciones, horas diurnas/nocturnas, recargos, vacaciones y chat del equipo. Motor de reglas en TypeScript puro con pruebas.</p>
        <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron"/>
        <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
        <img src="https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      </td>
      <td width="50%" valign="top">
        <code>├─ 📝 </code><a href="https://github.com/santyxswc/Banco_preguntas-ISoftII"><code>Banco_preguntas/</code></a><br/><br/>
        <p>Proyecto en equipo: gestión, validación estructural y revisión por pares de preguntas tipo Saber Pro. Evoluciona de monolito en capas (MVC) a microservicios con eventos y arquitectura hexagonal.</p>
        <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
        <img src="https://img.shields.io/badge/Swing-5382A1?style=flat-square" alt="Swing"/>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
        <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway"/>
        <br/>
        <a href="https://github.com/santyxswc/Banco_preguntas-ISoftII/actions/workflows/pruebas.yml"><img src="https://github.com/santyxswc/Banco_preguntas-ISoftII/actions/workflows/pruebas.yml/badge.svg" alt="Pruebas"/></a>
      </td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">
        <code>╰─ otros:</code>
        <a href="https://github.com/santyxswc/Lab_ing_softwareII"><code>Lab_ing_softwareII</code></a> (microkernel + tuberías y filtros, API REST con Spring Boot) ·
        <a href="https://github.com/santyxswc/ArquitecturaComputacional"><code>ArquitecturaComputacional</code></a> (control de acceso y ambiental) ·
        <a href="https://github.com/santyxswc/almacen-c"><code>almacen-c</code></a> (POO en C++)
      </td>
    </tr>
  </tfoot>
</table>

## `$ cat tech-stack.yaml`

<table>
  <thead>
    <tr>
      <th colspan="2" align="left"><code>santyxswc:~$ cat tech-stack.yaml</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top"><code>├─ ✦ lenguajes:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=ts,go,rust,kotlin,java,py&theme=dark" alt="TypeScript, Go, Rust, Kotlin, Java y Python"/><br/>
        <img src="https://skillicons.dev/icons?i=js,cs,cpp,c,bash&theme=dark" alt="JavaScript, C#, C++, C y Bash"/><br/>
        <sub><code>TypeScript · Go · Rust · Kotlin · Java · Python · JavaScript · C# · C++ · C · Bash</code></sub>
      </td>
      <td width="50%" valign="top"><code>├─ ◧ frontend_escritorio:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,vite&theme=dark" alt="Next.js, React, Tailwind y Vite"/><br/>
        <img src="https://skillicons.dev/icons?i=electron,tauri,dotnet&theme=dark" alt="Electron, Tauri y .NET"/><br/>
        <sub><code>Next.js · React · Tailwind · Vite · Electron · Tauri · Avalonia</code></sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>├─ ⚙ backend:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=go,spring,nestjs,nodejs,dotnet&theme=dark" alt="Go, Spring Boot, NestJS, Node.js y .NET"/><br/>
        <sub><code>Go (chi) · Spring Boot · NestJS · Node.js · .NET</code></sub>
      </td>
      <td valign="top"><code>├─ ▣ datos:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=postgres,mysql,firebase&theme=dark" alt="PostgreSQL, MySQL y Firebase"/><br/>
        <sub><code>PostgreSQL · MySQL · Oracle · Firebase</code></sub>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>├─ ☁ devsecops:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=docker,terraform,githubactions,vercel,git&theme=dark" alt="Docker, Terraform, GitHub Actions, Vercel y Git"/><br/>
        <sub><code>Docker · Terraform · GitHub Actions · Semgrep · Trivy · OWASP ZAP · gitleaks · SARIF · SBOM · procedencia firmada</code></sub>
      </td>
      <td valign="top"><code>╰─ ⌁ ofensiva_sistemas:</code><br/><br/>
        <img src="https://skillicons.dev/icons?i=linux,arch,kali&theme=dark" alt="Linux, Arch Linux y Kali Linux"/><br/>
        <sub><code>Burp Suite · Nmap · Wireshark · Kali · Arch · bug bounty · eBPF · fuzzing · emulación x86-64</code></sub>
      </td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2"><code>editores: IntelliJ IDEA · VS Code&nbsp;&nbsp;·&nbsp;&nbsp;shell: zsh&nbsp;&nbsp;·&nbsp;&nbsp;os: arch linux</code></td>
    </tr>
  </tfoot>
</table>

## `$ git log --stats`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/actividad-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/actividad-light.svg"/>
    <img src="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/actividad-dark.svg" width="100%" alt="Actividad en GitHub: contribuciones, commits, pull requests y commits por lenguaje, incluyendo repos privados"/>
  </picture>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/calendario-dark.svg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/calendario-dark.svg"/>
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/calendario-light.svg"/>
      <img src="https://raw.githubusercontent.com/santyxswc/santyxswc/actividad/calendario-dark.svg" width="100%" alt="Calendario de contribuciones por día del último año, incluyendo repos privados"/>
    </picture>
  </a>
  <br/>
  <sub><code>↗ haz clic en el calendario y pasa el mouse por un día para ver sus contribuciones</code></sub>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=santyxswc&theme=tokyonight&hide_border=true&locale=es" alt="Racha de contribuciones"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/santyxswc/santyxswc/output/github-snake.svg"/>
    <img alt="Serpiente comiéndose el gráfico de contribuciones" src="https://raw.githubusercontent.com/santyxswc/santyxswc/output/github-snake-dark.svg"/>
  </picture>
</p>

<p align="center"><sub><code>santyxswc@arch:~$ exit</code>&nbsp;&nbsp;·&nbsp;&nbsp;hecho desde Colombia 🇨🇴</sub></p>
